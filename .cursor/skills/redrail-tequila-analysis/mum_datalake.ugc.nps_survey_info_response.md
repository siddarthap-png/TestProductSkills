# Table: `mum_datalake.ugc.nps_survey_info_response`

> **Owner-confirmed** context: **follow-up “booking journey” survey** after the user selects **0–10** on the main NPS. One fixed multi-select question (e.g. *what did you like about the booking journey?*) with **top-level options** and **sub-options**; selections are **number-coded** in **`survey_info`**.  
> **`tin` (business join key):** MRI owners use **`tin`** to link to **`order_number`** on other Rail NPS UGC tables. The DataPlatform catalog text for **`tin`** may say “tax identification”; **for this agent, treat `tin` as the transaction join key** aligned with **`order_number`** unless MRI publishes a correction.  
> **Column list:** From **DataPlatform MCP** `dataplatformCatalogTables` / `dataplatformCatalogColumns` (semantic search; capped matches). **Reconcile** with Athena `DESCRIBE mum_datalake.ugc.nps_survey_info_response` or Glue before production SQL.

## Summary

| Field | Value |
|-------|--------|
| **Catalog table** | `mum_datalake.ugc.nps_survey_info_response` |
| **Purpose** | Stores **multi-select “booking journey”** follow-up answers (options + sub-options) tied to the same transaction as the main NPS flow, keyed by **`tin`** (joins to **`order_number`**). |
| **Raw grain** | **One row per ingested info-survey submission** (per `key`); duplicates per **`(tin, survey_id)`** may exist—**confirm** with MRI. |
| **Analytical grain (recommended)** | **One row per `(tin, survey_id)`** for order-level reporting: if multiple rows exist, keep **latest `insertion_date`** (then **`key` DESC`** tie-break) unless owners specify otherwise. |
| **Default time / filter column** | **`insertion_date`** — type **`date`** in catalog (see **Time / IST** below). |
| **Partition columns** | **TBD** — confirm in Glue/Iceberg. |

## RedRail scope (`survey_id` → `nps_name`)

| `survey_id` | `nps_name` |
|-------------|------------|
| 40 | Rail Booking NPS |
| 41 | Rail SG NPS |

```sql
CASE
  WHEN survey_id = 40 THEN 'Rail Booking NPS'
  WHEN survey_id = 41 THEN 'Rail SG NPS'
END AS nps_name
```

**Mandatory predicate:** `survey_id IN (40, 41)` — same **Rail-only** programs as **`nps_survey_request_sent`** / **`nps_survey_response`**.

## `survey_info` encoding (options + sub-options)

After the **0–10** click, the user answers the **journey likes** question with **multi-select** top-level options; each selected option can have **zero or more** sub-options.

**Wire format (string):** semicolon **`;`** separates **option blocks**. Each block is:

`{optionId}:{subOptionId1},{subOptionId2},...`

- If the user selected a top-level option **but no sub-options**, the block ends with **`:`** and nothing after it (e.g. **`2000:`**).
- Example: **`2004:2016,2017;2000:`**  
  - Option **2004** with sub-options **2016** and **2017**  
  - Option **2000** with **no** sub-options selected  

**Parsing (conceptual):** `split(survey_info, ';')` → for each segment, `split(segment, ':')` → `[0]` = option id string, `[1]` = comma-list of suboption ids (possibly empty).

**Decoding:** Use the **owner JSON maps** in sections **Survey 40** and **Survey 41** below (`optionId` / `subOptionId` → display text). **Ignore** unknown ids until added to this doc.

## Mandatory filters

| ID | Predicate (SQL) | Reason |
|----|-------------------|--------|
| **M-rail** | `survey_id IN (40, 41)` | Rail Booking + Rail SG only. |
| **M-insertion-date** | **Bounded `insertion_date`**, e.g. `insertion_date >= DATE '2025-04-01' AND insertion_date < DATE '2025-05-01'` | Required reporting window + partition discipline (adjust literals to owner calendar). |

Merge with **`context/GLOBAL_FILTERS.md`** when applicable.

## Time / IST reporting (`insertion_date`)

Catalog type is **`date`** (no time-of-day). **Confirm with MRI** whether `insertion_date` is already the **India business calendar date** used for reporting.

- **Daily metrics:** group by **`insertion_date`** directly if it is the agreed **IST-aligned** business date.
- **Week / month / year:** use `date_trunc('week'|'month'|'year', CAST(insertion_date AS timestamp))` **only after** confirming whether an artificial midnight (UTC vs IST) is required—prefer an explicit MRI rule over guessing.
- If a future **UTC timestamp** column is added for ingest time, prefer **bounded UTC filter + `CAST(col AT TIME ZONE 'Asia/Kolkata' AS TIMESTAMP)`** (see **`GLOBAL_FILTERS.md`**) and keep `insertion_date` as a secondary dimension.

## Joins

| Direction | Other table | Keys | Notes |
|-----------|-------------|------|-------|
| Outbound | `mum_datalake.ugc.nps_survey_response` | **`tin` = `order_number`** AND **`survey_id`** matches on both sides | Join **after** deduping response to latest **`received_on`** per **`(order_number, survey_id)`** if the metric is one row per order; align **`survey_id`**. |
| Outbound | `mum_datalake.ugc.nps_survey_request_sent` | **`tin` = `order_number`** AND **`survey_id`** | Same dedupe guidance as **`nps_survey_request_sent`** when collapsing sends. |
| Outbound | `mum_datalake.rails_user_interaction.rail_booking_meta` | **`tin` = `order_uuid`** — **confirm** | Transaction attributes for the same booking. |

See **`JOIN_REGISTRY.md`**.

## Column definitions (from DataPlatform catalog MCP)

| Column | Type (catalog) | Definition / semantics |
|--------|----------------|-------------------------|
| `event` | string | Event that triggered recording (per catalog). |
| `event_type` | string | Interaction / feedback type (per catalog). |
| `insertion_date` | date | **Business filter column** for time window (see mandatory filters + IST section). |
| `key` | string | Unique id per ingested row (per catalog). |
| `kafka_offset` | bigint | Kafka offset. |
| `kafka_partition` | int | Kafka partition. |
| `kafka_timestamp` | bigint | Kafka stream time. |
| `kafka_topic` | string | Kafka topic name. |
| `survey_id` | int | **40** / **41** for Rail flows in this doc. |
| `survey_info` | string | Encoded **multi-select** options + sub-options (see **`survey_info` encoding**). |
| `tin` | string | **Join to `order_number`** on other Rail NPS UGC tables (`nps_survey_response`, `nps_survey_request_sent`, `rail_booking_meta` as `order_uuid`). |
| `timestamp` | bigint | Unix time of submission (per catalog); use for tie-breaks or QA if needed. |

## Measures vs dimensions

- **Measures:** share of respondents selecting an **option** or **sub-option** (explode parsed `survey_info` first); counts of submissions.
- **Dimensions:** `nps_name` / `survey_id`, **`insertion_date`**, parsed option/suboption labels.

## Pitfalls

- **`survey_info` malformed strings:** Defensive parsing (trim, empty segments, stray colons); log or bucket **unparseable** rows.
- **`tin` vs catalog wording:** Join logic uses **`tin` = `order_number`** per product owners; do not rely on catalog “TIN” wording alone.
- **Cross-survey id ranges:** Option / suboption id **ranges differ** between survey **40** and **41**—always filter **`survey_id`** before decoding.

---

## Survey **40** (Rail Booking NPS) — option & sub-option map

Source: owner JSON (`SurveyId`: 40).

### Option `2000` — Ease of train search

| subOptionId | Label |
|-------------|--------|
| 2000 | Speed of search |
| 2001 | Relevant results |
| 2002 | Information requested for search |

### Option `2001` — Ease of finding available train seats

| subOptionId | Label |
|-------------|--------|
| 2008 | Connecting Trains |
| 2005 | Recommended options |
| 2006 | redRail confirm |
| 2007 | Trains to/from nearby stations |

### Option `2002` — Ease of finding Seat Guarantee option

| subOptionId | Label |
|-------------|--------|
| 2009 | Seat getting confirmed |
| 2010 | Price of Seat Guarantee |
| 2011 | Terms & Conditions of Seat Guarantee |
| 2012 | Seat Guarantee 3X Refund |

### Option `2003` — Ease of entering traveler details

| subOptionId | Label |
|-------------|--------|
| 2013 | Amount of information asked |
| 2014 | Ability to add/edit traveler details |
| 2015 | Auto Saving of passenger details |

### Option `2004` — Ease of making payment

| subOptionId | Label |
|-------------|--------|
| 2016 | Choice of payment options |
| 2017 | Speed of making payment |
| 2018 | Discount/Offer information |
| 2019 | Fare information transparency |

### Option `2005` — Ease of applying Offers and Discounts

| subOptionId | Label |
|-------------|--------|
| 2020 | Visibility of Offers |
| 2021 | Number of offers |
| 2022 | Offer application |

### Option `2006` — Ease of entering irctc details

| subOptionId | Label |
|-------------|--------|
| 2023 | Ease of entering IRCTC password |
| 2024 | Ease of entering captcha |
| 2025 | Get new password option |
| 2026 | Change IRCTC username option |

---

## Survey **41** (Rail SG NPS) — option & sub-option map

Source: owner JSON (`SurveyId`: 41).

### Option `2500` — Ease of finding Seat Guarantee Options

| subOptionId | Label |
|-------------|--------|
| 2500 | Number of Seat Guarantee Options |
| 2501 | Relevant results |
| 2502 | Information requested for search |

### Option `2501` — Ease of adding Seat Guarantee while booking train ticket

| subOptionId | Label |
|-------------|--------|
| 2503 | Amount of information asked |
| 2504 | Clarity of benefits |
| 2505 | Clarity of Terms and conditions |

### Option `2502` — Price of Seat Guarantee Premium

| subOptionId | Label |
|-------------|--------|
| 2506 | Affordable price |
| 2507 | High price |
| 2508 | Low price |

### Option `2503` — Ticket confirmation with Seat Guarantee

| subOptionId | Label |
|-------------|--------|
| 2509 | Ticket got confirmed |
| 2510 | Ticket remained waitlist |
| 2511 | Ticket remained RAC |
| 2512 | Ticket remained partially confirmed |

### Option `2504` — Seat Guarantee Premium Refund for RAC/Partially confirmed

| subOptionId | Label |
|-------------|--------|
| 2513 | Premium refund received |
| 2514 | Premium Refund not received |
| 2515 | Refund information transparency |

### Option `2505` — 3X Refund for waitlisted tickets

| subOptionId | Label |
|-------------|--------|
| 2516 | 3X Refund received |
| 2517 | 3X Refund not received |
| 2518 | Refund information transparency |

### Option `2506` — Using 2X voucher to book bus/train

| subOptionId | Label |
|-------------|--------|
| 2519 | Applicability of 2X voucher |
| 2520 | T&Cs for 2X Voucher |
| 2521 | Information Transparency |

---

## Machine-readable map (copy for SQL / Python)

Owner JSON (surveys **40** and **41**) is duplicated here for versioning next to the table doc:

```json
[
  {
    "SurveyId": 40,
    "Options": [
      {
        "optionId": 2000,
        "value": "Ease of train search",
        "subOptions": [
          { "subOptionId": 2000, "value": "Speed of search" },
          { "subOptionId": 2001, "value": "Relevant results" },
          { "subOptionId": 2002, "value": "Information requested for search" }
        ]
      },
      {
        "optionId": 2001,
        "value": " Ease of finding available train seats",
        "subOptions": [
          { "subOptionId": 2008, "value": "Connecting Trains" },
          { "subOptionId": 2005, "value": "Recommended options" },
          { "subOptionId": 2006, "value": "redRail confirm" },
          { "subOptionId": 2007, "value": "Trains to/from nearby stations" }
        ]
      },
      {
        "optionId": 2002,
        "value": "Ease of finding Seat Guarantee option",
        "subOptions": [
          { "subOptionId": 2009, "value": "Seat getting confirmed" },
          { "subOptionId": 2010, "value": "Price of Seat Guarantee" },
          { "subOptionId": 2011, "value": "Terms & Conditions of Seat Guarantee" },
          { "subOptionId": 2012, "value": "Seat Guarantee 3X Refund" }
        ]
      },
      {
        "optionId": 2003,
        "value": "Ease of entering traveler details",
        "subOptions": [
          { "subOptionId": 2013, "value": "Amount of information asked" },
          { "subOptionId": 2014, "value": "Ability to add/edit traveler details" },
          { "subOptionId": 2015, "value": "Auto Saving of passenger details" }
        ]
      },
      {
        "optionId": 2004,
        "value": "Ease of making payment",
        "subOptions": [
          { "subOptionId": 2016, "value": "Choice of payment options" },
          { "subOptionId": 2017, "value": "Speed of making payment" },
          { "subOptionId": 2018, "value": "Discount/Offer information" },
          { "subOptionId": 2019, "value": "Fare information transparency" }
        ]
      },
      {
        "optionId": 2005,
        "value": "Ease of applying Offers and Discounts",
        "subOptions": [
          { "subOptionId": 2020, "value": "Visibility of Offers" },
          { "subOptionId": 2021, "value": "Number of offers" },
          { "subOptionId": 2022, "value": "Offer application" }
        ]
      },
      {
        "optionId": 2006,
        "value": "Ease of entering irctc details",
        "subOptions": [
          { "subOptionId": 2023, "value": "Ease of entering IRCTC password" },
          { "subOptionId": 2024, "value": "Ease of entering captcha" },
          { "subOptionId": 2025, "value": "Get new password option" },
          { "subOptionId": 2026, "value": "Change IRCTC username option" }
        ]
      }
    ]
  },
  {
    "SurveyId": 41,
    "Options": [
      {
        "optionId": 2500,
        "value": "Ease of finding Seat Guarantee Options",
        "subOptions": [
          { "subOptionId": 2500, "value": "Number of Seat Guarantee Options" },
          { "subOptionId": 2501, "value": "Relevant results" },
          { "subOptionId": 2502, "value": "Information requested for search" }
        ]
      },
      {
        "optionId": 2501,
        "value": "Ease of adding Seat Guarantee while booking train ticket",
        "subOptions": [
          { "subOptionId": 2503, "value": "Amount of information asked" },
          { "subOptionId": 2504, "value": "Clarity of benefits" },
          { "subOptionId": 2505, "value": "Clarity of Terms and conditions" }
        ]
      },
      {
        "optionId": 2502,
        "value": "Price of Seat Guarantee Premium",
        "subOptions": [
          { "subOptionId": 2506, "value": "Affordable price" },
          { "subOptionId": 2507, "value": "High price" },
          { "subOptionId": 2508, "value": "Low price" }
        ]
      },
      {
        "optionId": 2503,
        "value": "Ticket confirmation with Seat Guarantee",
        "subOptions": [
          { "subOptionId": 2509, "value": "Ticket got confirmed" },
          { "subOptionId": 2510, "value": "Ticket remained waitlist" },
          { "subOptionId": 2511, "value": "Ticket remained RAC" },
          { "subOptionId": 2512, "value": "Ticket remained partially confirmed" }
        ]
      },
      {
        "optionId": 2504,
        "value": "Seat Guarantee Premium Refund for RAC/Partially confirmed",
        "subOptions": [
          { "subOptionId": 2513, "value": "Premium refund received" },
          { "subOptionId": 2514, "value": "Premium Refund not received" },
          { "subOptionId": 2515, "value": "Refund information transparency" }
        ]
      },
      {
        "optionId": 2505,
        "value": "3X Refund for waitlisted tickets",
        "subOptions": [
          { "subOptionId": 2516, "value": "3X Refund received" },
          { "subOptionId": 2517, "value": "3X Refund not received" },
          { "subOptionId": 2518, "value": "Refund information transparency" }
        ]
      },
      {
        "optionId": 2506,
        "value": "Using 2X voucher to book bus/train",
        "subOptions": [
          { "subOptionId": 2519, "value": "Applicability of 2X voucher" },
          { "subOptionId": 2520, "value": "T&Cs for 2X Voucher" },
          { "subOptionId": 2521, "value": "Information Transparency" }
        ]
      }
    ]
  }
]
```

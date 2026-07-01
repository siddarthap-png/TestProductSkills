# Table: `mum_datalake.ugc.nps_survey_response`

> **Owner-confirmed** context (RedRail NPS **responses**).  
> **Column list:** From **DataPlatform MCP** `dataplatformCatalogTables` / `dataplatformCatalogColumns` (multiple semantic searches; tool returns a capped set per query). **Reconcile** with Athena `DESCRIBE mum_datalake.ugc.nps_survey_response` or Glue before production SQL.

## Summary

| Field | Value |
|-------|--------|
| **Catalog table** | `mum_datalake.ugc.nps_survey_response` |
| **Purpose** | **NPS survey responses**: captures the **score choice** and metadata tied to an **`order_number`**. For **`survey_id IN (40, 41)`**, this slice is **Rail Booking** vs **Rail SG** only (same id semantics as `mum_datalake.ugc.nps_survey_request_sent`). |
| **Raw grain** | **One row per ingested response line** (per `key` and/or line-level keys); multiple rows **can** exist for the same **`order_number`**. |
| **Analytical grain (required)** | **Exactly one row per `(order_number, survey_id)`** for NPS scoring and reporting: when duplicates exist, keep only the row with the **latest `received_on`** (UTC); tie-break with **`key` DESC** (or owner rule) if **`received_on`** ties. |
| **Primary / natural keys** | At raw grain: **`key`** (string) per catalog — **confirm** with MRI. After **latest-`received_on` dedupe** per `(order_number, survey_id)`, that composite is unique for analysis. |
| **Default time column (pruning + response time)** | **`received_on`** — **`timestamp` stored in UTC.** |
| **Partition columns** | **TBD** — confirm Iceberg / Glue partitions for scan planning. |

## RedRail scope (`survey_id` → `nps_name`)

Same mapping as **`mum_datalake.ugc.nps_survey_request_sent`**:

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

**RedRail mandatory predicate:** `survey_id IN (40, 41)` — **Rail-only** ids (no bus/hotel cross-LOB in this slice).

## One `order_number` → one NPS score (`question_option_id`)

For **all analysis and reporting**, each **`order_number`** (within a given **`survey_id`**) must contribute **at most one** **`question_option_id`** used to build **`nps_score_0_10`** and headline NPS:

1. Apply **`survey_id IN (40, 41)`** and **bounded `received_on` (UTC)**.
2. If multiple rows share the same **`(order_number, survey_id)`**, keep **only** the row with the **maximum `received_on`** (latest response wins).
3. If still tied on **`received_on`**, pick a single row using an explicit tie-break (**`key` DESC** or MRI-approved rule) so the result is deterministic.
4. **`question_id` vs `survey_id`:** For each **`survey_id`**, the ladder **`question_id`** is **fixed**—there is **no** case of two different **`question_id`** values for the same **`survey_id`** in this flow; dedupe by **`(order_number, survey_id)`** is sufficient for headline NPS.

**IST daily windows:** When the report grain is **IST calendar day**, do **not** use naive UTC midnight bounds only—use a **one-day IST buffer** on `received_on` (UTC) then **filter** on **`CAST(received_on AT TIME ZONE 'Asia/Kolkata' AS date)`** for the exact IST date range so border days are complete (see `sql/daily_nps_responses_and_score_by_channel.sql` in the Rail NPS agent).

After this step, **`question_option_id`** on the surviving row is the **sole** score input for NPS math for that order.

**Example pattern (adjust engine / CTE names):**

```sql
-- illustrative: latest response per (order_number, survey_id)
, ranked AS (
  SELECT
    *,
    ROW_NUMBER() OVER (
      PARTITION BY order_number, survey_id
      ORDER BY received_on DESC, key DESC
    ) AS rn
  FROM mum_datalake.ugc.nps_survey_response
  WHERE survey_id IN (40, 41)
    AND received_on >= TIMESTAMP '...' /* UTC lower */
    AND received_on <  TIMESTAMP '...' /* UTC upper */
)
SELECT * FROM ranked WHERE rn = 1
```

## NPS 0–10 score from `question_option_id`

- **`question_option_id`** is the **value the user selected** on the **0–10** recommend scale (per product owner).
- **Sentinel remap:** **`question_option_id = 17`** must be treated as **`0`** for all NPS banding and headline metrics (data quirk).

**Canonical normalized score (use in metrics):**

```sql
CASE
  WHEN question_option_id = 17 THEN 0
  ELSE question_option_id
END AS nps_score_0_10
```

Then apply standard bands on **`nps_score_0_10`**: detractors 0–6, passives 7–8, promoters 9–10. **Confirm** with MRI whether any other sentinel codes exist.

**`nps_calculated_score` (int):** Catalog describes a **calculated** NPS field—**confirm** with owners whether reporting should use **`nps_score_0_10`** (from `question_option_id`) as source of truth, or `nps_calculated_score`, or both for QA.

## Time zone rules (UTC → IST) — **required for reporting**

1. **`received_on`** is stored in **UTC**.
2. Convert for IST wall time: `CAST(received_on AT TIME ZONE 'Asia/Kolkata' AS TIMESTAMP)`.
3. IST calendar date: `CAST(received_on AT TIME ZONE 'Asia/Kolkata' AS date)` as **`received_on_ist_date`**.
4. Aggregate by **day / week / month / year** using IST-derived expressions / `date_trunc` (verify engine).

**Pruning:** Always use **bounded `received_on` in UTC** in `WHERE` (mandatory filter); compute IST in `SELECT` / outer aggregates.

## Mandatory filters

| ID | Predicate (SQL) | Reason |
|----|-------------------|--------|
| **M-rail** | `survey_id IN (40, 41)` | Rail Booking + Rail SG responses only. |
| **M-received-on-utc** | **Bounded `received_on` in UTC** (literals as **UTC**) | Partition pruning + defined reporting window; **required** unless user waives with rationale. |

Merge with **`context/GLOBAL_FILTERS.md`** when applicable.

## `feedback` (optional sentiment / text)

- **`feedback`** (`string`): free-text comments when the user leaves them.
- Use only within **privacy / retention** policy; do not broad-export PII.
- Typical use: **sentiment scoring**, topic tagging, or verbatim appendices for detractor deep-dives—scope per stakeholder.

## Column definitions (from DataPlatform catalog MCP)

> **PII:** `email`, `mobile_number` — minimize selection in shared extracts.

| Column | Type (catalog) | Definition / semantics |
|--------|----------------|-------------------------|
| `business_unit` | int | Business unit associated with the response. |
| `channel` | string | Channel the response was submitted through (app, web, email, etc.). |
| `country_code` | int | Respondent country code. |
| `email` | string | Email (PII). |
| `event` | string | Event context for the response. |
| `event_type` | string | Event type (e.g. purchase / cancellation per catalog examples). |
| `feedback` | string | **Free-text** feedback; optional sentiment analysis. |
| `kafka_offset` | bigint | Kafka offset. |
| `kafka_partition` | int | Kafka partition. |
| `kafka_timestamp` | bigint | Kafka stream time. |
| `kafka_topic` | string | Kafka topic name. |
| `key` | string | Unique id per survey response (per catalog). |
| `language` | int | Language code. |
| `mobile_number` | string | Mobile (PII). |
| `nps_calculated_score` | int | Catalog: calculated NPS—**confirm** use vs `question_option_id` mapping. |
| `order_number` | string | Order / transaction id for the response. |
| `question_id` | int | Survey question id—use to isolate **ladder** question if multiple rows per order. |
| `question_option_id` | int | **Selected option**; **0–10 ladder** with **17 → 0** remap (see above). |
| `received_on` | timestamp | **When the response was received** — **UTC**; **mandatory filter** column. |
| `redbus_userid` | bigint | User id (**note catalog spelling** `redbus_userid`, not `redbus_user_id`). |
| `survey_id` | int | Survey program; **40 / 41** for Rail Booking / Rail SG. |
| `timestamp` | bigint | Unix epoch when response recorded (per catalog). |

## Measures vs dimensions

- **Measures:** Counts of responses; **NPS** from normalized **`nps_score_0_10`**; distribution buckets; optional **% with non-null `feedback`**.
- **Dimensions:** `nps_name` / `survey_id`, **`channel`**, IST date/week/month/year, `country_code`, `language`, `business_unit`, `question_id`.

## Joins

| Direction | Other table | Keys | Notes |
|-----------|-------------|------|-------|
| Outbound | `mum_datalake.ugc.nps_survey_request_sent` | **`order_number` AND `survey_id`** | **Join only after deduping both sides** to one row per **`(order_number, survey_id)`**: **latest `received_on`** on **response**, **latest `sent_on`** on **request_sent** (see `tables/mum_datalake.ugc.nps_survey_request_sent.md`). Then join on **`order_number`**, **`survey_id`** → **1:1** at order×survey grain for funnel / response-rate / matched NPS work. |
| Outbound | `mum_datalake.rails_user_interaction.rail_booking_meta` | **`order_number` = `order_uuid`** — **confirm** | Prefer joining **from** the **deduped** response (or send) dataset so each **`order_uuid`** appears once per analysis grain. |
| Outbound | `mum_datalake.ugc.nps_survey_info_response` | **`order_number` = `tin`** AND **`survey_id`** | **Journey follow-up** (multi-select options in **`survey_info`**); see `tables/mum_datalake.ugc.nps_survey_info_response.md`. |

See **`JOIN_REGISTRY.md`** for the registered **request_sent ↔ response** and **info_response** join rows.

## Pitfalls

- **Duplicate `order_number`:** Never aggregate NPS directly on raw rows without **latest-`received_on` dedupe** per **`(order_number, survey_id)`**, or counts and scores will be wrong.
- **Ladder `question_id`:** Constant per **`survey_id`** for this product flow; optional explicit `question_id` filter is for hygiene only, not required to resolve ambiguity.
- **`question_option_id` outliers:** After **17→0**, validate remaining values are within **0–10** (or document allowed NULLs / skips).
- **Dual score columns:** Align **`nps_calculated_score`** vs **`question_option_id`** with MRI before publishing headline NPS.
- **Catalog coverage:** MCP search may omit columns—**DESCRIBE** the table before locking production SQL.

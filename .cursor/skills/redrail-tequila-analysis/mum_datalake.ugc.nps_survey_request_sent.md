# Table: `mum_datalake.ugc.nps_survey_request_sent`

> **Owner context:** NPS **survey request sent** events (invites) tied to **`order_number`**. The table can hold **many** `survey_id` values across the org; for **RedRail send-volume / NPS workflows**, use **`survey_id IN (40, 41)`** plus the **`nps_name`** `CASE` below. **`survey_id = 40`** is **only** Rail Booking NPS and **`survey_id = 41`** is **only** Rail SG NPS—so **that filter does not admit bus or hotel** sends; there is **no cross-LOB leakage** in the 40/41 slice.  
> **Column list:** Consolidated from **DataPlatform MCP** `dataplatformCatalogTables` / `dataplatformCatalogColumns` (several semantic searches; the catalog tool returns top matches per query). **Reconcile** with Athena `DESCRIBE mum_datalake.ugc.nps_survey_request_sent` or Glue if any column is missing.

## Summary

| Field | Value |
|-------|--------|
| **Catalog table** | `mum_datalake.ugc.nps_survey_request_sent` |
| **Purpose** | Records **NPS survey requests sent** to users in the context of a **transaction** (`order_number`). For **`survey_id IN (40, 41)`**, use for **Rail** send volume (e.g. daily / by **`channel_sent_by`**) only—those IDs are **Rail-specific** by definition. |
| **Raw grain** | **One row per NPS send event** (per catalog: `key` / `order_number` / `acknowledgement_id`); **multiple sends** can exist for the same **`(order_number, survey_id)`**. |
| **Analytical grain (required for joins to response & order-level send metrics)** | **Exactly one row per `(order_number, survey_id)`**: when duplicates exist, keep only the row with the **latest `sent_on`** (UTC); tie-break with **`key` DESC** (or MRI rule) if **`sent_on`** ties. |
| **Primary / natural keys** | **`key`** (string) and/or **`acknowledgement_id`** (bigint) described in catalog as unique per request — **confirm** which is authoritative for dedupe. |
| **Default time column (pruning + business send time)** | **`sent_on`** — **`timestamp` stored in UTC.** |
| **Partition columns** | **TBD** — not returned by catalog column search; confirm Iceberg / Glue partition keys for scan planning (do not assume without verification). |

## RedRail scope (`survey_id` → `nps_name`)

| `survey_id` | `nps_name` (use in SELECT) |
|-------------|----------------------------|
| 40 | Rail Booking NPS |
| 41 | Rail SG NPS |

```sql
CASE
  WHEN survey_id = 40 THEN 'Rail Booking NPS'
  WHEN survey_id = 41 THEN 'Rail SG NPS'
END AS nps_name
```

**RedRail mandatory predicate:** `survey_id IN (40, 41)`. This slice is **exclusively Rail** (40 = Rail Booking NPS, 41 = Rail SG NPS); it is **not** a generic “vertical filter” on a mixed bus/rail/hotel stream—**bus/hotel NPS sends do not appear** under these `survey_id` values.

## Time zone rules (UTC → IST) — **required for reporting**

1. **`sent_on`** is stored in **UTC** (instant).
2. For **every reporting grain** (IST calendar **day / week / month / year**), convert directly to Kolkata (no intermediate `AT TIME ZONE 'UTC'`):
   - `CAST(sent_on AT TIME ZONE 'Asia/Kolkata' AS TIMESTAMP)` → IST wall time.
3. Derive IST calendar date when needed:
   - `CAST(sent_on AT TIME ZONE 'Asia/Kolkata' AS date)` → **`sent_on_ist_date`**
4. **Aggregate** on the IST-derived expression (or `date_trunc` on it) per stakeholder ask:
   - **Day:** group by `CAST(sent_on AT TIME ZONE 'Asia/Kolkata' AS date)`
   - **Week / month / year:** use `date_trunc('week'|'month'|'year', CAST(sent_on AT TIME ZONE 'Asia/Kolkata' AS TIMESTAMP))` (verify **Athena / Trino** `date_trunc` signature for your engine).

**Pruning:** Always apply a **bounded predicate on `sent_on` in UTC** (see mandatory filters) so the engine can prune; compute IST **after** the row set is restricted (or in the same SELECT with equivalent UTC bounds).

## Mandatory filters

| ID | Predicate (SQL) | Reason |
|----|-------------------|--------|
| **M-rail** | `survey_id IN (40, 41)` | Selects **only** Rail Booking (40) and Rail SG (41) programs; **no bus/hotel** rows carry these ids, so **no cross-LOB leakage** in this slice. |
| **M-sent-on-utc** | **Bounded `sent_on` in UTC**, e.g. `sent_on >= TIMESTAMP '2025-04-01 00:00:00' AND sent_on < TIMESTAMP '2025-05-01 00:00:00'` with literals interpreted as **UTC** | **Required** on every query touching this table unless the user explicitly waives with rationale; avoids full scans and fixes the window. |

Merge with **`context/GLOBAL_FILTERS.md`** when those predicates apply (e.g. test accounts — add here if/when a column exists).

## Latest send per `(order_number, survey_id)`

For **order-level send volume**, **joins to `nps_survey_response`**, and any metric that must not double-count an order:

1. Apply **`survey_id IN (40, 41)`** and **bounded `sent_on` (UTC)**.
2. **Dedupe** to one row per **`(order_number, survey_id)`** using **latest `sent_on`** (same tie-break guidance as the response table: **`key` DESC** unless MRI specifies otherwise).

**Illustrative pattern:**

```sql
, ranked AS (
  SELECT
    *,
    ROW_NUMBER() OVER (
      PARTITION BY order_number, survey_id
      ORDER BY sent_on DESC, key DESC
    ) AS rn
  FROM mum_datalake.ugc.nps_survey_request_sent
  WHERE survey_id IN (40, 41)
    AND sent_on >= TIMESTAMP '...' /* UTC */
    AND sent_on <  TIMESTAMP '...' /* UTC */
)
SELECT * FROM ranked WHERE rn = 1
```

**Join to response:** After **both** tables are deduped this way, join on **`order_number` AND `survey_id`** (see **`JOIN_REGISTRY`**).

## Column definitions (from DataPlatform catalog MCP)

> **Sensitive:** `email`, `mobile_number` — treat per org PII policy; avoid selecting in broad extracts.

| Column | Type (catalog) | Definition / semantics |
|--------|----------------|---------------------------|
| `acknowledgement_id` | bigint | Unique id per survey request (per catalog). |
| `already_submitted` | boolean | Whether the user already submitted the survey for this request (per catalog). |
| `business_unit` | int | Business unit that sent the request. |
| `channel_sent_by` | string | Channel the request was sent on (e.g. email, SMS). |
| `country_code` | int | Country numeric code. |
| `created_date` | timestamp | Created timestamp (per catalog; semantics vs `sent_on` — confirm with MRI). |
| `email` | string | Email address (PII). |
| `empty_check` | int | Catalog: **1** = sent successfully, **0** = not (confirm enum). |
| `event` | string | Event that triggered the request (e.g. booking completion). |
| `event_date` | timestamp | Event date/time (per catalog; confirm vs `sent_on`). |
| `event_type` | string | e.g. `email_sent`, `sms_sent` (per catalog examples). |
| `kafka_partition` | int | Kafka partition of the source message. |
| `kafka_timestamp` | bigint | Kafka-side timestamp (per catalog). |
| `key` | string | Unique identifier for each request (per catalog). |
| `language` | int | Language preference **code** (link to codebook if reporting labels). |
| `mobile_number` | string | Mobile (PII). |
| `modify_date` | timestamp | Last modified (per catalog). |
| `operator` | string | Catalog description references bus context; for **`survey_id IN (40, 41)`** rows are **Rail**—confirm how this column is populated (nullable / reused) for rail if used in reporting. |
| `order_number` | string | **Transaction** identifier the NPS send is tied to. |
| `redbus_user_id` | bigint | User id. |
| `sent_on` | timestamp | **When the NPS request was sent** — **UTC**; **mandatory filter** column. |
| `sent_on_in_long` | bigint | Alternate long representation of send time (per catalog). |
| `survey_id` | int | Survey program id — **40 / 41** for Rail Booking / Rail SG. |
| `taken_on` | string | Catalog: when request was sent (string form — prefer **`sent_on`** for analytics unless owners say otherwise). |
| `timestamp` | bigint | Unix epoch style send time (per catalog). |
| `url` | string | Survey URL. |

## Measures vs dimensions

- **Additive (at send grain):** `COUNT(*)` for **sends**; `COUNT(DISTINCT order_number)` or `COUNT(DISTINCT key)` only after **dedupe rules** are confirmed.
- **Dimensions:** `nps_name` / `survey_id`, **`channel_sent_by`**, IST-derived **day/week/month/year**, `country_code`, `business_unit`, `event`, `event_type`, `language` (decoded).

## Joins from this table

| Direction | Other table | Keys | Notes |
|-----------|-------------|------|-------|
| Outbound | `mum_datalake.ugc.nps_survey_response` | **`order_number` AND `survey_id`** | **Dedupe both tables** to latest **`sent_on`** / **`received_on`** per **`(order_number, survey_id)`** first → **1:1** at that grain. See **`tables/mum_datalake.ugc.nps_survey_response.md`**. |
| Outbound | `mum_datalake.ugc.nps_survey_info_response` | **`order_number` = `tin`** AND **`survey_id`** | **Journey follow-up** survey; **`survey_info`** encoding and option maps in **`tables/mum_datalake.ugc.nps_survey_info_response.md`**. |
| Outbound | `mum_datalake.rails_user_interaction.rail_booking_meta` | **`order_number` = `order_uuid`** (or normalized cast) — **TBD confirm** | Apply **M-rail** + **M-sent-on-utc**; join from **deduped** send data when pairing to booking so **`order_uuid`** is not duplicated. |

## Pitfalls

- **Duplicate `(order_number, survey_id)`:** Do not join to **`nps_survey_response`** or count **distinct orders** on raw sends without **latest-`sent_on` dedupe** when multiple sends exist.
- **Other `survey_id` values:** Queries **without** `survey_id IN (40, 41)` can include **non–Rail** NPS programs—only use that broader slice if the question explicitly requires all LOBs. The **40/41 slice remains Rail-only** (no bus/hotel cross-LOB leakage for those ids).
- **Multiple time columns:** Prefer **`sent_on` (UTC)** for mandatory bounds and IST conversion; reconcile `event_date` / `created_date` / `timestamp` with owners before using interchangeably.
- **Catalog search coverage:** MCP column search is **semantic and capped**; validate full schema in Glue/Athena before production SQL.

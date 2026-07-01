# Table: `mum_datalake.rails_user_interaction.search_details`

> **Owner-confirmed** context (RedRail search). Schema name is **`rails_user_interaction`** (with an **s**).

## Summary

| Field | Value |
|-------|--------|
| **Catalog table** | `mum_datalake.rails_user_interaction.search_details` (filename / catalog discovery). |
| **SQL in this repo / MCP execution** | **`rails_user_interaction.search_details`** only — **do not** prefix with **`mum_datalake.`** (execution error). See **`context/GLOBAL_FILTERS.md`** G3. |
| **Purpose** | **RedRail user search** events: one row per **search**; feeds which trains/coaches were returned (`train_details`, etc.). |
| **Grain** | **One row per search event** (per MRI row / `mri_uuid`). |
| **Primary key** | **`mri_uuid`** — unique identifier assigned by MRI to each record. |
| **Mandatory time column** | **`__time`** — stored in **UTC**. **Every query must apply a bounded filter on `__time`** (no unbounded scans). |
| **Standard `event_type` filter** | Default **`event_type = 'BOOKING_GET_ROUTES'`** with **`__time`** (see **`event_type`** section below). |
| **Distribution keys (catalog)** | `__time`, `channel`, `os` |

## Time zone & reporting (`__time`)

1. **`__time`** is in **UTC** (same convention as **`time_of_event`** on `rail_booking_meta`).
2. **Mandatory filter:** always restrict **`__time`** to a finite UTC range (partition pruning / cost).
3. **For reporting (IST):** convert to IST, **then** aggregate at the grain the user needs (**day / week / month**, etc.).

```sql
-- IST wall time (Athena / Trino: Spark from_utc_timestamp is not supported)
CAST(__time AT TIME ZONE 'Asia/Kolkata' AS TIMESTAMP) AS __time_ist

-- Example: IST calendar day of search (for daily rollups)
CAST(__time AT TIME ZONE 'Asia/Kolkata' AS date) AS search_date_ist

-- Week / month: use date_trunc on __time_ist (or equivalent) per question
```

Use **UTC bounds on `__time`** in `WHERE` for pruning; compute IST dimensions in `SELECT` / `GROUP BY` as above.

## `doj` vs `__time`

- **`__time`** — when the search happened (event time; **UTC**; filter + convert to IST for reporting / DOI-style day buckets).
- **`doj`** — **date of journey the user searched for** (travel intent). **`doj` is already persisted as an IST calendar `date`** on this table (same convention as **`user_interaction.search_details.doj`**). **Do not** apply UTC→IST conversion to **`doj`** when aligning to India travel day or computing advance purchase vs IST DOI from **`__time`**. **Do not** use `doj` as a substitute for search event time.

## Derived channel (for analysis & joins)

Raw columns **`channel`**, **`os`**, and **`business_unit`** define the **product channel** used in analysis. The canonical **`CASE`** expression below maps them to the same vocabulary as **`mum_datalake.rails_user_interaction.rail_booking_meta.channel`** so you can **`JOIN`** search-side data to booking meta on this derived value.

Use this expression whenever analysis needs **RB_ANDROID / RR_IOS / …** style channel (not the raw `channel` alone):

```sql
CASE
  WHEN channel = 'MOBILE_APP' AND os = 'Android' AND business_unit = 'RAILS'   THEN 'RB_ANDROID'
  WHEN channel = 'MOBILE_APP' AND os = 'iOS'     AND business_unit = 'RAILS'   THEN 'RB_IOS'
  WHEN channel = 'MOBILE_APP' AND os = 'Android' AND business_unit = 'REDRAIL' THEN 'RR_ANDROID'
  WHEN channel = 'MOBILE_APP' AND os = 'iOS'     AND business_unit = 'REDRAIL' THEN 'RR_IOS'
  WHEN channel = 'WEB_DIRECT'     THEN 'DESKTOP'
  WHEN channel = 'MOBILE_WEB'     THEN 'MOBILEWEB'
  WHEN channel = 'SNAPMINT_MOBWEB' THEN 'SNAPMINT_MOBILEWEB'
  ELSE 'OTHERS'
END AS rail_channel  -- join to rail_booking_meta.channel on this alias
```

Use **`AS rail_channel`** so the result does not shadow the base column **`channel`**. (If you intentionally emit **`AS channel`**, qualify the source as **`t.channel`** in the same `SELECT` to avoid ambiguity.)

## Mandatory filters

| ID | Predicate | Reason |
|----|-------------|--------|
| M1 | **Bounded `__time`** in UTC (e.g. `__time >= TIMESTAMP '...' AND __time < TIMESTAMP '...'`). | Required for every query unless the user explicitly waives with rationale. |
| M2 | **`event_type = 'BOOKING_GET_ROUTES'`** (exact string; no trailing space). | **Default for all search metrics** (totals, funnels, etc.). Avoids double-counting: **`BOOKING_CONNECTING_TRAINS`** fires on top of the same user search under conditions you do not need to model here, and uses a **different `mri_uuid`** for the same search, which would inflate counts if included. |

**Exception:** include **`BOOKING_CONNECTING_TRAINS`** (with or without **`BOOKING_GET_ROUTES`**, per analysis design) **only when the user explicitly asks** for that API / behaviour.

## `event_type` (API behaviour)

| Value | Role |
|-------|------|
| **`BOOKING_GET_ROUTES`** | Called for **every** user search (baseline route search API). **Use this alone** when you need **total number of searches** or any default search-volume metric. |
| **`BOOKING_CONNECTING_TRAINS`** | An **additional** API call on top of **`BOOKING_GET_ROUTES`** when certain predefined conditions are met (details not required for standard metrics). **Do not** fold into default search counts. |

**Counting rule:** one logical search can produce **two rows** with different **`mri_uuid`** values if both event types are present — counting rows or distinct `mri_uuid` without filtering to **`BOOKING_GET_ROUTES`** **duplicates** the same user search.

## Column definitions (owner + catalog)

### Identity & session

| Column | Type | Definition |
|--------|------|------------|
| **`mri_uuid`** | string | MRI **unique id per row** (primary natural key). |
| **`mri_session_id`** | string | redBus session id (catalog: new session after ~**30 min** inactivity). |
| **`mri_client_id`** | string | redBus **device** identifier. |
| **`rb_user_id`** | bigint | redBus **account** id when present. |
| **`user_type`** | string | User segment (catalog; extend allowed values here if you document enums). |
| **`is_new_user_rail`** | boolean | **`true` / `false`:** whether the user was a **new user to rail** at this search (per owner). |

### When & where

| Column | Type | Definition |
|--------|------|------------|
| **`__time`** | timestamp | **Search event time (UTC)** — mandatory filter; IST reporting via conversion above. |
| **`request_time_stamp`** | bigint | Same instant in **13-digit epoch** form (catalog). |
| **`doj`** | date | **Date of journey searched for** (travel date intent). **Already IST** calendar date in storage — use as-is for DOJ; only **`__time`** needs UTC→IST for search incidence. |
| **`country`** | string | Country (e.g. **`IND`** in samples). |
| **`currency`** | string | ISO currency (`INR`, `MYR`, `VND`, `UNKNOWN`, …). |
| **`business_unit`** | string | Used with **`channel`** and **`os`** in the **derived `rail_channel`** `CASE` above. |

### Channel & device (raw)

| Column | Type | Definition |
|--------|------|------------|
| **`channel`** | string | Raw access path: e.g. `MOBILE_APP`, `MOBILE_WEB`, `WEB_DIRECT` (catalog samples). |
| **`os`** | string | `Android`, `iOS` (catalog samples). |
| **`app_code`** | bigint | App / build version code. |
| **`request_url`** | string | API URL for the search request. |

### Sort & filter (nullable)

| Column | Type | Definition |
|--------|------|------------|
| **`sort_type`** | int (coded) | **Type of sort** applied; **numeric codebook** (document codes separately). **`NULL`** when no sort was used. |
| **`sort_order`** | int (coded) | **Ascending vs descending** sort; **numeric codebook**. **`NULL`** when no sort was used. |
| **`filter_type`** | array&lt;int&gt; (or int if simplified in view) | **Type(s) of filter** used; **number-coded**. **`NULL`** when no filter was used. |
| **`filter_value`** | array&lt;array&lt;string&gt;&gt; (or as materialized in your table) | **Filter values** applied; **number-coded** per owner (align storage type with actual Iceberg column). **`NULL`** when no filter was used. |

**Analysis note:** some use cases need **non-sort, non-filter** metrics — restrict to `sort_type IS NULL AND filter_type IS NULL` (and matching `filter_value` null / empty per your null rules) **only when** the question asks for “clean” search behaviour without those options.

### Outcome & flags

| Column | Type | Definition |
|--------|------|------------|
| **`status`** | boolean | **`true`** when the search API **response was successful** (catalog). |
| **`err_code`** | string | Business/technical error code when applicable. |
| **`event_type`** | string | Which search-related API row this is — see **`event_type` (API behaviour)** above. **Standard filter:** `event_type = 'BOOKING_GET_ROUTES'`. |
| **`is_unified_srp_call`** | boolean (TBD if int) | **`true`/`false`:** whether the **search page was loaded via bus (unified) search** vs not (owner definition). |

### Route / request

| Column | Type | Definition |
|--------|------|------------|
| **`src_code`** | string | Searched **source** code. Join to **`distance_mapping.src_station_code`** (and **`dest_code`** → **`dest_station_code`**) for txn-backed **`distance_km`** — see **`distance_mapping.md`**. |
| **`dest_code`** | string | Searched **destination** code. |

### Network & ops

| Column | Type | Definition |
|--------|------|------------|
| **`client_ip`** | string | Client IP (may be user or server path — sensitive). |
| **`remote_ip`** | string | Remote IP metadata. |
| **`mri_sys_location`** | string | Internal MRI ETL cluster / region marker. |

## Measures vs dimensions

- **Search volumes:** apply **`event_type = 'BOOKING_GET_ROUTES'`** (mandatory **M2**), then `COUNT(*)` or `COUNT(DISTINCT mri_uuid)` at search grain; use IST-derived date for India daily/weekly/monthly buckets.
- **Channel mix:** always use **`rail_channel`** `CASE` for comparability with **`rail_booking_meta.channel`**.

## Joins

| Direction | Other table | On | Notes |
|-----------|-------------|-----|-------|
| To booking | `mum_datalake.rails_user_interaction.rail_booking_meta` | **`rail_channel` = `rail_booking_meta.channel`** (after applying the `CASE` on search) | Aligns RedRail **search** product channel to **booking** channel. Add time/user keys as your use case requires. |
| To route distance | `mum_datalake.rails_user_interaction.distance_mapping` | **`src_code` = `src_station_code`**, **`dest_code` = `dest_station_code`** | **N:1**; **left join**. **`distance_km`**; daily refresh. See **`distance_mapping.md`**. |
| To SRP inventory (search + train + coach) | `mum_datalake.rails_user_interaction.search_train_coach` | **`mri_uuid`** (+ bounded **`__time` UTC**; **`event_type = 'BOOKING_GET_ROUTES'`**) | **1 search : N coach slots** | **Prefer** over manual 3-way join when coach-level fields are needed. See **`search_train_coach.md`**. |
| To trains | `mum_datalake.rails_user_interaction.train_details` | **`mri_uuid`** (owner-confirmed; same value on both tables for a search). Optional: **`mri_session_id`**, **`mri_client_id`**. Bounded **`__time` (UTC)** on both sides. | **1 search : N trains**; aggregate `train_details` before join if output grain is search-level. Use **`search_train_coach`** if coach fields are also required. See `train_details.md`. |
| To traveller / payment / booking (funnel) | `traveller_page_details`, `order_details`, **`rail_booking_meta`** (preferred) | **Optional:** `mri_session_id` + downstream time in **SRP window** (`LEAD(__time)` on search rows, **6h** tail) | **Not mandatory.** Booking downstream: **`rail_booking_meta`**, not **`rail_ticket_events`**, unless raw ticket fields are required. See **`context/RAIL_FUNNEL_TIMESTAMP_ATTRIBUTION.md`**. |

## Pitfalls

- Do not filter only on IST-derived date without a **UTC `__time` range`** — you lose partition pruning.
- **`doj` is IST in storage; `__time` is UTC** — convert **`__time`** for India incidence dates; use **`doj` as-is** for travel date (e.g. **`ap_days`** vs IST DOI from **`__time`**).
- Raw **`channel`** ≠ reporting **`rail_channel`**; do not compare raw search `channel` directly to **`rail_booking_meta.channel`** without the `CASE`.
- Omitting **`event_type = 'BOOKING_GET_ROUTES'`** when counting searches can **double-count** the same user search because **`BOOKING_CONNECTING_TRAINS`** uses another **`mri_uuid`** for the same underlying search.

## Column inventory caveat

MRI semantic catalog search may omit columns; extend this file when schema tools show new fields.

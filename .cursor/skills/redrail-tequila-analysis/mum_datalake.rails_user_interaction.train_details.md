# Table: `mum_datalake.rails_user_interaction.train_details`

> **Owner-confirmed** context (RedRail search results). Schema name is **`rails_user_interaction`** (with an **s**). Column inventory from MCP table catalog + **`SELECT * … LIMIT 1`** sample (catalog column search returned **no** semantic rows for this table).

## Summary

| Field | Value |
|-------|--------|
| **Catalog table** | `mum_datalake.rails_user_interaction.train_details` |
| **SQL alias (Athena)** | `rails_user_interaction.train_details` |
| **Catalog kind** | **Iceberg** (`Glue` storage), per MCP table search. |
| **Purpose** | **Train-level search results (SRP tuples):** one row per **inventory tuple** shown on the search results page. Primary analytics use cases: **how many tuples** were shown, **at what position**, and **inventory type** (direct / nearby / **RE** / **RE + cluster** (`re_cluster`) / alt DOJ). Links to **`search_details`** via **`mri_uuid`**. |
| **Grain** | **One row per SRP tuple** for a search (multiple tuples per search → multiple rows sharing the same **`mri_uuid`**). A tuple is **`(is_recommended, train_position)`**, not **`train_position` alone** — see **SRP tuple position** below. |
| **Primary / natural keys** | **`mri_uuid`** (join to search) + **`srp_tuple_key`** derived from **`is_recommended`** and **`train_position`** — uniquely identifies a slot on the SRP for that search. Do not use **`train_position`** alone. |
| **Mandatory time column** | **`__time`** — stored in **UTC**. **Every query must apply a bounded filter on `__time`** (no unbounded scans). |
| **Distribution keys (catalog)** | `__time`, `channel`, `os` |

## Time zone & reporting (`__time`)

1. **`__time`** is in **UTC** (same convention as **`search_details`** and other `rails_user_interaction` facts).
2. **Mandatory filter:** always restrict **`__time`** to a finite UTC range (partition pruning / cost).
3. **For reporting (IST):** convert to IST, **then** aggregate at the grain the user needs (**day / week / month**, etc.).

```sql
-- IST wall time (Athena / Trino)
CAST(__time AT TIME ZONE 'Asia/Kolkata' AS TIMESTAMP) AS __time_ist

-- Example: IST calendar day of the train-details event
CAST(__time AT TIME ZONE 'Asia/Kolkata' AS date) AS train_details_date_ist
```

Use **UTC bounds on `__time`** in `WHERE` for pruning; compute IST dimensions in `SELECT` / `GROUP BY` as above. See **`context/GLOBAL_FILTERS.md`**.

## `doj` vs `__time`

- **`__time`** — when this train row was recorded (event time; **UTC**; filter + convert to IST for incidence reporting).
- **`doj`** — **date of journey** for the search context (travel intent). Align with **`search_details.doj`**: treat as **IST calendar `date`** in storage (same convention as search_details); **do not** UTC→IST-convert **`doj`** for India travel-day logic.

## Derived channel (for analysis & joins)

Raw **`channel`**, **`os`**, and **`business_unit`** use the **same canonical `CASE`** as **`search_details`** when you need **RB_ANDROID / RR_IOS / …** vocabulary (e.g. join to **`rail_booking_meta.channel`**).

```sql
CASE
  WHEN channel = 'MOBILE_APP' AND os = 'Android' AND business_unit = 'RAILS'   THEN 'RB_ANDROID'
  WHEN channel = 'MOBILE_APP' AND os = 'iOS'     AND business_unit = 'RAILS'   THEN 'RB_IOS'
  WHEN channel = 'MOBILE_APP' AND os = 'Android' AND business_unit = 'REDRAIL' THEN 'RR_ANDROID'
  WHEN channel = 'MOBILE_APP' AND os = 'iOS'     AND business_unit = 'REDRAIL' THEN 'RR_IOS'
  WHEN channel = 'WEB_DIRECT'      THEN 'DESKTOP'
  WHEN channel = 'MOBILE_WEB'      THEN 'MOBILEWEB'
  WHEN channel = 'SNAPMINT_MOBWEB' THEN 'SNAPMINT_MOBILEWEB'
  ELSE 'OTHERS'
END AS rail_channel
```

Copy is **identical** to **`mum_datalake.rails_user_interaction.search_details.md`** (Derived channel).

## Mandatory filters

| ID | Predicate | Reason |
|----|-------------|--------|
| **M1** | **Bounded `__time`** in UTC (e.g. `__time >= TIMESTAMP '…' AND __time < TIMESTAMP '…'`). | Required for every query unless the user explicitly waives with rationale. |

When the analysis is tied to **search-volume** semantics, also apply **`search_details`** filters (especially **`event_type = 'BOOKING_GET_ROUTES'`** on the search side) after joining — see **`search_details`** mandatory **M2**.

## SRP tuple position (`is_recommended` × `train_position`) — owner-confirmed

This table is heavily used to measure **what inventory was shown** and **where** on the search results page (SRP). **`train_position` alone is not sufficient** — the same numeric position means different slots in the **recommended** block vs the **normal** block.

### How the list is structured

On each SRP page load, tuples appear in two **independent** position sequences:

| Block | `is_recommended` | `train_position` | Notes |
|-------|------------------|------------------|--------|
| **Recommended** (top slots) | **`true`** | **`0`**, then **`1`** | Shown **only when recommendations apply** (not on every SRP). When shown, **always at most 2** tuples. Occupies the **first two** visual slots. |
| **Normal** (remaining slots) | **`false`** | **`0`**, **`1`**, **`2`**, … | Non-recommended inventory. **`train_position` resets to `0`** after the recommended block — it does **not** continue from recommended positions. |

**Example order on a page with recommendations:**

| Visual order | `is_recommended` | `train_position` |
|--------------|------------------|------------------|
| 1 | `true` | `0` |
| 2 | `true` | `1` |
| 3 | `false` | `0` |
| 4 | `false` | `1` |
| … | `false` | … |

When recommendations are **not** applicable, only the **normal** block appears (`is_recommended = false`, positions `0`, `1`, …).

### Canonical tuple key (always derive)

**Always** build a composite key; use it for distinct counts, joins at tuple grain, and sort keys:

```sql
-- srp_tuple_key: one slot on the SRP for this search
CONCAT(
  CASE WHEN is_recommended THEN 'rec' ELSE 'norm' END,
  '_',
  CAST(train_position AS VARCHAR)
) AS srp_tuple_key
```

**Tuples shown per SRP (search) page load:**

```sql
COUNT(DISTINCT srp_tuple_key)  -- per mri_uuid (one search)
```

Do **not** use `COUNT(DISTINCT train_position)` or `COUNT(*)` without the recommended/normal distinction — that collapses two different slot `0`s into one.

### Sort order (display / analysis)

Sort tuples the way the UI lists them: **recommended block first**, then **normal block**; within each block ascending **`train_position`**:

```sql
ORDER BY
  CASE WHEN is_recommended THEN 0 ELSE 1 END,  -- recommended first
  train_position ASC
```

Equivalent: `ORDER BY is_recommended DESC, train_position ASC` (boolean **`true`** sorts before **`false`** in descending order).

## Inventory type (owner-confirmed)

Use these flags to tag **what kind of inventory** each tuple represents. Primary columns for standard inventory-mix analysis:

| Column | Inventory tag | Meaning |
|--------|---------------|---------|
| **`cluster_train`** | **`nearby`** (alias: cluster / nearby trains) | Train is shown from **nearby** stations — **source/destination on the tuple do not match** the user’s searched stations but are near the search. **Cluster-only:** `cluster_train = TRUE` and `is_alternate = FALSE`. |
| **`is_alternate`** | **`RE`** | **Route extension (RE):** ticket is for a **longer journey**; the user **boards only at the station they searched**. **RE-only:** `is_alternate = TRUE` and `cluster_train = FALSE`. |
| **`is_alternate` + `cluster_train`** | **`re_cluster`** (RE + cluster) | Tuple is **both** route extension **and** nearby/cluster presentation. **Do not** count these rows in **RE-only** or **cluster-only** buckets. |
| **`is_alt_doj_train`** | **`alt_doj`** | A train on a **different date of journey** than the user searched is shown. |
| **All three inventory flags off** | **`direct`** | **Direct** train inventory: `is_alternate = FALSE`, `cluster_train = FALSE`, and `is_alt_doj_train = FALSE` or **`NULL`**. |

**Canonical `inventory_type` dimension** (mutually exclusive; one label per **`srp_tuple_key`**):

```sql
CASE
  WHEN is_alt_doj_train = TRUE THEN 'alt_doj'
  WHEN is_alternate = TRUE AND cluster_train = TRUE THEN 're_cluster'
  WHEN is_alternate = TRUE AND cluster_train = FALSE THEN 'RE'
  WHEN cluster_train = TRUE AND is_alternate = FALSE THEN 'nearby'
  ELSE 'direct'
END AS inventory_type
```

Priority: **`alt_doj` → `re_cluster` → `RE` → `nearby` → `direct`**. A tuple with **both** `is_alternate` and `cluster_train` maps to **`re_cluster`**, not **`RE`** or **`nearby`**.

### Mutually exclusive counts (default)

For inventory mix, **each tuple (or coach slot) belongs to exactly one type**. **RE-only** and **cluster-only** predicates **exclude** `re_cluster` rows. Do **not** use raw `is_alternate` / `cluster_train` alone for RE or cluster totals — that double-counts **`re_cluster`** tuples.

**Tuple grain** (`srp_tuple_key`):

```sql
COUNT(DISTINCT CASE
  WHEN is_alternate = FALSE
   AND cluster_train = FALSE
   AND (is_alt_doj_train = FALSE OR is_alt_doj_train IS NULL)
  THEN srp_tuple_key
END) AS n_direct_tuples

COUNT(DISTINCT CASE
  WHEN is_alternate = TRUE AND cluster_train = FALSE
  THEN srp_tuple_key
END) AS n_re_tuples

COUNT(DISTINCT CASE
  WHEN cluster_train = TRUE AND is_alternate = FALSE
  THEN srp_tuple_key
END) AS n_nearby_tuples

COUNT(DISTINCT CASE
  WHEN is_alternate = TRUE AND cluster_train = TRUE
  THEN srp_tuple_key
END) AS n_re_cluster_tuples

COUNT(DISTINCT CASE
  WHEN is_alt_doj_train = TRUE
  THEN srp_tuple_key
END) AS n_alt_doj_tuples
```

**Coach grain** (after joining **`coach_details`** on tuple key; same flag predicates on **`train_details`** — count coach rows or **`l1_mapping`** as in owner samples):

```sql
COUNT(CASE
  WHEN is_alternate = FALSE
   AND cluster_train = FALSE
   AND (is_alt_doj_train = FALSE OR is_alt_doj_train IS NULL)
  THEN l1_mapping
END) AS direct_coaches

COUNT(CASE WHEN is_alternate = TRUE AND cluster_train = FALSE THEN l1_mapping END) AS re_coaches
COUNT(CASE WHEN cluster_train = TRUE AND is_alternate = FALSE THEN l1_mapping END) AS cluster_coaches
COUNT(CASE WHEN is_alternate = TRUE AND cluster_train = TRUE THEN l1_mapping END) AS re_cluster_coaches
COUNT(CASE WHEN is_alt_doj_train = TRUE THEN l1_mapping END) AS adoj_coaches
```

Equivalent tuple metrics via **`inventory_type`**: `COUNT(DISTINCT CASE WHEN inventory_type = 're_cluster' THEN srp_tuple_key END)`, etc. The five tuple counts above sum to **`COUNT(DISTINCT srp_tuple_key)`** when every row maps to one type.

### Same `train_number` across multiple tuples (owner-confirmed)

The **same train number** may appear on **more than one tuple** within the same SRP (`mri_uuid`). It can be offered as **different inventory presentations** — e.g. once as **`direct`**, again as **`nearby`**, again as **`RE`**, etc. — each as a **separate row** with its own **`srp_tuple_key`** and **`inventory_type`**.

| Do | Don't |
|----|--------|
| Count inventory and slots with **`COUNT(DISTINCT srp_tuple_key)`** (or by **`inventory_type`** + tuple key). | Treat **`train_number`** as unique per search or dedupe tuples by train number when measuring **inventory mix** or **tuple count**. |
| Analyse **`(mri_uuid, srp_tuple_key)`** or **`(mri_uuid, train_number, inventory_type, …)`** when the question needs train × presentation grain. | Assume one row per train on the SRP. |

**Mix metrics via `inventory_type`** (same buckets as **Mutually exclusive counts**):

```sql
COUNT(DISTINCT CASE WHEN inventory_type = 'direct'      THEN srp_tuple_key END) AS n_direct_tuples
COUNT(DISTINCT CASE WHEN inventory_type = 'nearby'      THEN srp_tuple_key END) AS n_nearby_tuples
COUNT(DISTINCT CASE WHEN inventory_type = 'RE'          THEN srp_tuple_key END) AS n_re_tuples
COUNT(DISTINCT CASE WHEN inventory_type = 're_cluster' THEN srp_tuple_key END) AS n_re_cluster_tuples
COUNT(DISTINCT CASE WHEN inventory_type = 'alt_doj'   THEN srp_tuple_key END) AS n_alt_doj_tuples
-- Sum of the five counts = COUNT(DISTINCT srp_tuple_key)
```

## Column definitions (catalog table blurb + sample row)

MCP **`dataplatformCatalogColumns`** returned **no** per-column definitions for this table; definitions below combine the **table catalog description**, **glossary** terms where they apply, **owner join notes**, and types inferred from a **2026-05-19** sample row. Reconcile with **`DESCRIBE rails_user_interaction.train_details`** before production metrics.

### Identity & session (join to search)

| Column | Type (inferred) | Definition |
|--------|-----------------|------------|
| **`mri_uuid`** | string | **Join key to `search_details`** — same value on both tables for a given search (owner-confirmed). **Not** unique within `train_details` when multiple trains are returned. |
| **`mri_session_id`** | string | redBus session id; **matches** `search_details` for the same search (owner: redundant with `mri_uuid` for joining). |
| **`mri_client_id`** | string | redBus device id; **matches** `search_details` for the same search. |
| **`rb_user_id` / `redbus_user_id`** | — | **Not present** on the sampled schema (2026-05-19). For user/account attributes, join to **`search_details`** on **`mri_uuid`** (search side uses **`rb_user_id`**). |

### When & ingest metadata

| Column | Type (inferred) | Definition |
|--------|-----------------|------------|
| **`__time`** | timestamp | **Event time (UTC)** — mandatory bounded filter; IST reporting via conversion above. |
| **`mri_sys_location`** | string | Internal MRI ETL cluster / region marker (e.g. `MUM`). |
| **`mri_sys_log_timestamp`** | bigint | MRI system log time (epoch ms style in samples). |
| **`kafka_timestamp`** | timestamp | Kafka ingest timestamp — **not** the reporting clock; prefer **`__time`**. |
| **`kafka_partition`** | int | Kafka partition (ingest). |
| **`kafka_offset`** | bigint | Kafka offset (ingest). |
| **`kafka_topic`** | string | Kafka topic (ingest). |
| **`kafka_brokers`** | string | Kafka broker list (ingest). |

### Event & channel (raw)

| Column | Type (inferred) | Definition |
|--------|-----------------|------------|
| **`event_type`** | string | API / event name for this row (sample: `BOOKING_GET_ROUTES`). Align filters with **`search_details.event_type`** when analysing baseline search results. |
| **`communication_type`** | string | Communication / pipeline label (sample: `API Events`). |
| **`channel`** | string | Raw access path (e.g. `MOBILE_APP`). Use **`rail_channel`** `CASE` for reporting. |
| **`os`** | string | `Android`, `iOS`, … |
| **`business_unit`** | string | `RAILS`, `REDRAIL`, … — used in **`rail_channel`** `CASE`. |

### Search route context (user query)

| Column | Type (inferred) | Definition |
|--------|-----------------|------------|
| **`src_code`** | string | **Searched** source code (search route; mirrors `search_details.src_code`). |
| **`dest_code`** | string | **Searched** destination code (search route; mirrors `search_details.dest_code`). |
| **`doj`** | date | **Date of journey** searched for (IST calendar date in storage — same convention as `search_details`). |

### Train identity, SRP slot & inventory type

| Column | Type (inferred) | Definition |
|--------|-----------------|------------|
| **`train_number`** | int / string | **Train number** (Indian Railways numbering). **Not unique per search:** the same number may appear on **multiple tuples** (different **`srp_tuple_key`**) as **direct**, **nearby**, **RE**, **`re_cluster`**, **alt_doj**, etc. Use **`srp_tuple_key`** for SRP slot grain; use **`train_number` + `inventory_type`** (and tuple key) when analysing the same train under different presentations. |
| **`is_recommended`** | boolean | **`true`** — tuple is in the **recommended** block (top of SRP; positions **`0`–`1`** only; max **2** when block is shown). **`false`** — **normal** block; **`train_position`** restarts at **`0`**. See **SRP tuple position**. |
| **`train_position`** | int | **0-based index within its block** (`recommended` or `normal`), **not** global rank on the full page. **Always interpret with `is_recommended`.** |
| **`train_leg_no`** | int (nullable) | Leg index for multi-leg / connecting presentation; **`NULL`** when not applicable (sample). |
| **`cluster_train`** | boolean | **Nearby / cluster** inventory: stations on the tuple are **near** the user search, not exact search src/dest match. With **`is_alternate = TRUE`**, tuple is **`re_cluster`**, not cluster-only. |
| **`is_alternate`** | boolean | **RE** (route extension): longer journey; user boards at **searched** station only. With **`cluster_train = TRUE`**, tuple is **`re_cluster`**, not RE-only. |
| **`is_alt_doj_train`** | boolean | **`alt_doj`** inventory: train shown for a **different DOJ** than searched. |

### Stations & segment (train-specific)

| Column | Type (inferred) | Definition |
|--------|-----------------|------------|
| **`from_station_code`** | string | **Boarding** station code for this train option (glossary: *rail boarding Station*). |
| **`to_station_code`** | string | **Dropping** station code for this train option (glossary: *rail dropping Station*). |
| **`src_station_code`** | string | Train **origin** station code on the network segment (may differ from searched `src_code`). |
| **`dest_station_code`** | string | Train **destination** station code on the network segment (may differ from searched `dest_code`). |

### Schedule & duration

| Column | Type (inferred) | Definition |
|--------|-----------------|------------|
| **`departure_time`** | string | Departure clock time as shown (sample: `04:20` — wall time string, not UTC instant). |
| **`departure_date`** | string | Departure calendar date as shown (sample: `12-07-2026` — display format). |
| **`departure_time_epoch_in_sec`** | bigint | Departure instant as **epoch seconds**. |
| **`arrival_time`** | string | Arrival clock time as shown (sample: `22:49`). |
| **`arrival_date`** | string | Arrival calendar date as shown. |
| **`arrival_time_epoch_in_sec`** | bigint | Arrival instant as **epoch seconds**. |
| **`duration_in_minutes`** | int | Journey duration in minutes for this train option (sample: `1109`). |

### Merchandising / UX flags

| Column | Type (inferred) | Definition |
|--------|-----------------|------------|
| **`is_fastest`** | boolean | Flag: surfaced as **fastest** option in the list. |
| **`is_popular`** | boolean | Flag: surfaced as **popular** option. |
| **`is_recommended`** | boolean | See **SRP tuple position** — defines recommended vs normal block (not just a merchandising badge). |
| **`is_previously_booked`** | boolean | User has **previously booked** this train (personalization signal). |
| **`is_fc`** | boolean | **Free cancellation (FC) eligible** on this **tuple** (train card) — **not** on `coach_details`. To count **coaches** shown under FC eligibility, join **`coach_details`** on **`mri_uuid`** + tuple key and count coach rows where **`train_details.is_fc = true`**. See **`coach_details.md`** (Free cancellation — coaches eligible). |

## Measures vs dimensions

- **Tuples per SRP (search):** `COUNT(DISTINCT srp_tuple_key)` per **`mri_uuid`** — canonical **inventory slots shown** count. Never `COUNT(DISTINCT train_position)` alone.
- **Recommended block presence:** `MAX(CASE WHEN is_recommended THEN 1 ELSE 0 END)` or count recommended tuples (expect **0–2** when block is shown).
- **Inventory mix per search:** use **mutually exclusive** buckets (`inventory_type` or explicit flag predicates) — **`re_cluster`** is separate; do not count it in **RE** or **nearby** — see **Inventory type**.
- **Position analysis:** group or filter by **`(is_recommended, train_position)`** or **`srp_tuple_key`**; use **sort order** in **SRP tuple position** for rank reporting.
- **Distinct trains vs tuples:** `COUNT(DISTINCT train_number)` per search can be **lower than** tuple count — the same train may appear as **direct**, **nearby**, **RE**, etc. on separate tuples.
- **Time trends:** bucket from **`__time`** → IST; do not use **`departure_date`** strings as the primary reporting clock without explicit user confirmation.
- **Durations:** **`duration_in_minutes`** is only meaningful at **tuple** grain; avoid careless aggregation after joins that fan out searches.

## Joins

| Direction | Other table | On | Notes |
|-----------|-------------|-----|-------|
| To search | `mum_datalake.rails_user_interaction.search_details` | **`train_details.mri_uuid` = `search_details.mri_uuid`** | **Owner-confirmed.** One search → **many** train rows; **do not** fan out search metrics unless intentional. Apply **`search_details`** **M2** (`event_type = 'BOOKING_GET_ROUTES'`) when counting searches. Bounded **`__time` (UTC)** on **both** sides. |
| To booking | `mum_datalake.rails_user_interaction.rail_booking_meta` | **`rail_channel`** `CASE` = `rail_booking_meta.channel` | Add session / user / time predicates per question; not a direct train-number join to bookings unless the use case defines it. |
| To coaches | `mum_datalake.rails_user_interaction.coach_details` | **`mri_uuid`** AND **`is_recommended`** AND **`train_position`** (or **`srp_tuple_key`**) | **1 tuple : N coaches** (`coach_position` within tuple). See `coach_details.md` for availability / bookability metrics. |
| Combined | `mum_datalake.rails_user_interaction.search_train_coach` | Pre-joined **search + train + coach** | **Prefer** when coach-slot / availability metrics are needed — see **`search_train_coach.md`**. |

**Join pattern (search + trains):**

```sql
WITH trains AS (
  SELECT
    t.*,
    CONCAT(
      CASE WHEN t.is_recommended THEN 'rec' ELSE 'norm' END,
      '_',
      CAST(t.train_position AS VARCHAR)
    ) AS srp_tuple_key,
    CASE
      WHEN t.is_alt_doj_train = TRUE THEN 'alt_doj'
      WHEN t.is_alternate = TRUE AND t.cluster_train = TRUE THEN 're_cluster'
      WHEN t.is_alternate = TRUE AND t.cluster_train = FALSE THEN 'RE'
      WHEN t.cluster_train = TRUE AND t.is_alternate = FALSE THEN 'nearby'
      ELSE 'direct'
    END AS inventory_type
  FROM rails_user_interaction.train_details t
  WHERE t.__time >= TIMESTAMP '2026-05-01 00:00:00'
    AND t.__time <  TIMESTAMP '2026-05-02 00:00:00'
)
SELECT
  s.mri_uuid,
  s.src_code,
  s.dest_code,
  tr.srp_tuple_key,
  tr.inventory_type,
  tr.is_recommended,
  tr.train_position,
  tr.train_number,
  tr.duration_in_minutes
FROM rails_user_interaction.search_details s
INNER JOIN trains tr
  ON tr.mri_uuid = s.mri_uuid
WHERE s.__time >= TIMESTAMP '2026-05-01 00:00:00'
  AND s.__time <  TIMESTAMP '2026-05-02 00:00:00'
  AND s.event_type = 'BOOKING_GET_ROUTES'
ORDER BY
  CASE WHEN tr.is_recommended THEN 0 ELSE 1 END,
  tr.train_position
```

Optional correlators (**not required** if joining on **`mri_uuid`**): `mri_session_id`, `mri_client_id` — owner notes they match for the same search.

## Pitfalls

- **`train_position` without `is_recommended`:** two different tuples can both have `train_position = 0` (recommended slot 0 vs normal slot 0). Always use **`srp_tuple_key`** or both columns.
- **Tuple count vs train count:** `COUNT(DISTINCT train_number)` ≠ tuples shown; the **same train** may occupy **multiple tuples** with different **`inventory_type`** — use **`COUNT(DISTINCT srp_tuple_key)`** per **`mri_uuid`** for SRP inventory volume.
- **Recommended block optional:** absence of `is_recommended = true` rows does not imply zero inventory — only that recommendations did not apply for that SRP load.
- **Fan-out:** joining `search_details` → `train_details` multiplies search-level metrics by tuple count; pre-aggregate at **`mri_uuid`** (+ desired dimensions) if output grain is search-level.
- **Do not filter only on IST-derived date** without a **UTC `__time` range** on both tables — you lose partition pruning.
- **`mri_uuid` here is the search correlation id** for the search ↔ train link (contrast **`traveller_page_details`**, where **`mri_uuid` is not portable** across other interaction tables).
- **`src_code` / `dest_code`** are the **user search route**; station columns on the tuple describe the **train segment** — required for **`nearby`** (`cluster_train`) logic vs search route.
- **Same train, multiple tuples:** deduping or grouping only by **`train_number`** hides **direct vs nearby vs RE** presentations — keep **`srp_tuple_key`** or **`inventory_type`** in the grain.
- **RE + cluster on one tuple:** **`is_alternate = TRUE`** and **`cluster_train = TRUE`** → **`inventory_type = 're_cluster'`** — count only in **`re_cluster`**, not in **RE-only** or **cluster-only** metrics.
- **Catalog gap:** MCP column search is empty for this table; run **`DESCRIBE`** and extend this file when new columns appear.

## Column inventory caveat

Column list verified via **`SELECT * … LIMIT 1`** (2026-05-19 UTC window). Semantic catalog definitions were **not** returned by **`dataplatformCatalogColumns`**; refine definitions with owners or Glue **`DESCRIBE`** as needed.
    
# Table: `mum_datalake.rails_user_interaction.search_train_coach`

> **Owner-confirmed** context (RedRail SRP denormalized inventory).  
> **Purpose:** Pre-joined **`search_details` + `train_details` + `coach_details`** so analysts avoid repeating the three-way join. Join logic matches **`context/JOIN_REGISTRY.md`**.  
> **Column list:** Consolidated from **DataPlatform MCP** `dataplatformCatalogTables` + multiple **`dataplatformCatalogColumns`** semantic searches (`table_names: ["search_train_coach"]`, 2026-06-04). The catalog tool returns **top matches per query** — reconcile with Athena **`DESCRIBE rails_user_interaction.search_train_coach`** if a column is missing. Full semantics: three source table docs below.

## Summary

| Field | Value |
|-------|--------|
| **Catalog table** | `mum_datalake.rails_user_interaction.search_train_coach` |
| **SQL in this repo / MCP execution** | **`rails_user_interaction.search_train_coach`** only — **do not** prefix with **`mum_datalake.`** (execution error). See **`context/GLOBAL_FILTERS.md`** G3. |
| **Catalog kind** | **Iceberg** (`table_type`: Iceberg, `storage_type`: Glue). MCP resolves physical object **`sqlmesh__datamart.rails_user_interaction__search_train_coach__*`** — analysts query the **`rails_user_interaction.search_train_coach`** alias in executable SQL. |
| **Purpose** | **Denormalized SRP inventory:** search context + train tuple + coach slot in **one row**, equivalent to the canonical **`search_details` → `train_details` → `coach_details`** join path documented in **`JOIN_REGISTRY.md`**. |
| **Grain** | **One row per coach slot** on the SRP — same as **`coach_details`** at tuple grain: **`mri_uuid`** + **`(is_recommended, train_position)`** + **`coach_position`**. |
| **Primary / natural keys** | **`mri_uuid`** + **`is_recommended`** + **`train_position`** + **`coach_position`** (equivalently **`mri_uuid`** + **`srp_tuple_key`** + **`coach_position`**). |
| **Mandatory time column** | **`__time`** — **UTC** (inherited from interaction facts). **Every query must apply a bounded filter on `__time`**. Pre-materialized **`__time_ist`** / **`ist_date`** exist for IST reporting — still **prune on `__time` UTC** in `WHERE`. |
| **When to use** | **Inventory / availability / coach-level SRP metrics** (L0/L1/L2 availability, class mix, SG flags, tuple position, inventory type) where you need search + train + coach fields together. |
| **When not to use** | **Search-volume-only** metrics (`COUNT(DISTINCT mri_uuid)` at search grain) — use **`search_details`** alone (cheaper, no fan-out). **Funnel attribution** to traveller/payment/txn — use source tables + **`RAIL_FUNNEL_TIMESTAMP_ATTRIBUTION.md`**. |

## Underlying join (canonical — already applied in this table)

This table materializes the join registry path:

```text
search_details  --(mri_uuid)-->  train_details  --(mri_uuid + tuple)-->  coach_details
```

| Hop | Join condition | Cardinality | Registry row |
|-----|----------------|-------------|--------------|
| **`search_details` → `train_details`** | **`search_details.mri_uuid` = `train_details.mri_uuid`** (+ aligned bounded **`__time` UTC** on both in manual joins) | **1 : N** trains per search | `JOIN_REGISTRY.md` |
| **`train_details` → `coach_details`** | **`coach_details.mri_uuid` = `train_details.mri_uuid`** AND **`coach_details.is_recommended` = `train_details.is_recommended`** AND **`coach_details.train_position` = `train_details.train_position`** | **1 : N** coaches per tuple | `JOIN_REGISTRY.md` |

**Equivalent manual SQL** (do **not** repeat when this table suffices):

```sql
FROM rails_user_interaction.search_details s
INNER JOIN rails_user_interaction.train_details t
  ON t.mri_uuid = s.mri_uuid
INNER JOIN rails_user_interaction.coach_details c
  ON  c.mri_uuid = t.mri_uuid
  AND c.is_recommended = t.is_recommended
  AND c.train_position = t.train_position
WHERE s.__time >= ...
  AND s.__time < ...
  AND t.__time >= ...
  AND t.__time < ...
  AND c.__time >= ...
  AND c.__time < ...
```

The pre-joined table applies the same keys; you still **bound `__time`** for partition pruning.

### SRP tuple vertical position (`reco_pos`, `is_recommended`, `train_position`) — owner-confirmed

**`reco_pos`** encodes the **vertical slot** of the **train tuple** on the SRP as a string combining **block** (recommended vs non-recommended) and **0-based index within that block**:

| `reco_pos` (example) | Meaning |
|----------------------|---------|
| **`true-0`** | **Recommended** tuple at position **0** (first recommended slot). |
| **`true-1`** | **Recommended** tuple at position **1** (second recommended slot; block has at most 2 when shown). |
| **`false-0`** | **Non-recommended** tuple at position **0** — index **restarts at 0** after the recommended block. |
| **`false-1`**, **`false-2`**, … | Further **non-recommended** tuples in visual order. |

Same semantics as **`is_recommended`** + **`train_position`** on **`train_details`**:

- **`is_recommended = true`** + **`train_position = 0`** ↔ **`reco_pos = 'true-0'`**
- **`is_recommended = false`** + **`train_position = 0`** ↔ **`reco_pos = 'false-0'`** (different slot from recommended `0`)

**Do not** treat **`train_position`** alone as global page rank — non-recommended positions reset after the recommended block.

### Tuple key (for joins & distinct counts)

Prefer **`reco_pos`** when the ETL column is present; otherwise derive:

```sql
CONCAT(
  CASE WHEN is_recommended THEN 'rec' ELSE 'norm' END,
  '_',
  CAST(train_position AS VARCHAR)
) AS srp_tuple_key
```

See **`train_details.md`** (SRP tuple position) and **`coach_details.md`** (tuple join).

## Mandatory filters

Inherited from **`search_details`** / interaction tables unless the user explicitly opts out:

| ID | Predicate | Reason |
|----|-----------|--------|
| **STC-M1** | **Bounded `__time` (UTC)** with **G4 ±1 day buffer** on raw scan; exact IST window in downstream CTEs if needed | Partition pruning (`GLOBAL_FILTERS.md`) |
| **STC-M2** | **`event_type = 'BOOKING_GET_ROUTES'`** when the question is **search-volume or default SRP inventory** | Avoids double-counting with **`BOOKING_CONNECTING_TRAINS`** (separate **`mri_uuid`** per underlying search) — see **`search_details.md` M2** |

Add channel / country / product filters per question (e.g. RB Android: **`channel = 'MOBILE_APP'`**, **`os = 'Android'`**, **`business_unit = 'RAILS'`**).

## Column definitions (MCP catalog)

Merged from **multiple** MCP semantic searches (2026-06-04, incl. **`reco_pos`**, **`sort_type`**, **`sort_order`**, **`filter_type`**, **`filter_value`**). Semantic search is **capped per query** — **`os`**, **`business_unit`**, **`country`**, and schedule display strings may still be absent — see source table docs or **`DESCRIBE`**.

### Time & reporting

| Column | Type (catalog) | Definition |
|--------|----------------|------------|
| **`__time`** | timestamp | Event time **UTC** — **mandatory bounded filter** for pruning. |
| **`__time_ist`** | timestamp | Pre-materialized IST wall time (ETL). Prefer deriving from **`__time`** per **`GLOBAL_FILTERS.md`** if you need consistency with other tables. |
| **`ist_date`** | date | Pre-materialized IST calendar date of the event. |

### Identity & session (`search_details`)

| Column | Type (catalog) | Definition |
|--------|----------------|------------|
| **`mri_uuid`** | string | Search row id — primary join key. |
| **`mri_session_id`** | string | redBus session id. |
| **`mri_client_id`** | string | redBus device id. |
| **`rb_user_id`** | bigint | redBus account id when present. |
| **`event_type`** | string | Search API row type — apply **`BOOKING_GET_ROUTES`** for default metrics (**STC-M2**). |
| **`status`** | boolean | Search API response success (**`true`** = successful). |
| **`is_new_user_rail`** | boolean | New-to-rail user at search time. |
| **`is_unified_srp_call`** | boolean | Unified (bus-toggle) SRP load vs explicit rail — see **`search_details.md`**. |

### Search route & channel (`search_details`)

| Column | Type (catalog) | Definition |
|--------|----------------|------------|
| **`src_code`** | string | Searched source station code. |
| **`dest_code`** | string | Searched destination station code. |
| **`doj`** | date | **Searched** date of journey (IST calendar date in storage). |
| **`channel`** | string | Raw channel — use **`rail_channel`** `CASE` with **`business_unit`** + **`os`** for reporting (see **`search_details.md`**). |

### Sort & filter (`search_details`)

Search-level sort/filter fields are **replicated on every coach row** for the same **`mri_uuid`**. Use **`NULL`** / empty array as **not applied** — see **`search_details.md`** (Sort & filter).

| Column | Type (catalog) | Definition |
|--------|----------------|------------|
| **`sort_type`** | int | **Sort type** applied on the search; numeric codebook. **`NULL`** = no sort. |
| **`sort_order`** | int | **Ascending vs descending** sort; numeric codebook. **`NULL`** = no sort. |
| **`filter_type`** | array&lt;int&gt; | **Filter type(s)** applied; number-coded. **`NULL`** or empty = no filter. |
| **`filter_value`** | array&lt;array&lt;string&gt;&gt; | **Filter values** aligned to **`filter_type`**. **`NULL`** or empty = no filter. |

**Boolean indicators** (derive in SQL when needed):

```sql
-- Sort applied on this search
sort_type IS NOT NULL AS is_sort_applied

-- Filter applied on this search
filter_type IS NOT NULL
  AND cardinality(filter_type) > 0 AS is_filter_applied
```

**Clean-search slice** (no sort, no filter) — only when the question requires default SRP behaviour:

```sql
sort_type IS NULL
AND (filter_type IS NULL OR cardinality(filter_type) = 0)
```

### SRP tuple & train (`train_details`)

| Column | Type (catalog) | Definition |
|--------|----------------|------------|
| **`train_number`** | int | Train number on this tuple. |
| **`is_recommended`** | boolean | **`true`** = recommended block; **`false`** = non-recommended block. **Tuple key** component — never use without **`train_position`**. |
| **`train_position`** | int | 0-based index **within** recommended or non-recommended block (non-recommended **restarts at 0**). |
| **`reco_pos`** | string | **Vertical tuple position** on the SRP: **`{is_recommended}-{train_position}`** (e.g. **`true-0`**, **`false-0`**). Owner-confirmed encoding — see **SRP tuple vertical position** above. |
| **`train_leg_no`** | int | Multi-leg index when applicable; **`NULL`** otherwise. |
| **`cluster_train`** | boolean | Nearby / cluster inventory. |
| **`is_alternate`** | boolean | RE (route extension) inventory. |
| **`is_alt_doj_train`** | boolean | Alt-DOJ train presentation. |
| **`train_doj`** | date | **Train** DOJ (may differ from searched **`doj`** for alt-DOJ tuples). |
| **`from_station_code`** | string | Boarding station for this train option. |
| **`to_station_code`** | string | Dropping station for this train option. |
| **`duration_in_minutes`** | string | Journey duration (catalog type string). |
| **`is_fc`** | boolean | Free-cancellation eligible on **tuple** (not coach). |
| **`is_fastest`** | boolean | Surfaced as fastest option. |
| **`is_previously_booked`** | boolean | User previously booked this train. |

**Inventory type** (derive in SQL): `alt_doj` → `re_cluster` → `RE` → `nearby` → `direct` — see **`train_details.md`**.

### Coach slot & availability (`coach_details`)

| Column | Type (catalog) | Definition |
|--------|----------------|------------|
| **`coach_position`** | int | Horizontal coach/class slot within tuple. |
| **`class_name`** | string | Coach / class code (e.g. `3A`, `SL`). |
| **`availability_status`** | string | Raw availability string. |
| **`availability_number`** | string | Availability count / code. |
| **`last_updated_on_raw_epoch`** | bigint | Epoch for availability freshness; use with **`availability_status`** for TTU detection. |
| **`last_updated_on_hr`** | string | Human-readable last-updated label. |
| **`is_seat_guarantee`** | boolean | Seat Guarantee on **coach**. |
| **`is_tatkal`** | boolean | Tatkal coach flag. |
| **`quota`** | string | Quota type. |
| **`total_fare`** | int | Fare amount on coach row. |
| **`l0_mapping`** | string | **Pre-materialized** L0 availability bucket (`Bookable` / `Not Bookable` / `TTU` / `Others`) — ETL applies **`coach_details.md`** mapping. Prefer this column over re-deriving L0 in ad hoc SQL unless validating ETL. |

## Column provenance (full semantics)

Columns are the **union** of the three source tables at coach-slot grain. For semantics, types, and enums beyond the MCP partial list, use:

| Source | Context file | Typical fields on this row |
|--------|--------------|----------------------------|
| **`search_details`** | `mum_datalake.rails_user_interaction.search_details.md` | **`mri_uuid`**, **`mri_session_id`**, **`mri_client_id`**, **`src_code`**, **`dest_code`**, **`doj`**, **`event_type`**, **`sort_type`**, **`sort_order`**, **`filter_type`**, **`filter_value`**, **`is_new_user_rail`**, **`is_unified_srp_call`**, **`channel`**, **`os`**, **`business_unit`**, search **`__time`** |
| **`train_details`** | `mum_datalake.rails_user_interaction.train_details.md` | **`train_number`**, **`is_recommended`**, **`train_position`**, **`reco_pos`**, **`inventory_type`** flags (`is_alternate`, `cluster_train`, `is_alt_doj_train`), **`from_station_code`**, **`to_station_code`**, **`is_fc`**, schedule fields |
| **`coach_details`** | `mum_datalake.rails_user_interaction.coach_details.md` | **`coach_position`**, **`class_name`**, **`availability_status`**, **`last_updated_on_raw_epoch`**, **`is_seat_guarantee`**, fare / quota fields |

**Shared dimensions** (`__time`, `mri_session_id`, `src_code`, `dest_code`, `doj`, `channel`, `os`, …) appear once per row at the finest (coach) grain — treat as **search-context** fields for filtering and IST reporting.

**Derived `rail_channel`:** same **`CASE` on `channel`, `business_unit`, `os`** as **`search_details`** — see that table doc.

## Measures vs dimensions

| Grain | Safe metrics | Notes |
|-------|--------------|-------|
| **Coach slot** (table grain) | `COUNT(*)`, availability L0/L1/L2 %, SG coach counts | Default for inventory mix |
| **SRP tuple** | `COUNT(DISTINCT srp_tuple_key)` per **`mri_uuid`** | Aggregate coaches first or use distinct tuple key |
| **Search** | `COUNT(DISTINCT mri_uuid)` | **Do not** `COUNT(*)` on this table for search volume — use **`search_details`** or dedupe to **`mri_uuid`** |

**Inventory type** (tuple level): derive from **`train_details`** flags — see **`train_details.md`** (`alt_doj` → `re_cluster` → `RE` → `nearby` → `direct`).

**Availability mapping:** use pre-materialized **`l0_mapping`** when L0 suffices; for L1/L2 or validation, apply **`coach_details.md`** `CASE` on **`availability_status`** (+ **`last_updated_on_raw_epoch`** for TTU).

## Joins from this table

| Direction | Other table | Keys | Notes |
|-----------|-------------|------|-------|
| To route distance | `distance_mapping` | **`src_code` = `src_station_code`**, **`dest_code` = `dest_station_code`** | **N:1** left join; **`distance_km`**. See **`distance_mapping.md`**. |
| To booking | `rail_booking_meta` | **`rail_channel`** `CASE` = **`channel`**; add session/time per question | Search fields already on row. |
| To traveller / funnel | `traveller_page_details`, etc. | **Optional** session + timestamp windows | Prefer source **`search_details`** as funnel anchor — see **`RAIL_FUNNEL_TIMESTAMP_ATTRIBUTION.md`**. |
| **Avoid** | Manual **`search_details` + `train_details` + `coach_details`** | — | Redundant when this table already has the join. |

## Pitfalls

- **Search double-count:** omitting **`event_type = 'BOOKING_GET_ROUTES'`** inflates search-linked inventory rows when **`BOOKING_CONNECTING_TRAINS`** exists for the same user search.
- **Wrong search metric:** `COUNT(*)` on this table = **coach slots shown**, not searches. For searches: **`COUNT(DISTINCT mri_uuid)`** after **STC-M2**, or query **`search_details`**.
- **Tuple vs position:** never bucket or rank using **`train_position`** alone — always pair with **`is_recommended`** (or **`srp_tuple_key`**).
- **FC vs SG:** **`is_fc`** is **tuple-level** (`train_details`); **`is_seat_guarantee`** is **coach-level** (`coach_details`) — see source docs.
- **Fan-out to search grain:** one search → many tuples → many coaches; pre-aggregate before joining to session/user/day metrics.
- **`doj` vs `train_doj`:** searched journey date vs train-offer DOJ — required for alt-DOJ inventory analysis.
- **Pre-computed IST / L0:** **`__time_ist`**, **`ist_date`**, **`l0_mapping`** are ETL materialized — confirm ETL version if results disagree with hand-rolled `CASE` from source tables.
- **Incomplete catalog slice:** MCP may not surface every column (e.g. **`os`**, **`business_unit`**) — run **`DESCRIBE`** before production SQL.

## Example — coach-slot inventory (replaces 3-way join)

```sql
WITH params AS (
  SELECT
    TIMESTAMP '2026-05-01 00:00:00' AS utc_start,
    TIMESTAMP '2026-05-08 00:00:00' AS utc_end
)
SELECT
  stc.mri_uuid,
  CONCAT(
    CASE WHEN stc.is_recommended THEN 'rec' ELSE 'norm' END,
    '_',
    CAST(stc.train_position AS VARCHAR)
  ) AS srp_tuple_key,
  stc.coach_position,
  stc.class_name,
  stc.l0_mapping,
  stc.train_number
FROM rails_user_interaction.search_train_coach stc
CROSS JOIN params p
WHERE stc.__time >= p.utc_start
  AND stc.__time < p.utc_end
  AND stc.event_type = 'BOOKING_GET_ROUTES'
```

## Maintenance

- When **`search_details`**, **`train_details`**, or **`coach_details`** schema or join rules change, update this file and confirm the ETL view still matches **`JOIN_REGISTRY.md`**.
- Re-run **`dataplatformCatalogColumns`** with `table_names: ["search_train_coach"]` after pipeline changes.

## Related context

- `context/JOIN_REGISTRY.md` — canonical join keys this table replaces
- `context/tables/mum_datalake.rails_user_interaction.search_details.md`
- `context/tables/mum_datalake.rails_user_interaction.train_details.md`
- `context/tables/mum_datalake.rails_user_interaction.coach_details.md`
- `context/GLOBAL_FILTERS.md` — UTC / IST, G3, G4

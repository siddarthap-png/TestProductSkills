# Table: `mum_datalake.rails_user_interaction.distance_mapping`

> **Owner-confirmed** context (RedRail route distance reference).  
> **Column list:** From **DataPlatform MCP** `dataplatformCatalogTables` + `dataplatformCatalogColumns` (`table_names: ["distance_mapping"]`, 2026-06-04). Catalog returned **three columns** only (no refresh-date or partition columns in semantic search).

## Summary

| Field | Value |
|-------|--------|
| **Catalog table** | `mum_datalake.rails_user_interaction.distance_mapping` |
| **SQL in this repo / MCP execution** | **`rails_user_interaction.distance_mapping`** only — **do not** prefix with **`mum_datalake.`** (execution error). See **`context/GLOBAL_FILTERS.md`** G3 and **`context/README.md`**. |
| **Catalog kind** | **View** (`table_type`: View, `storage_type`: Glue). MCP `dataplatformCreateQuery` resolves the physical Iceberg object under **`sqlmesh__datamart.rails_user_interaction__distance_mapping__*`** — analysts should still query the **`rails_user_interaction.distance_mapping`** view alias in executable SQL. |
| **Purpose** | **Reference dimension** for **route distance (km)** between a **source station** and **destination station** pair. Distances are **derived from rail transaction data** (not a full IRCTC station-pair master). |
| **Coverage rule** | **Only station pairs that have appeared in transaction data** are present. Pairs with **no recorded transaction** have **no row** — do not expect complete OD coverage for hypothetical or search-only routes. |
| **Refresh** | **Once per day** (daily batch refresh of the mapping snapshot; owner-confirmed). |
| **Grain** | **One row per distinct `src_station_code` × `dest_station_code` pair**. |
| **Primary / natural keys** | **`src_station_code`** + **`dest_station_code`** |
| **Default time column** | **None** — reference snapshot, not an event fact. Do **not** apply **`__time` / `time_of_event`** mandatory filters from interaction/txn tables. |
| **Partition columns** | **None documented** in catalog column search (3 columns total). |

## Relationship to `rail_booking_meta`

| Concept | `distance_mapping` | `rail_booking_meta` |
|---------|-------------------|---------------------|
| **Source station** | **`src_station_code`** | **`boarding_station_code`** |
| **Destination station** | **`dest_station_code`** | **`dropping_station_code`** |
| **Distance** | **`distance_km`** | **`distance`** (double, km) |
| **Grain** | One row per **pair** | One row per **`order_uuid`** |

Same business semantics; **different column names** on the mapping view vs booking fact.

## Mandatory filters

| ID | Predicate | Reason |
|----|-----------|--------|
| — | **No time partition filter** on this table. | Reference view; pair-key lookup or full scan. Use **`src_station_code IS NOT NULL AND dest_station_code IS NOT NULL`** on joins. |

## Column definitions (MCP catalog)

| Column | Type (catalog) | Definition |
|--------|----------------|------------|
| **`src_station_code`** | string | **Source / boarding** station code for the pair (glossary: *rail boarding Station*). Aligns to **`search_details.src_code`** and **`rail_booking_meta.boarding_station_code`**. |
| **`dest_station_code`** | string | **Destination / dropping** station code (glossary: *rail dropping Station*). Aligns to **`search_details.dest_code`** and **`rail_booking_meta.dropping_station_code`**. |
| **`distance_km`** | double | **Route distance in kilometres** for the pair. Use for haul-length segmentation (e.g. &lt;300 km, 300–600 km, &gt;600 km). |

**Route key (analysis):**

```sql
concat(src_station_code, '|', dest_station_code) AS route_key
```

**Sample row (schema discovery; execute only with user approval):**

```sql
SELECT
  src_station_code,
  dest_station_code,
  distance_km
FROM rails_user_interaction.distance_mapping
LIMIT 1
```

## Join patterns

### From `search_details` (search grain)

```sql
LEFT JOIN rails_user_interaction.distance_mapping dm
  ON dm.src_station_code = s.src_code
 AND dm.dest_station_code = s.dest_code
```

Use **`dm.distance_km`** for distance buckets; missing join → pair not in txn-backed mapping (**`z.unknown`** or similar).

### From `rail_booking_meta` (usually redundant)

```sql
LEFT JOIN rails_user_interaction.distance_mapping dm
  ON dm.src_station_code = b.boarding_station_code
 AND dm.dest_station_code = b.dropping_station_code
```

Prefer **`b.distance`** on the booking row unless you need the **canonical pair** snapshot without re-aggregating txns.

## Measures vs dimensions

- **Dimensions:** `src_station_code`, `dest_station_code`
- **Measure:** **`distance_km`** at pair grain only
- **Join cardinality:** **N:1** from search/booking row to pair

## Joins from this table

| Direction | Other table | Keys | Notes |
|-----------|-------------|------|-------|
| Inbound | `search_details` | **`src_station_code` = `src_code`**, **`dest_station_code` = `dest_code`** | **Left join**; no **`__time`** on mapping. |
| Inbound | `rail_booking_meta` | **`src_station_code` = `boarding_station_code`**, **`dest_station_code` = `dropping_station_code`** | Often redundant with booking **`distance`**. |
| Inbound | `train_details` / others | Prefer via **`search_details`** OD | See per-table docs for station-code columns. |

See **`context/JOIN_REGISTRY.md`**.

## Pitfalls

- **Incomplete OD universe:** Search-only pairs with no txn history **do not appear** in this view.
- **Column names ≠ `rail_booking_meta`:** Use **`distance_km`**, not **`distance`**; use **`src_station_code` / `dest_station_code`**, not boarding/dropping names on the mapping side.
- **Do not query `sqlmesh__datamart.*` in ad hoc MCP SQL** unless explicitly required — use **`rails_user_interaction.distance_mapping`** per G3.
- **Replacing `route_distance_dim` CTEs:** V2 search SQL that builds `min(distance)` from **`rail_booking_meta`** over a rolling window can switch to this view for stable pair km (fewer scans) once validated on row counts.

## Maintenance

- **Daily refresh** (owner): spot-check row count and NULL **`distance_km`** after pipeline changes.
- Re-run **`dataplatformCatalogColumns`** with `table_names: ["distance_mapping"]` if new columns are added to the view.

# redRail Tequila analysis — reference

## Core tables

| Table | Purpose |
|-------|---------|
| `lis.config_station_locations` | **Station code → city code** mapping (required for city-level geography) |
| `rails_user_interaction.rail_booking_meta` | **City, state, destination, distance** per station code |
| `transaction.rail_*` | Booking / ticket **transaction volume** (confirm exact table via catalog) |

Always confirm column names with `dataplatformCatalogColumns` before shipping SQL.

## Geography grain

### Correct: city level

```
station_code  →  lis.config_station_locations  →  city_code / city_name
                                                      ↓
                                              GROUP BY city_code
```

### Wrong: station code level for "top cities"

Grouping by `source_station_code` or `destination_station_code` when the user asked for **cities** will:

- Split one city across multiple stations (e.g. multiple terminals in metro areas)
- Inflate route cardinality
- Produce misleading "top city" rankings

**Exception:** User explicitly asks for station-level or terminal-level analysis — then state grain clearly in the output.

## Transaction volume for rankings

### Correct prompts / SQL intent

- "Top routes by **number of rail ticket transactions**"
- `ORDER BY COUNT(DISTINCT transaction_id) DESC` (or catalog-confirmed booking key)
- Filter to **confirmed / successful** bookings unless user asks for attempts or funnel

### Wrong metrics for top routes / top cities

| Avoid | Why |
|-------|-----|
| Search count | High search ≠ high booking |
| Page views / impressions | Upper-funnel, not transactions |
| Unique users without transaction filter | Conflates intent with conversion |
| RIS API events | Informational, not booking volume |

## rail_booking_meta usage

Use when the analysis needs any of:

- City name / city code (booking context)
- State
- Destination (station or city attributes as stored in meta)
- Distance (route or segment distance fields)

Typical pattern: join booking or transaction facts to `rail_booking_meta` on **station code** (confirm join key in catalog), then roll up to city via `config_station_locations` if the meta grain is still station-level.

## SQL sketch — top city pairs by transaction volume

Adapt table and column names after catalog validation:

```sql
-- Illustrative only — confirm names via catalog
WITH bookings AS (
  SELECT
    b.source_station_code,
    b.destination_station_code,
    b.transaction_id
  FROM transaction.rail_ticket_events b   -- example; confirm actual table
  WHERE b.event_date BETWEEN DATE '2026-03-01' AND DATE '2026-03-31'
    AND b.booking_status = 'CONFIRMED'    -- confirm status values
),
source_city AS (
  SELECT station_code, city_code AS source_city_code
  FROM lis.config_station_locations
),
dest_city AS (
  SELECT station_code, city_code AS dest_city_code
  FROM lis.config_station_locations
)
SELECT
  sc.source_city_code,
  dc.dest_city_code,
  COUNT(DISTINCT bk.transaction_id) AS transaction_volume
FROM bookings bk
JOIN source_city sc ON bk.source_station_code = sc.station_code
JOIN dest_city dc ON bk.destination_station_code = dc.station_code
GROUP BY 1, 2
ORDER BY transaction_volume DESC
LIMIT 20;
```

## SQL sketch — city attributes from rail_booking_meta

```sql
-- Illustrative — confirm column names via catalog
SELECT
  m.station_code,
  m.city,
  m.state,
  m.destination,   -- confirm exact column names
  m.distance
FROM rails_user_interaction.rail_booking_meta m
WHERE m.station_code = 'NDLS';   -- example filter
```

## Anti-patterns

| Anti-pattern | Fix |
|--------------|-----|
| `GROUP BY source_station_code` for "top cities" | Join `config_station_locations`, group by `city_code` |
| `ORDER BY search_count DESC` for top routes | Use transaction volume |
| Hardcoded station → city map | Use `lis.config_station_locations` |
| Guessing city/state from station code string | Use `rail_booking_meta` |
| Full-table scan without date filter | Add partition / date window |
| Execute SQL without user confirmation | Present SQL first (Tequila MCP policy) |

## Catalog search seeds

Use with `dataplatformCatalogTables`:

```
redRail transaction booking ticket
lis config_station_locations
rail_booking_meta city state distance
rail_ticket_events confirmed
```

## Related skills

- RIS / informational features (PNR, schedule, live status): `redrail-ris-feature-mapping` — not for booking volume rankings

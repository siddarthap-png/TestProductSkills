# Hotel LOB — search & transaction query patterns

> **Not table context.** This file documents **canonical query recipes** for Hotel line-of-business **search volume** and **confirmed booking** metrics. Use it when the question is about hotel SRP loads, hotel searches, hotel users who searched, or hotel transactions — not for full column semantics (use the catalog / table docs when those exist).

## Tables (executable SQL names)

| Role | SQL (`schema.table`) | Context / catalog filename |
|------|----------------------|----------------------------|
| **Hotel search (SRP load)** | `user_interaction.ui_ux_events` | `tables/mum_datalake.user_interaction.ui_ux_events.md` _(add when needed)_ |
| **Hotel confirmed bookings** | `transaction.hotel_booking_events` | `tables/mum_datalake.transaction.hotel_booking_events.md` _(add when needed)_ |

**Do not** prefix with **`mum_datalake.`** in executable SQL (`GLOBAL_FILTERS.md` G3).

## Time handling

Both tables store event time as a **UTC instant**:

| Table | Time column | IST reporting |
|-------|-------------|---------------|
| Search | **`__time`** | **`__time AT TIME ZONE 'Asia/Kolkata'`** |
| Transaction | **`date_of_event`** | **`date_of_event AT TIME ZONE 'Asia/Kolkata'`** |

- **Prune in UTC** with **G4 ±1 day buffer** on the raw table scan; enforce the **exact** analysis window in a downstream CTE after IST conversion (`GLOBAL_FILTERS.md`).
- **IST calendar date:** **`CAST(col AT TIME ZONE 'Asia/Kolkata' AS date)`**.
- **Do not** use **`from_unixtime(to_unixtime(...) + 330 * 60)`** — use **`AT TIME ZONE 'Asia/Kolkata'`** per org standard.

---

## Hotel search data

**Source:** `user_interaction.ui_ux_events`  
**Grain:** one row per **hotel SRP screen load** event (`event_group = 'hotel_srp_screen_load'`).

### Mandatory filters

| ID | Predicate | Purpose |
|----|-----------|---------|
| **H-S1** | **Bounded `__time` (UTC)** with **G4 ±1 day buffer** on the raw scan; exact window in downstream CTE | Partition prune + correct IST inclusion |
| **H-S2** | **`lob = 'Hotel'`** | Hotel LOB only |
| **H-S3** | **`event_group = 'hotel_srp_screen_load'`** | Hotel **search results page (SRP)** load — canonical “search” event |

### Recommended filters

| ID | Predicate | When |
|----|-----------|------|
| **H-S4** | **`mri_session_id IS NOT NULL`** | Session-level joins or funnel work; drop only if the metric explicitly includes anonymous loads |

### Common output columns

```sql
CAST(__time AT TIME ZONE 'Asia/Kolkata' AS date) AS event_date_ist,
__time,
mri_client_id,
mri_session_id,
event_src,
filter_applied,
user_type,
event_group
```

### Metrics

| Question | Aggregation | Notes |
|----------|-------------|-------|
| **Number of hotel searches** | **`COUNT(*)`** | One row = one SRP load |
| **Number of users who searched** | **`COUNT(DISTINCT mri_client_id)`** | User grain; null `mri_client_id` excluded from distinct count |

### Join keys (to other tables)

| Key | Use |
|-----|-----|
| **`mri_session_id`** | Session-scoped joins (search ↔ txn in same session) |
| **`mri_client_id`** | User-scoped joins across sessions |

### Base pattern (search events)

```sql
WITH params AS (
  SELECT
    TIMESTAMP '2026-05-16 18:30:00' AS analysis_utc_start,  -- 17 May 00:00 IST
    TIMESTAMP '2026-05-20 18:30:00' AS analysis_utc_end,    -- 21 May 00:00 IST
    date_add('day', -1, TIMESTAMP '2026-05-16 18:30:00') AS utc_prune_start,
    date_add('day', 1, TIMESTAMP '2026-05-20 18:30:00') AS utc_prune_end
),
search_raw AS (
  SELECT
    e.__time,
    e.__time AT TIME ZONE 'Asia/Kolkata' AS event_ist,
    e.mri_client_id,
    e.mri_session_id,
    e.event_src,
    e.filter_applied,
    e.user_type,
    e.event_group
  FROM user_interaction.ui_ux_events e
  CROSS JOIN params p
  WHERE e.__time >= p.utc_prune_start
    AND e.__time < p.utc_prune_end
    AND e.lob = 'Hotel'
    AND e.event_group = 'hotel_srp_screen_load'
    AND e.mri_session_id IS NOT NULL
),
searches AS (
  SELECT *
  FROM search_raw r
  CROSS JOIN params p
  WHERE r.__time >= p.analysis_utc_start
    AND r.__time < p.analysis_utc_end
)
SELECT
  CAST(event_ist AS date) AS event_date_ist,
  COUNT(*) AS search_count,
  COUNT(DISTINCT mri_client_id) AS searched_users
FROM searches
GROUP BY 1
ORDER BY 1
```

---

## Hotel transaction data

**Source:** `transaction.hotel_booking_events`  
**Grain:** event rows; **confirmed booking metric** = **`COUNT(DISTINCT order_uuid)`** after filters below.

### Mandatory filters

| ID | Predicate | Purpose |
|----|-----------|---------|
| **H-T1** | **Bounded `date_of_event` (UTC)** with **G4 ±1 day buffer** on the raw scan; exact window in downstream CTE | Partition prune + correct IST inclusion |
| **H-T2** | **`tin IS NOT NULL`** | Valid booking identifier present |
| **H-T3** | **`event_class = 2`** | Hotel booking event class |
| **H-T4** | **`event_type = 101`** | Confirmed booking event type |
| **H-T5** | **`status = 'CONFIRMED'`** | Confirmed bookings only |

### Common output columns

```sql
CAST(date_of_event AT TIME ZONE 'Asia/Kolkata' AS date) AS booking_date,
order_uuid,
tin,
mri_session_id,
mri_client_id,
rb_user_id
```

### Metrics

| Question | Aggregation | Notes |
|----------|-------------|-------|
| **Number of hotel transactions (bookings)** | **`COUNT(DISTINCT order_uuid)`** | Order grain; dedupes multiple event rows per order |

### Join keys (to other tables)

| Key | Use |
|-----|-----|
| **`mri_client_id`** | User grain |
| **`mri_session_id`** | Session grain (e.g. link to hotel SRP search in same session) |
| **`rb_user_id`** | redBus user id when present |
| **`order_uuid`** | Order grain (primary txn key) |

### Base pattern (confirmed bookings)

```sql
WITH params AS (
  SELECT
    TIMESTAMP '2026-05-16 18:30:00' AS analysis_utc_start,
    TIMESTAMP '2026-05-19 18:30:00' AS analysis_utc_end,
    date_add('day', -1, TIMESTAMP '2026-05-16 18:30:00') AS utc_prune_start,
    date_add('day', 1, TIMESTAMP '2026-05-19 18:30:00') AS utc_prune_end
),
txn_raw AS (
  SELECT
    h.date_of_event,
    h.date_of_event AT TIME ZONE 'Asia/Kolkata' AS event_ist,
    h.order_uuid,
    h.tin,
    h.mri_session_id,
    h.mri_client_id,
    h.rb_user_id
  FROM transaction.hotel_booking_events h
  CROSS JOIN params p
  WHERE h.date_of_event >= p.utc_prune_start
    AND h.date_of_event < p.utc_prune_end
    AND h.tin IS NOT NULL
    AND h.event_class = 2
    AND h.event_type = 101
    AND h.status = 'CONFIRMED'
),
bookings AS (
  SELECT *
  FROM txn_raw r
  CROSS JOIN params p
  WHERE r.date_of_event >= p.analysis_utc_start
    AND r.date_of_event < p.analysis_utc_end
)
SELECT
  CAST(event_ist AS date) AS booking_date,
  COUNT(DISTINCT order_uuid) AS transactions
FROM bookings
GROUP BY 1
ORDER BY 1
```

---

## Search ↔ transaction (same session)

For **conversion** or **search-to-book** questions, join on **`mri_session_id`** (and optionally bound both sides’ UTC time columns with G4). There is **no** documented timestamp-window funnel like RedRail — start with **session equality** unless product owners specify a window rule.

See **`JOIN_REGISTRY.md`** (Hotel rows).

---

## Agent checklist

When drafting Hotel LOB SQL:

- [ ] Load **`GLOBAL_FILTERS.md`** (G3, G4, IST rules) and this file.
- [ ] Apply **H-S1…H-S3** (search) or **H-T1…H-T5** (transaction) unless the user explicitly opts out with rationale.
- [ ] State metric grain: **`COUNT(*)`** vs **`COUNT(DISTINCT mri_client_id)`** vs **`COUNT(DISTINCT order_uuid)`**.
- [ ] List filter IDs applied in the context pack for **`dataplatformCreateQuery`** / **`dataplatformValidateSqlQuery`**.

## Related context

- `GLOBAL_FILTERS.md` — UTC / IST, G4 partition buffer, SQL table names
- `JOIN_REGISTRY.md` — Hotel search ↔ transaction join keys
- `RAIL_FUNNEL_TIMESTAMP_ATTRIBUTION.md` — **Rail only**; do not reuse for Hotel unless explicitly confirmed

# Table: `mum_datalake.rails_user_interaction.coach_details`

> **Owner-confirmed** context (RedRail SRP coach / availability). Schema **`rails_user_interaction`** (with an **s**). Column inventory from MCP table catalog + **`SELECT * … LIMIT 1`** sample (`dataplatformCatalogColumns` returned **no** semantic rows). Availability **L0 / L1 / L2** mapping, **Seat Guarantee**, and **free cancellation (FC)** counting rules are **owner-supplied**.

## Summary

| Field | Value |
|-------|--------|
| **Catalog table** | `mum_datalake.rails_user_interaction.coach_details` |
| **SQL alias (Athena)** | `rails_user_interaction.coach_details` |
| **Catalog kind** | **Iceberg** (`Glue` storage), per MCP table search. |
| **Purpose** | **Coach-level detail** for each **SRP tuple** from **`train_details`**: class/coach options shown, **availability status**, fare, quota, **Seat Guarantee** (`is_seat_guarantee` on coach), and related flags. Primary use cases: **inventory status mix** (% bookable / not bookable / **TTU**), **coaches with Seat Guarantee**, and **coaches eligible for free cancellation** (via **`train_details.is_fc`** on the parent tuple). |
| **Grain** | **One row per coach option shown** within an SRP tuple (horizontal slot). Parent tuple = **`mri_uuid`** + **`(is_recommended, train_position)`** — see **`train_details.md`**. |
| **Primary / natural keys** | **`mri_uuid`** + **`srp_tuple_key`** (`is_recommended` × `train_position`) + **`coach_position`** (0-based horizontal index within the tuple). |
| **Mandatory time column** | **`__time`** — **UTC**; bounded filter required; IST for reporting. |
| **Distribution keys (catalog)** | `__time`, `channel`, `os` |

## Time zone & reporting (`__time`)

1. **`__time`** is in **UTC** (same as **`train_details`** / **`search_details`**).
2. **Mandatory filter:** finite UTC range on **`__time`** for every query.
3. **Reporting:** convert to IST in `SELECT` / `GROUP BY`; keep **`WHERE`** on UTC **`__time`**.

```sql
CAST(__time AT TIME ZONE 'Asia/Kolkata' AS TIMESTAMP) AS __time_ist
CAST(__time AT TIME ZONE 'Asia/Kolkata' AS date) AS coach_details_date_ist
```

See **`context/GLOBAL_FILTERS.md`**.

## Derived channel (for analysis & joins)

Same **`rail_channel`** `CASE` on **`channel`**, **`os`**, **`business_unit`** as **`search_details`** / **`train_details`** — see those table docs.

## Mandatory filters

| ID | Predicate | Reason |
|----|-------------|--------|
| **M1** | **Bounded `__time`** in UTC. | Partition pruning / cost on every query. |

When tying to **search counts**, join through **`search_details`** and apply **`event_type = 'BOOKING_GET_ROUTES'`** (**M2** on search) as needed.

## Tuple key & join to `train_details` (owner-confirmed)

**Always** join **`coach_details`** to **`train_details`** on the **SRP tuple**, not on **`train_position`** alone.

### Canonical keys (both tables)

```sql
-- Build on BOTH coach_details and train_details (same expression)
CONCAT(
  CASE WHEN is_recommended THEN 'rec' ELSE 'norm' END,
  '_',
  CAST(train_position AS VARCHAR)
) AS srp_tuple_key
```

**Join condition:**

```sql
FROM rails_user_interaction.train_details t
INNER JOIN rails_user_interaction.coach_details c
  ON  c.mri_uuid = t.mri_uuid
  AND c.is_recommended = t.is_recommended
  AND c.train_position = t.train_position
-- Equivalently: c.mri_uuid = t.mri_uuid AND c.srp_tuple_key = t.srp_tuple_key
```

Also apply **bounded `__time` (UTC)** on **both** sides (same window or aligned windows per use case).

**Cardinality:** **1 tuple : N coaches** (`coach_position` = horizontal slots within the tuple). Joining search → train → coach without aggregation **fans out**; pre-aggregate to tuple or search grain when needed.

### `coach_position` (owner-confirmed)

**Horizontal position** of the coach/class option **inside** the parent tuple — independent of **`train_position`** (vertical tuple slot on the SRP). Use **`(mri_uuid, srp_tuple_key, coach_position)`** as coach-slot grain.

## Availability status mapping (owner-confirmed)

Map raw **`availability_status`** (+ **`last_updated_on_raw_epoch`**) to reporting buckets. Use **`LOWER(availability_status)`** in predicates. Alias below: **`b`** = `coach_details`.

### L0 — bookable vs not bookable vs TTU

| `l0_mapping` | Meaning (analytics) |
|--------------|---------------------|
| **`Bookable`** | User can proceed to book (includes Available, WL, RAC-style strings). |
| **`Not Bookable`** | Cannot book (departed, cancelled, regret, charting, suspended, etc.). |
| **`TTU`** | **Tap to update** — status not loaded yet. |
| **`Others`** | Unmapped strings — review in QA. |

### L1 — short codes

| `l1_mapping` | Typical meaning |
|--------------|-----------------|
| **`AVBL`**, **`WL`**, **`RAC`** | Bookable subtypes |
| **`NB`** | Not bookable |
| **`TTU`** | Tap to update |
| **`Others`** | Fallback |

### L2 — display labels

Human-readable label (e.g. **`Available`**, **`Waitlist`**, **`Train Departed`**, **`Charting Done`**, …) — see SQL below.

### Canonical SQL (copy-paste)

```sql
CASE
  WHEN b.availability_status IS NULL AND b.last_updated_on_raw_epoch = 0 THEN 'TTU'
  WHEN LOWER(b.availability_status) LIKE 'available%' THEN 'Bookable'
  WHEN LOWER(b.availability_status) LIKE '%curr_avbl%' THEN 'Bookable'
  WHEN LOWER(b.availability_status) LIKE '%#%' THEN 'Bookable'
  WHEN LOWER(b.availability_status) LIKE '%wl%' THEN 'Bookable'
  WHEN LOWER(b.availability_status) LIKE '%rac%' THEN 'Bookable'
  WHEN LOWER(b.availability_status) LIKE '%train departed%' THEN 'Not Bookable'
  WHEN LOWER(b.availability_status) LIKE '%train cancel%' THEN 'Not Bookable'
  WHEN LOWER(b.availability_status) LIKE '%regret%' THEN 'Not Bookable'
  WHEN LOWER(b.availability_status) LIKE '%not available%' THEN 'Not Bookable'
  WHEN LOWER(b.availability_status) LIKE '%class not exis%' THEN 'Not Bookable'
  WHEN LOWER(b.availability_status) LIKE '%charting done%' THEN 'Not Bookable'
  WHEN LOWER(b.availability_status) LIKE '%chart in prog%' THEN 'Not Bookable'
  WHEN LOWER(b.availability_status) LIKE '%resvn suspended%' THEN 'Not Bookable'
  WHEN LOWER(b.availability_status) LIKE '%rt cls suspnde%' THEN 'Not Bookable'
  WHEN LOWER(b.availability_status) LIKE '%isl%delete%' THEN 'Not Bookable'
  ELSE 'Others'
END AS l0_mapping,

CASE
  WHEN b.availability_status IS NULL AND b.last_updated_on_raw_epoch = 0 THEN 'TTU'
  WHEN LOWER(b.availability_status) LIKE 'available%' THEN 'AVBL'
  WHEN LOWER(b.availability_status) LIKE '%curr_avbl%' THEN 'AVBL'
  WHEN LOWER(b.availability_status) LIKE '%#%' THEN 'AVBL'
  WHEN LOWER(b.availability_status) LIKE '%wl%' THEN 'WL'
  WHEN LOWER(b.availability_status) LIKE '%rac%' THEN 'RAC'
  WHEN LOWER(b.availability_status) LIKE '%train departed%' THEN 'NB'
  WHEN LOWER(b.availability_status) LIKE '%train cancel%' THEN 'NB'
  WHEN LOWER(b.availability_status) LIKE '%regret%' THEN 'NB'
  WHEN LOWER(b.availability_status) LIKE '%not available%' THEN 'NB'
  WHEN LOWER(b.availability_status) LIKE '%class not exis%' THEN 'NB'
  WHEN LOWER(b.availability_status) LIKE '%charting done%' THEN 'NB'
  WHEN LOWER(b.availability_status) LIKE '%chart in prog%' THEN 'NB'
  WHEN LOWER(b.availability_status) LIKE '%resvn suspended%' THEN 'NB'
  WHEN LOWER(b.availability_status) LIKE '%rt cls suspnde%' THEN 'NB'
  WHEN LOWER(b.availability_status) LIKE '%isl%delete%' THEN 'NB'
  ELSE 'Others'
END AS l1_mapping,

CASE
  WHEN b.availability_status IS NULL AND b.last_updated_on_raw_epoch = 0 THEN 'TTU'
  WHEN LOWER(b.availability_status) LIKE 'available%' THEN 'Available'
  WHEN LOWER(b.availability_status) LIKE '%curr_avbl%' THEN 'Available'
  WHEN LOWER(b.availability_status) LIKE '%#%' THEN 'Available'
  WHEN LOWER(b.availability_status) LIKE '%wl%' THEN 'Waitlist'
  WHEN LOWER(b.availability_status) LIKE '%rac%' THEN 'RAC'
  WHEN LOWER(b.availability_status) LIKE '%train departed%' THEN 'Train Departed'
  WHEN LOWER(b.availability_status) LIKE '%train cancel%' THEN 'Train Cancelled'
  WHEN LOWER(b.availability_status) LIKE '%regret%' THEN 'Regret'
  WHEN LOWER(b.availability_status) LIKE '%not available%' THEN 'Not Available'
  WHEN LOWER(b.availability_status) LIKE '%class not exis%' THEN 'Class not Exist'
  WHEN LOWER(b.availability_status) LIKE '%charting done%' THEN 'Charting Done'
  WHEN LOWER(b.availability_status) LIKE '%chart in prog%' THEN 'Chart in Progress'
  WHEN LOWER(b.availability_status) LIKE '%resvn suspended%' THEN 'Suspended'
  WHEN LOWER(b.availability_status) LIKE '%rt cls suspnde%' THEN 'Suspended'
  WHEN LOWER(b.availability_status) LIKE '%isl%delete%' THEN 'Station Deleted'
  ELSE 'Others'
END AS l2_mapping
```

**TTU rule:** `availability_status IS NULL` **and** `last_updated_on_raw_epoch = 0`.

### Example inventory-status rates (coach grain)

Define denominator explicitly (e.g. all coach rows, or one coach per tuple via `coach_position` dedupe):

```sql
-- % of coach slots that are bookable (L0), coach grain
100.0 * AVG(CASE WHEN l0_mapping = 'Bookable' THEN 1.0 ELSE 0.0 END) AS pct_bookable_coach_slots

-- % TTU (tap to update)
100.0 * AVG(CASE WHEN l0_mapping = 'TTU' THEN 1.0 ELSE 0.0 END) AS pct_ttu_coach_slots

-- % not bookable
100.0 * AVG(CASE WHEN l0_mapping = 'Not Bookable' THEN 1.0 ELSE 0.0 END) AS pct_not_bookable_coach_slots
```

For **tuple-** or **search-** level rates, aggregate to that grain first (e.g. `MAX`/`MIN` per tuple, or `COUNT` coaches per `l0_mapping`) so joins to **`train_details`** do not double-count.

## Column definitions (catalog + sample row)

MCP column search empty; definitions below combine catalog table description, owner notes, and **2026-05-19** sample. Extend when **`DESCRIBE`** or owners add detail.

### Identity, tuple slot & session

| Column | Type (inferred) | Definition |
|--------|-----------------|------------|
| **`mri_uuid`** | string | **Search correlation id** — same as **`search_details`** / **`train_details`** for this SRP load. |
| **`is_recommended`** | boolean | **Tuple block** — must match **`train_details`** for join (recommended vs normal). |
| **`train_position`** | int | **Tuple index within block** (0-based) — must match **`train_details`**. |
| **`coach_position`** | int | **Horizontal index** of coach/class within the tuple (0-based in sample). |
| **`mri_session_id`** | string | Session id (aligns with search/train for same event). |
| **`mri_client_id`** | string | Device id. |

### Train / class / inventory shown

| Column | Type (inferred) | Definition |
|--------|-----------------|------------|
| **`train_number`** | int / string | Train number for this coach row (same train as parent tuple). |
| **`class_name`** | string | Coach / class label (e.g. `3A`, `SL`). |
| **`quota`** | string | Quota code (e.g. `GN`). |
| **`total_fare`** | numeric | Fare shown for this coach option (sample: `1530`). |
| **`availability_status`** | string | **Raw** availability string from API — drive **`l0_mapping` / `l1_mapping` / `l2_mapping`**. |
| **`availability_number`** | int | Numeric availability indicator (sample: `54`) — **confirm** semantics with owner. |
| **`last_updated_on_raw_epoch`** | bigint | Epoch for last status update; **`0`** with null status ⇒ **TTU**. |
| **`last_updated_on_hr`** | string | Human-readable recency (e.g. `1 hr ago`). |

### Product flags

| Column | Type (inferred) | Definition |
|--------|-----------------|------------|
| **`is_tatkal`** | boolean | Tatkal coach option — **`NULL`** in sample; confirm enum. |
| **`is_seat_guarantee`** | boolean | **`true`** when **Seat Guarantee** was shown on this **coach** slot. Use for counting coaches with SG — see **Seat Guarantee (coaches shown)** below. |
| **`lb_prediction_percentage`** | double | Lower-berth prediction when shown — **`NULL`** in sample; see **`traveller_page_details`**. |

### Seat Guarantee (coaches shown) — owner-confirmed

**Number of coaches shown with Seat Guarantee** = coach rows where **`is_seat_guarantee = true`** (coach grain).

```sql
-- Coaches with Seat Guarantee (single search)
COUNT(CASE WHEN is_seat_guarantee = TRUE THEN 1 END) AS n_coaches_with_seat_guarantee

-- Distinct coach slots with SG (per search + tuple), if deduping horizontal slots
COUNT(DISTINCT CASE
  WHEN is_seat_guarantee = TRUE
  THEN CONCAT(mri_uuid, '|', srp_tuple_key, '|', CAST(coach_position AS VARCHAR))
END) AS n_coach_slots_with_seat_guarantee
```

Build **`srp_tuple_key`** on `coach_details` the same way as **`train_details`**. For **search-** or **tuple-level** metrics, aggregate coach counts to **`mri_uuid`** or **`(mri_uuid, srp_tuple_key)`** before joining upstream.

**Do not** use **`train_details`** for SG coach counts — SG exposure at **coach** level is only on **`coach_details.is_seat_guarantee`**.

### Free cancellation — coaches eligible (owner-confirmed)

**Free cancellation (FC)** is tied to the **SRP tuple** (train card), **not** to an individual coach. **`is_fc` is not on `coach_details`** — it lives on **`train_details`** only.

To get **number of coaches eligible for free cancellation**:

1. Join **`coach_details`** → **`train_details`** on **`mri_uuid`** + **`is_recommended`** + **`train_position`** (tuple key).
2. Count **coach rows** where the joined tuple has **`train_details.is_fc = true`** (every coach horizontally shown under an FC-eligible tuple counts).

```sql
SELECT
  c.mri_uuid,
  COUNT(CASE WHEN t.is_fc = TRUE THEN 1 END) AS n_coaches_fc_eligible
FROM rails_user_interaction.coach_details c
INNER JOIN rails_user_interaction.train_details t
  ON  c.mri_uuid = t.mri_uuid
  AND c.is_recommended = t.is_recommended
  AND c.train_position = t.train_position
WHERE c.__time >= TIMESTAMP '2026-05-01 00:00:00'
  AND c.__time <  TIMESTAMP '2026-05-02 00:00:00'
  AND t.__time >= TIMESTAMP '2026-05-01 00:00:00'
  AND t.__time <  TIMESTAMP '2026-05-02 00:00:00'
GROUP BY c.mri_uuid
```

| Product | Flag location | Coach-count rule |
|---------|---------------|------------------|
| **Seat Guarantee** | **`coach_details.is_seat_guarantee`** | Count coaches with flag **`true`** on the coach row (no train join required for the flag). |
| **Free cancellation** | **`train_details.is_fc`** | Join coach → train on **tuple key**; count coach rows where **`t.is_fc = true`**. |

### Event & channel

| Column | Type (inferred) | Definition |
|--------|-----------------|------------|
| **`__time`** | timestamp | Event time **UTC** — mandatory filter. |
| **`event_type`** | string | Sample: `BOOKING_GET_ROUTES`. |
| **`communication_type`** | string | Sample: `API Events`. |
| **`channel`**, **`os`**, **`business_unit`** | string | Raw channel triple → **`rail_channel`** `CASE`. |

### Ingest metadata

| Column | Type (inferred) | Definition |
|--------|-----------------|------------|
| **`mri_sys_location`** | string | MRI region marker. |
| **`mri_sys_log_timestamp`** | bigint | MRI log epoch. |
| **`kafka_*`** | various | Kafka ingest fields — not for business time. |

### Columns on `train_details` but not on `coach_details` (sample)

These tuple-level attributes are on **`train_details`** only — join on **`mri_uuid`** + **`is_recommended`** + **`train_position`** before using on coach rows:

| Topic | `train_details` column | Notes |
|-------|------------------------|--------|
| Inventory type | **`cluster_train`**, **`is_alternate`**, **`is_alt_doj_train`** (on **`train_details`**) | **direct / nearby / RE / `re_cluster` / alt_doj** — mutually exclusive rules in **`train_details.md`** (Inventory type) |
| **Free cancellation** | **`is_fc`** | FC eligibility is **per tuple**; count FC-eligible **coaches** via join (see **Free cancellation — coaches eligible**). |
| Stations, duration, etc. | various | Tuple / train card context |

Use **`coach_details`** alone for **availability / bookability** and **`is_seat_guarantee`**.

## Measures vs dimensions

- **Status mix (primary):** share of coach rows (or deduped slots) by **`l0_mapping`** — **Bookable** / **Not Bookable** / **TTU** / **Others**; drill with **`l1_mapping`** / **`l2_mapping`**.
- **Seat Guarantee coaches shown:** `COUNT` where **`coach_details.is_seat_guarantee = true`** — see **Seat Guarantee (coaches shown)**.
- **Free cancellation–eligible coaches shown:** join to **`train_details`** on tuple key; `COUNT` coach rows where **`train_details.is_fc = true`** — see **Free cancellation — coaches eligible**.
- **Coach slots per tuple:** `COUNT(*)` or `COUNT(DISTINCT coach_position)` per **`(mri_uuid, srp_tuple_key)`**.
- **Tuple / search grain:** aggregate coaches **before** joining to **`train_details`** or **`search_details`** unless the metric is intentionally coach-level.
- **Fare:** **`total_fare`** — confirm additivity; usually analyse at coach grain or `AVG`/`MIN` per tuple.
- **Time:** IST buckets from **`__time`** only.

## Joins

| Direction | Other table | On | Notes |
|-----------|-------------|-----|-------|
| To train tuple | `mum_datalake.rails_user_interaction.train_details` | **`mri_uuid`** AND **`is_recommended`** AND **`train_position`** (or **`srp_tuple_key`**) | **Required** for tuple attributes (**`is_fc`**, inventory type, duration, stations). **1:N** coaches per tuple. |
| To search | `mum_datalake.rails_user_interaction.search_details` | Via **`train_details`** or **`mri_uuid`** + tuple keys + **`__time`** | Prefer train bridge so tuple keys stay consistent. |
| Combined | `mum_datalake.rails_user_interaction.search_train_coach` | Pre-joined **search + train + coach** | **Prefer** over manual 3-way join — see **`search_train_coach.md`**. |
| To booking | `mum_datalake.rails_user_interaction.rail_booking_meta` | **`rail_channel`** + session/user/time | Indirect; rarely join coaches straight to bookings. |

**Example (train + coach + availability mapping):**

```sql
WITH trains AS (
  SELECT
    t.*,
    CONCAT(
      CASE WHEN t.is_recommended THEN 'rec' ELSE 'norm' END,
      '_',
      CAST(t.train_position AS VARCHAR)
    ) AS srp_tuple_key
  FROM rails_user_interaction.train_details t
  WHERE t.__time >= TIMESTAMP '2026-05-01 00:00:00'
    AND t.__time <  TIMESTAMP '2026-05-02 00:00:00'
),
coaches AS (
  SELECT
    c.*,
    CONCAT(
      CASE WHEN c.is_recommended THEN 'rec' ELSE 'norm' END,
      '_',
      CAST(c.train_position AS VARCHAR)
    ) AS srp_tuple_key,
    /* paste l0_mapping / l1_mapping / l2_mapping here with alias c */
    CASE
      WHEN c.availability_status IS NULL AND c.last_updated_on_raw_epoch = 0 THEN 'TTU'
      WHEN LOWER(c.availability_status) LIKE 'available%' THEN 'Bookable'
      /* ... full CASE from Availability status mapping section ... */
      ELSE 'Others'
    END AS l0_mapping
  FROM rails_user_interaction.coach_details c
  WHERE c.__time >= TIMESTAMP '2026-05-01 00:00:00'
    AND c.__time <  TIMESTAMP '2026-05-02 00:00:00'
)
SELECT
  tr.mri_uuid,
  tr.srp_tuple_key,
  co.coach_position,
  co.class_name,
  co.availability_status,
  co.l0_mapping,
  tr.train_number
FROM trains tr
INNER JOIN coaches co
  ON  co.mri_uuid = tr.mri_uuid
  AND co.srp_tuple_key = tr.srp_tuple_key
```

See **`context/JOIN_REGISTRY.md`**.

## Pitfalls

- **Join without tuple keys:** `mri_uuid` alone is **not** enough — multiple tuples and many coaches per search; always include **`is_recommended`** + **`train_position`** (or **`srp_tuple_key`**).
- **`train_position` mismatch:** coach and train **`train_position`** / **`is_recommended`** must come from the **same** SRP load (same **`__time`** window).
- **TTU detection:** requires **both** null **`availability_status`** and **`last_updated_on_raw_epoch = 0`**.
- **LIKE order:** mapping is **order-sensitive** in the owner `CASE`; keep logic in sync if strings change.
- **Fan-out:** search → train → coach multiplies rows; define denominator grain for **% bookable / % TTU**.
- **Inventory type / FC on train only:** do not infer **direct / nearby / RE** or **`is_fc`** from coach rows — join **`train_details`** on the tuple key. **`is_fc` is not on `coach_details`**.
- **SG vs FC:** **`is_seat_guarantee`** = coach-level; **`is_fc`** = tuple-level (propagates to all coaches in the tuple after join).
- **Catalog gap:** extend via **`DESCRIBE`** when new columns appear.

## Column inventory caveat

**30 columns** from **`SELECT * … LIMIT 1`** (2026-05-19 UTC). **`dataplatformCatalogColumns`** returned no definitions. Refine **`availability_number`**, **`is_tatkal`**, and **`Others`** mapping edge cases with owners as needed.

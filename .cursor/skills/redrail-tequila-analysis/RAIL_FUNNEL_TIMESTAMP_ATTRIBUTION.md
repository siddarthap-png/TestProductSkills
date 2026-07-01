# RedRail funnel — session timestamp attribution (optional)

> **Not a mandatory join rule.** Use this pattern **only when the use case requires** linking funnel steps by **which page load preceded which downstream action** (e.g. which SRP led to a traveller page, which traveller page led to a txn, txn back to SRP).
>
> For other questions (inventory on SRP, search volumes, booking meta by `order_uuid`), use **table-specific keys** in `JOIN_REGISTRY.md` and per-table context — do **not** force timestamp windows.

## Canonical funnel (product order)

```text
SRP (search_details) → Traveller (traveller_page_details) → Payment (order_details) → Booking / txn (rail_booking_meta)
```

**Rail transaction data — prefer `rail_booking_meta`:** For booking / txn metrics, funnel downstream joins, and conversion analysis, use **`rails_user_interaction.rail_booking_meta`** first. It is a **comprehensive summary** (one row per **`order_uuid`**) built after upstream handling of ticket/payment/add-on cases, and includes **offer**, **wallet**, and **add-on** fields. **`transaction.rail_ticket_events`** needs extra filters (**`event_type`**, **`transaction_charge`**, etc.) to approximate the same population and lacks much of that context — use it only when the question needs **raw ticket-level** fields not present on **`rail_booking_meta`** (see **Txn / booking downstream** below).

**Adjacent attribution:** downstream event time falls in the **exclusive window** opened by the upstream step’s row time until the **next** row of that same step type in the session.

**Non-adjacent attribution:** same window logic — build windows on the **anchor** step you need (SRP, traveller, or payment), then join the **downstream** table on `mri_session_id` and time-in-window. Examples:

| Question | Anchor (build `LEAD` windows on) | Downstream |
|----------|-----------------------------------|------------|
| Which **SRP** for this traveller? | `search_details` | `traveller_page_details.__time` |
| Which **traveller** for this payment? | `traveller_page_details` | `order_details.__time` |
| Which **traveller** for this booking? | `traveller_page_details` | **`rail_booking_meta.time_of_event`** (preferred) |
| Which **payment** for this booking? | `order_details` | **`rail_booking_meta.time_of_event`** (preferred) |
| Which **SRP** for this booking? (skip traveller/payment) | `search_details` | **`rail_booking_meta.time_of_event`** (preferred) |
| Which **SRP** for this payment? | `search_details` | `order_details.__time` |

Chain attribution (SRP → traveller → txn) can be done in **one** query with two window joins, or by **chaining** adjacent joins; pick based on grain and performance.

## Do not use `mri_uuid` across funnel tables

| Table pair | Join key |
|------------|----------|
| `search_details` ↔ `train_details` / `coach_details` | **`mri_uuid`** (same SRP load) |
| `search_details` ↔ `traveller_page_details` | **`mri_session_id` + timestamp window** — **not** `mri_uuid` |
| `traveller_page_details` ↔ `order_details` | **`mri_session_id` + timestamp window** |
| `traveller_page_details` / `order_details` ↔ **`rail_booking_meta`** | **`mri_session_id` + timestamp window** on **`time_of_event`** (preferred for funnel txn) |
| `traveller_page_details` / `order_details` ↔ `rail_ticket_events` | Same window on **`time_of_event`** — **only if** raw ticket fields are required; apply ticket-event filters |
| Order / booking grain | **`order_uuid`** on **`rail_booking_meta`** (PK); links to **`order_details`** on same key |

See `tables/mum_datalake.rails_user_interaction.traveller_page_details.md`.

## Window construction (canonical template)

Partition **`mri_session_id`**, order by the anchor table’s **UTC event time**. Half-open interval **`(anchor_time, next_anchor_time)`**.

```sql
-- Replace <anchor_table> and anchor_time column per step (__time for interaction tables).
WITH anchor_base AS (
  SELECT
    mri_session_id,
    <anchor_time_col> AS anchor_time,
    coalesce(
      lead(<anchor_time_col>) OVER (
        PARTITION BY mri_session_id
        ORDER BY <anchor_time_col>
      ),
      <anchor_time_col> + INTERVAL '6' HOUR
    ) AS next_anchor_time
    -- , other anchor dimensions (doj, train_number, class_name, channel, …)
  FROM <anchor_table>
  WHERE <bounded UTC filter on anchor time>
    -- step-specific filters, e.g. search_details: event_type = 'BOOKING_GET_ROUTES'
)
```

**Join downstream** (example: txn to traveller):

```sql
FROM anchor_base a
LEFT JOIN <downstream_table> d
  ON  d.mri_session_id = a.mri_session_id
 AND d.<downstream_time_col> > a.anchor_time
 AND d.<downstream_time_col> < a.next_anchor_time
```

| Parameter | Default | Notes |
|-----------|---------|--------|
| **Tail when no next event** | **`anchor_time + INTERVAL '6' HOUR`** | Owner-confirmed for traveller→txn example; state in SQL if you change per hop. |
| **Interval** | Half-open: `>` anchor, `<` next | Events exactly at `next_anchor_time` belong to the **next** anchor row. |
| **Session key** | `mri_session_id` | Required on both sides. |

## Event time columns by table

| Funnel step | Table | Anchor / downstream time column |
|-------------|--------|----------------------------------|
| SRP | `rails_user_interaction.search_details` | **`__time`** (UTC) |
| Traveller | `rails_user_interaction.traveller_page_details` | **`__time`** (UTC) |
| Payment | `rails_user_interaction.order_details` | **`__time`** (UTC) |
| **Booking / txn (preferred)** | `rails_user_interaction.rail_booking_meta` | **`time_of_event`** (UTC) — one row per **`order_uuid`** |
| Txn (fallback) | `transaction.rail_ticket_events` | **`time_of_event`** (UTC) — raw ticket events; extra filters required |

Always apply **bounded UTC** filters on both anchor and downstream tables for pruning (`GLOBAL_FILTERS.md`).

## Txn / booking downstream — `rail_booking_meta` first

| Prefer | When |
|--------|------|
| **`rail_booking_meta`** | Default for **all rail transaction / booking** questions: conversions, offer/wallet usage, add-ons (FC/SG/RAC protect), revenue, channel, route, AP/DOJ, funnel attribution to bookings. Bounded **`time_of_event`** (UTC) + channel/country filters per use case. See **`tables/mum_datalake.rails_user_interaction.rail_booking_meta.md`**. |
| **`transaction.rail_ticket_events`** | Only when metrics need **ticket-level raw fields** not on **`rail_booking_meta`** (e.g. per-ticket **`berth_preference`** / **`current_berth_code`** arrays). Must apply owner filters such as **`country_code = 'IND'`**, **`event_type = 101`**, **`transaction_charge > 0`** — easy to mis-count if omitted. Does **not** replace **`rail_booking_meta`** for offer/wallet/add-on summaries. |

**Funnel timestamp join** (traveller → booking, SRP → booking, etc.): use **`rail_booking_meta.mri_session_id`** and **`time_of_event`** in the anchor window — same half-open rule as other downstream steps.

## Derived channel (optional slice)

Use the same **`rail_channel`** `CASE` as `search_details.md` when filtering or reporting by product channel:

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

## SRP anchor filters

When the anchor is **SRP** and the metric is **route search** behaviour:

- Apply **`event_type = 'BOOKING_GET_ROUTES'`** (mandatory **M2** on `search_details`).
- Do not use `BOOKING_CONNECTING_TRAINS` unless the user explicitly asks — different `mri_uuid`, double-count risk.

## Payment anchor

**Payment page** = **`rails_user_interaction.order_details`** (product naming). Many rows per **`order_uuid`**; build windows on **`__time`** ordered within session (same `LEAD` pattern). Link to booking via **`order_uuid`** = `rail_booking_meta.order_uuid` when the question needs **completed** orders, not for funnel time attribution alone.

## Downstream filters

**`rail_booking_meta` (default):**

```sql
WHERE time_of_event >= TIMESTAMP '…'   -- UTC bound (M1)
  AND time_of_event <  TIMESTAMP '…'
  -- e.g. channel = 'RB_ANDROID', country / status per use case
```

Add predicates from the table context (channel, booking status, etc.) — **no** `event_type` / `transaction_charge` pair needed; ETL already summarized valid bookings.

**`rail_ticket_events` (fallback only):**

```sql
WHERE time_of_event >= TIMESTAMP '…'
  AND time_of_event <  TIMESTAMP '…'
  AND country_code = 'IND'
  AND event_type = 101
  AND transaction_charge > 0
```

State in SQL when using **`rail_ticket_events`** why **`rail_booking_meta`** was insufficient.

## Reference pattern — traveller page → booking (preferred)

Parameterized structure (replace date literals with analysis `params`). Uses **`rail_booking_meta`** for downstream booking rows:

```sql
WITH trvl_page_base AS (
  SELECT
    cast(__time AT TIME ZONE 'Asia/Kolkata' AS date) AS date_ist,
    CASE
      WHEN channel = 'MOBILE_APP' AND os = 'Android' AND business_unit = 'RAILS'   THEN 'RB_ANDROID'
      WHEN channel = 'MOBILE_APP' AND os = 'iOS'     AND business_unit = 'RAILS'   THEN 'RB_IOS'
      WHEN channel = 'MOBILE_APP' AND os = 'Android' AND business_unit = 'REDRAIL' THEN 'RR_ANDROID'
      WHEN channel = 'MOBILE_APP' AND os = 'iOS'     AND business_unit = 'REDRAIL' THEN 'RR_IOS'
      WHEN channel = 'MOBILE_WEB'      THEN 'MOBILEWEB'
      WHEN channel = 'WEB_DIRECT'      THEN 'DESKTOP'
      ELSE 'OTHERS'
    END AS rail_channel,
    mri_session_id,
    __time AS trvl_page_time,
    coalesce(
      lead(__time) OVER (PARTITION BY mri_session_id ORDER BY __time),
      __time + INTERVAL '6' HOUR
    ) AS next_trvl_page_time,
    doj,
    train_number,
    class_name,
    quota,
    from_station_code,
    to_station_code,
    lb_prediction_percentage
  FROM rails_user_interaction.traveller_page_details
  WHERE __time >= TIMESTAMP '…'
    AND __time <  TIMESTAMP '…'
),

booking_base AS (
  SELECT
    mri_session_id,
    order_uuid,
    time_of_event,
    channel,
    offer_flag,
    offer_amount,
    wallet_offer_amount,
    wallet_flag,
    fc_flag,
    sg_flag,
    total_amount,
    amount_paid
    -- journey / train attrs as needed
  FROM rails_user_interaction.rail_booking_meta
  WHERE time_of_event >= TIMESTAMP '…'
    AND time_of_event <  TIMESTAMP '…'
    -- channel, country, status per analysis
)

SELECT
  a.*,
  b.order_uuid,
  b.time_of_event,
  b.offer_flag,
  b.wallet_offer_amount
  -- …
FROM trvl_page_base a
LEFT JOIN booking_base b
  ON  a.mri_session_id = b.mri_session_id
 AND b.time_of_event > a.trvl_page_time
 AND b.time_of_event < a.next_trvl_page_time
```

### Reference — traveller page → txn (`rail_ticket_events` fallback)

Use only for **berth-level ticket fields** (owner LB example). Same window join; replace **`booking_base`** with **`txn_base`** on **`transaction.rail_ticket_events`** and apply **`event_type = 101`**, **`transaction_charge > 0`**, etc.

## SRP → traveller (adjacent)

```sql
WITH srp_base AS (
  SELECT
    mri_session_id,
    mri_uuid,
    __time AS srp_time,
    coalesce(
      lead(__time) OVER (PARTITION BY mri_session_id ORDER BY __time),
      __time + INTERVAL '6' HOUR
    ) AS next_srp_time
    -- src_code, dest_code, doj, …
  FROM rails_user_interaction.search_details
  WHERE __time >= TIMESTAMP '…'
    AND __time <  TIMESTAMP '…'
    AND event_type = 'BOOKING_GET_ROUTES'
)

SELECT
  s.*,
  t.*
FROM srp_base s
LEFT JOIN rails_user_interaction.traveller_page_details t
  ON  t.mri_session_id = s.mri_session_id
 AND t.__time > s.srp_time
 AND t.__time < s.next_srp_time
WHERE t.__time >= TIMESTAMP '…'
  AND t.__time <  TIMESTAMP '…'
```

## Traveller → payment (adjacent)

Same pattern: anchor `trvl_page_base`, downstream `order_details.__time` in `(trvl_page_time, next_trvl_page_time)`.

## Booking → SRP (non-adjacent)

Build **`srp_base`** windows only; join **`rail_booking_meta`** (preferred) without requiring traveller/payment in between:

```sql
FROM srp_base s
LEFT JOIN booking_base b
  ON  b.mri_session_id = s.mri_session_id
 AND b.time_of_event > s.srp_time
 AND b.time_of_event < s.next_srp_time
```

**Interpretation:** booking is attributed to the **SRP search row whose session window contains `time_of_event`** (usually the last SRP before booking within that window). If multiple SRPs exist in one long gap before booking, the window is defined by **LEAD on SRP rows only** — not by traveller visits.

## Agent checklist

- [ ] User question **needs** funnel step attribution (not just same-session counts).
- [ ] Anchor table and downstream table identified; **non-adjacent** called out in prose.
- [ ] **`LEAD` + 6h tail** on anchor; join `mri_session_id` + half-open times.
- [ ] **No cross-table `mri_uuid`** for funnel links.
- [ ] Bounded **UTC** on all touched tables; IST only in `SELECT`/`GROUP BY`.
- [ ] SRP anchor uses **`BOOKING_GET_ROUTES`** when counting/linking route search.
- [ ] **Rail txn / booking downstream** uses **`rail_booking_meta`** unless user needs raw **`rail_ticket_events`** fields.
- [ ] State **optional** nature — not merged into global mandatory filters.

## Pitfalls

- **Not one-to-one:** Multiple traveller loads or SRP refreshes per session → many-to-many without dedupe rules at report grain.
- **Tail bias:** Last event in session gets a **6h** synthetic window — long gaps may over-attribute downstream events.
- **Competing anchors:** Txn→SRP and Txn→traveller can imply different SRP rows; document which anchor wins for the metric.
- **Do not replace** `search_details.mri_uuid` = `train_details.mri_uuid` for inventory metrics.
- **Payment rows:** Multiple `order_details` events per `order_uuid` — window on **`__time`**, not on `order_uuid` alone.

## Related context

- `GLOBAL_FILTERS.md` — UTC / IST
- `JOIN_REGISTRY.md` — registry rows for timestamp funnel links
- `tables/mum_datalake.rails_user_interaction.search_details.md`
- `tables/mum_datalake.rails_user_interaction.traveller_page_details.md`
- `tables/mum_datalake.rails_user_interaction.order_details.md`
- `tables/mum_datalake.rails_user_interaction.rail_booking_meta.md` — **default** rail transaction table

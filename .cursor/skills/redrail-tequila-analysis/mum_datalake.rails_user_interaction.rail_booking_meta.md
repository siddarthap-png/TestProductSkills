# Table: `mum_datalake.rails_user_interaction.rail_booking_meta`

> **Owner-confirmed** context (RedRail booking summary).

## Summary

| Field | Value |
|-------|--------|
| **Catalog table** | `mum_datalake.rails_user_interaction.rail_booking_meta` (filename / catalog discovery). |
| **SQL in this repo / MCP execution** | **`rails_user_interaction.rail_booking_meta`** only — **do not** prefix with **`mum_datalake.`** (execution error). See **`context/GLOBAL_FILTERS.md`** G3 and **`context/README.md`**. |
| **Purpose** | Customer **summary** table for a **single rail transaction**: one row per booking with booking, payment, and add-on context combined from upstream facts. |
| **Provenance (lineage)** | Built by combining **`rail_ticket_events`**, **`rail_payment_events`**, and **`addon_details`** into one summarized transaction view. *(Exact upstream object names in MRI may include catalog/schema prefix—confirm in your environment.)* |
| **Default for txn analytics** | **Prefer this table** over **`transaction.rail_ticket_events`** for rail booking / transaction metrics. Upstream ticket events need extra filters (**`event_type`**, **`transaction_charge`**, etc.) to match the summarized population; this table already reflects handled cases and exposes **offer**, **wallet**, and **add-on** fields (**`offer_flag`**, **`wallet_offer_amount`**, **`fc_flag`**, **`sg_flag`**, …). Use **`rail_ticket_events`** only when the question needs **raw per-ticket** columns not present here (e.g. berth arrays). |
| **Grain** | **One row per rail transaction** (one booking). |
| **Primary key** | **`order_uuid`** — unique per transaction. |
| **Mandatory time column** | **`time_of_event`** (stored in **UTC**). Every query must bound this column. |
| **Calendar date columns** | **`doi`** is derived from **`time_of_event`** and is the **UTC calendar date** of that event. For **India business date (DOI in IST)**, do **not** use raw `doi` for local-day logic—derive from IST-converted `time_of_event` (see **Time zone rules** below). |

## Time zone rules (UTC → IST) — **required for this table and any use case built on it**

1. **`time_of_event`** is stored in **UTC**.
2. **`doi`** is derived from **`time_of_event`** and represents the **UTC** calendar date (not IST wall-calendar day).
3. For **all reporting or filtering by “Indian” calendar day**, the agent must:
   - Convert **`time_of_event`** to **IST** (`Asia/Kolkata`), then
   - Derive **IST DOI** (date of incidence in India) from that converted timestamp when a date grain is needed.

**Athena / Trino pattern** (Spark `from_utc_timestamp` is not supported in Athena). See **`context/GLOBAL_FILTERS.md`** — **do not** wrap IST wall time in `CAST(… AS TIMESTAMP)`:

```sql
-- IST wall time (UTC instant → India wall clock)
time_of_event AT TIME ZONE 'Asia/Kolkata' AS time_of_event_ist

-- IST calendar date (use for IST DOI / daily India rollups)
CAST(time_of_event AT TIME ZONE 'Asia/Kolkata' AS date) AS doi_ist
```

Use **bounded predicates on `time_of_event` in UTC** for pruning (see mandatory filters). When the user asks for an IST date range, translate their inclusive IST dates to **UTC bounds** on `time_of_event` (or filter on `doi_ist` with care so partition pruning still applies—prefer rewriting to UTC `time_of_event` range when possible).

## Mandatory filters

| ID | Predicate | Reason |
|----|-------------|--------|
| M1 | **Bounded `time_of_event` range in UTC** with **±1 day buffer** vs the logical analysis window (**`GLOBAL_FILTERS.md` G4**); enforce exact IST dates/times in downstream CTEs after `AT TIME ZONE 'Asia/Kolkata'`. | Table-wide pruning; avoids full scans. **Required** on every query unless the user explicitly waives with rationale. |

No other mandatory filters are documented here until owners add them (e.g. channel subset, status filters).

## Column definitions

### Keys & identity

| Column | Type (catalog) | Definition |
|--------|----------------|--------------|
| **`order_uuid`** | string | **Primary key.** Unique per **transaction** (one rail booking transaction). |
| **`order_rank`** | bigint | **Nth transaction for `mobile_no`.** `1` = first-ever rail transaction for that mobile; increments on each subsequent transaction for the same mobile. |
| **`user_type`** | string | **Derived from `order_rank`:** `order_rank = 1` → **`'NU'`** (new user); otherwise **`'RU'`** (repeat user). |
| **`mobile_no`** | string | **Hashed** identifier. **May be selected and used in joins/filters** by the agent; still treat as sensitive per org policy. |

### Time

| Column | Type | Definition |
|--------|------|--------------|
| **`time_of_event`** | timestamp | Event timestamp for the row; stored in **UTC** — **mandatory filter** column. For **IST hour-of-day**, use **`extract(hour FROM time_of_event AT TIME ZONE 'Asia/Kolkata')`** (same rule as `date_of_journey`; avoid `hour(cast(...))`). |
| **`doi`** | date | Derived from **`time_of_event`**; **UTC** calendar date (not IST). For IST day, use **`CAST(time_of_event AT TIME ZONE 'Asia/Kolkata' AS date)`**. |
| **`doj`** | date | **Calendar date of journey** (date type only). Use for date-only joins or filters; for **scheduled departure clock time** (IST buckets, time-of-day stickiness), prefer **`date_of_journey`**. |
| **`date_of_journey`** | timestamp | **Planned journey start instant in UTC** (wall-time of when the user is expected to **board and depart**). Use this—not raw `doj` alone—for **time-of-day** analysis. For **IST wall time** use **`date_of_journey AT TIME ZONE 'Asia/Kolkata'`** (no `CAST … AS TIMESTAMP`); for **IST calendar date** use `CAST(date_of_journey AT TIME ZONE 'Asia/Kolkata' AS date)`. For **IST hour-of-day (0–23)** use **`extract(hour FROM date_of_journey AT TIME ZONE 'Asia/Kolkata')`** (do **not** use `hour(cast(...))` on Athena for this column—it can return the UTC hour). **`NULL`** means the instant is unknown; exclude or handle explicitly in analyses that need boarding-time buckets. |

### Channel

| Column | Type | Definition |
|--------|------|--------------|
| **`channel`** | string | Where the transaction was placed: **`RB_ANDROID`**, **`RR_ANDROID`**, **`RB_IOS`**, **`RR_IOS`**, **`MOBILEWEB`**, **`DESKTOP`**, **`SNAPMINT_MOBILEWEB`**, plus **`OTHERS`** as needed. Same vocabulary as the **derived `rail_channel`** `CASE` on **`mum_datalake.rails_user_interaction.search_details`** (and the same expression on **`traveller_page_details`**, **`order_details`**) — join or compare using that `CASE` when linking interaction events to bookings. |

### Route, distance, and station codes

| Column | Type | Definition |
|--------|------|------------|
| **`boarding_station_code`** | string | IRCTC / product **boarding** station code for the journey (use with **`dropping_station_code`** to build a stable **route key**). |
| **`dropping_station_code`** | string | **Dropping / destination** station code for the journey. |
| **`distance`** | double | **Route distance in kilometres** between **`boarding_station_code`** and **`dropping_station_code`** (network path per ETL; treat as product fact). Use for **haul-length** segmentation (e.g. &lt;300 km, 300–600 km, &gt;600 km). **`NULL`** if unmappable; analyses should document whether such rows are dropped or bucketed separately. For **search-grain** OD distance without scanning txn history, prefer **`rails_user_interaction.distance_mapping`** (daily pair snapshot; see **`distance_mapping.md`**). |

### Booking status

| Column | Type | Definition |
|--------|------|--------------|
| **`booking_status`** | array&lt;string&gt; | Array of **per-ticket** statuses at time of booking. Examples: **`WL`** (waitlist), **`CNF`** (confirmed), **`RAC`**. |
| **`booking_status_type`** | string | **Derived** summary of `booking_status`. Example: **`all_confirmed`** means every entry in the array was **`CNF`**. *(Document other enum values as owners define them.)* |

### Money & premiums

| Column | Type | Definition |
|--------|------|--------------|
| **`base_fare`** | double | **Ticket base price** (actual rail fare component). |
| **`amount`** | double | **`base_fare` + transaction charges + PG (payment gateway) charges**, etc. (excludes the FC / SG / RAC protect **premium** line items that sit in `*_premium` columns; **`total_amount`** adds those premiums on top—see below). |
| **`fc_premium`** | double | **Free cancellation** premium amount (add-on). |
| **`sg_premium`** | double | **Seat guarantee** premium amount (add-on). |
| **`racp_premium`** | double | **RAC protect** premium amount (add-on). |
| **`fc_flag`** | int | **`1`** if FC premium was added, **`0`** if not. |
| **`sg_flag`** | int | **`1`** if SG premium was added, **`0`** if not. |
| **`racp_flag`** | int | **`1`** if RAC protect premium was added, **`0`** if not. |
| **`total_amount`** | double | **`amount` + all applicable premiums** (FC + SG + RAC protect, etc., per pipeline rules). |
| **`amount_paid`** | double | Should **match `total_amount`** (row-level invariant for QA). |
| **`online_amount`** | double | Portion of **`amount_paid`** actually paid out-of-pocket by the user (cash/card/UPI net of wallet/coupon). |
| **`offer_amount`** | double | Discount applied to the user (coupon / offer discount component). |
| **`wallet_offer_amount`** | double | Wallet balance applied toward the booking ( **`0`** or NULL if none—confirm nullability in data). |

**Invariant checks (QA):** `amount_paid` ≈ `total_amount`; components of paid split should reconcile with product definitions.

### Other notable columns (from catalog; extend as needed)

| Column | Type | Notes |
|--------|------|--------|
| `mri_session_id`, `mri_client_id` | string | MRI session / client identifiers. |
| `rb_user_id` | bigint | redBus user id when mapped. |
| `booking_type` | int | Codebook TBD. |
| `train_number`, `train_name`, `class`, `quota` | strings | Journey / inventory attributes. |
| `boarding_*`, `dropping_*`, `destination_city` | strings | Route / geography (see **Route, distance, and station codes** for `boarding_station_code`, `dropping_station_code`, **`distance`**). |
| `number_of_passengers` | int | Passenger count. |
| `cnf_seats`, `wl_seats`, `rac_seats`, `nosb_seats` | bigint | Seat bucket counts. |
| `child_seat_flag`, `single_seat_flag` | int | Flags TBD. |
| `offer_flag`, `offer_code` | int / string | Offer attribution. |
| `wallet_flag`, `wallet_core_flag`, `wallet_core_amount` | int / double | Wallet usage splits—confirm with metric owners vs `wallet_offer_amount`. |
| `addon_flag`, `addon_split` | int / string | Other add-ons. |
| `service_provider_id` | string | Operator / provider dimension. |

## Measures vs dimensions

- **Additive at transaction grain:** counts of rows; sums of money columns **only at PK `order_uuid` grain** (one row per order—sums are over transactions).
- **Do not double-count:** this table is already **one row per `order_uuid`**; joining to facts at finer grain requires dedupe or subquery.
- **Ratios:** use documented numerators/denominators (e.g. offer discount % vs `amount_paid` or `total_amount` per metric owner).

## Joins from this table

| Direction | Other table | Keys | Notes |
|-----------|-------------|------|-------|
| From search / traveller / payment (funnel) | `search_details`, `traveller_page_details`, `order_details` | **`mri_session_id`** + **`time_of_event`** in upstream **timestamp window** (optional; see **`RAIL_FUNNEL_TIMESTAMP_ATTRIBUTION.md`**) | Prefer **`rail_booking_meta`** as funnel **booking** downstream, not **`rail_ticket_events`**. |
| To payment step | `order_details` | **`order_uuid`** | Same checkout order when booking completes. |
| Lineage | `rail_ticket_events`, `rail_payment_events`, `addon_details` | Per ETL | **Denormalized summary** of those sources; drill to **`rail_ticket_events`** only for raw ticket-level fields. |

## Pitfalls

- **Do not default to `rail_ticket_events`:** Easy to mis-count without **`event_type`**, **`transaction_charge`**, and related filters. For offer/wallet/add-on/revenue KPIs, stay on **`rail_booking_meta`**.
- **`doj` vs `date_of_journey`:** **`doj`** is a **date** only (no clock). **`date_of_journey`** carries the **UTC instant** needed for **IST time-of-day** (boarding / departure) analysis; do not substitute `doj` for hour bucketing.
- **`date_of_journey` NULLs:** Rows with missing **`date_of_journey`** cannot be assigned an IST boarding-time bucket; time-of-day stickiness should be **NULL / excluded** per analysis rules, not silently treated as a single bucket.
- **IST vs UTC:** Using raw **`doi`** for “India daily KPIs” without IST conversion will **mis-assign** events near midnight IST.
- **`booking_status`** is an **array** — use `contains`, `cardinality`, or unnest patterns appropriate to Athena/Trino.
- **Money reconciliation:** always sanity-check **`amount_paid`** vs **`total_amount`** and the split fields per finance rules.

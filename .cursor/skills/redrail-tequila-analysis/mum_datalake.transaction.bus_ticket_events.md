# Table: `mum_datalake.transaction.bus_ticket_events`

> **DRAFT — verify before analysis.** **Catalog-backed (DataPlatform MCP)** where noted; column coverage may be incomplete (semantic catalog batches). Reconcile with Glue / DDL and other `context/` docs when you run a specific analysis. Stakeholders should **re-validate** filters, grain, and rail-slice SQL against owners and live distincts before treating this file as authoritative.

## Summary

| Field | Value |
|-------|--------|
| **Document status** | **Draft** — keep for now; **verify** column list, joins, and rail conventions against Glue / owners and other `context/tables/*.md` files when you start an analysis. |
| **Catalog table** | `mum_datalake.transaction.bus_ticket_events` (Athena often uses **`transaction.bus_ticket_events`** without the catalog prefix—use the form that works in your workspace). |
| **Purpose (catalog)** | Iceberg table of **B2C bus ticket booking events** across **all redBus-supported countries**. Captures the **full lifecycle** of a ticket in the booking funnel: creation, tentative booking, **confirmation**, cancellation, discard, and **update** events, plus pricing, channel, customer, seat, route, and metadata needed for funnel, sales, seats sold, and TIN-level analysis. |
| **Grain** | **One row per emitted ticket event** at item / order lifecycle granularity (multiple rows per **`order_uuid`** / **`item_uuid`** across `event_type` and updates). Not one row per completed booking unless filtered/deduped. |
| **Primary key (catalog)** | *None declared* in catalog (`primary_key_columns` empty). Practically, treat **`transaction_id`** as a per-event identifier where populated; confirm uniqueness with owners before deduping. |
| **Mandatory time column** | **`time_of_event`** — **UTC**; bound on every query (**M1**). |
| **Physical design hints (catalog)** | **Distribution-style keys:** `country_code`, `event_type`, `time_of_event`. **Sort key:** `event_type`. (Use bounded `time_of_event` + selective `country_code` / `event_type` predicates for pruning where Iceberg/Athena plans allow.) |
| **Rail cross-product** | For rails work that only needs **bus transaction counts and DOI/DOJ/ap_days**, see **Rail cross-product use case** — **`COUNT(DISTINCT order_uuid)`** with **M1–M5**, IST **DOI** from **`time_of_event`**, IST **DOJ** from **`date_of_journey`**, **`ap_days` = `date_diff('day', doi_ist, doj_ist)`**. |

### Scope note (India vs international)

The table is **global**. For **India-only** work, filter **`country_code = 'IND'`**. For **RedBus Android** app traffic, use the **`sales_channel`** literal in **Mandatory filters** (and validate distincts in your environment).

## MCP catalog usage

| Task | Tool | Notes |
|------|------|--------|
| Column semantics / enums | `dataplatformCatalogColumns` | Pass **`table_names: ["bus_ticket_events"]`** (short name). Pair with a **`search_query`** that names dimensions you care about; repeat with different queries to widen coverage. |
| Table-level description | `dataplatformCatalogTables` | Search e.g. `"bus_ticket_events"`. |

## Time zone rules (UTC → IST) — **required for reporting**

1. **`time_of_event`** is stored in **UTC**.
2. For **IST wall time** and **India calendar-day** KPIs, convert in SQL (do not assume `date_of_event` / `user_selected_date` replace **`time_of_event`** unless a metric owner says so).

**Athena / Trino pattern:**

```sql
CAST(time_of_event AT TIME ZONE 'Asia/Kolkata' AS TIMESTAMP) AS time_of_event_ist

CAST(time_of_event AT TIME ZONE 'Asia/Kolkata' AS date) AS doi_ist
```

Keep **pruning predicates on raw `time_of_event` in UTC** where possible.

## Mandatory filters

### Universal

| ID | Predicate | Reason |
|----|-------------|--------|
| M1 | **Bounded `time_of_event` in UTC** | Cost control; table scale. Waive only with explicit user rationale. |

### Documented slice — **RB Android · India · confirmed item event**

| ID | Predicate | Reason |
|----|-------------|--------|
| M2 | `sales_channel = 'RB:MOBILEWEB#droidapp'` | **RedBus Android** (catalog enum literal). |
| M3 | `country_code = 'IND'` | **India** geography. |
| M4 | `event_class = 2` | **Item event** (bus ticket line-item events; see **Event taxonomy**). |
| M5 | `event_type = 101` | **Confirmed** — payment received and **TIN generated** (see **Event taxonomy**). |

**Reporting rule:** derive stakeholder-facing **dates/hours** from **IST-converted `time_of_event`**, unless a metric definition explicitly requires UTC.

## Rail cross-product use case — **bus transactions only** (minimal columns)

For **redRail / rails analytics** that only need **bus-side transaction volume and timing** (not seat layout, fares, traveller arrays, etc.), you can ignore the full column dictionary below and work from a **small fact slice**.

### Mandatory filters for this slice

Apply **M1–M5** (bounded **`time_of_event`** in UTC, **`sales_channel`**, **`country_code`**, **`event_class`**, **`event_type`**) as in the tables above. **Do not** drop M1 for cost reasons.

### Minimal column set

| Column | Rail-side role |
|--------|----------------|
| **`order_uuid`** | **Transaction key** — use **`COUNT(DISTINCT order_uuid)`** as **number of bus transactions** (after M1–M5). |
| **`time_of_event`** | **UTC** event timestamp → derive **DOI in IST** (calendar date) for booking-day logic. |
| **`date_of_journey`** | Journey timestamp from catalog → derive **DOJ in IST** (calendar date) for travel-day logic. |
| *(filters only)* | `sales_channel`, `country_code`, `event_class`, `event_type` — required predicates, not measures. |

Treat **`event_type = 101`** (with M4–M5) as **confirmed** bus bookings so **`order_uuid`** aligns with completed transactions.

### DOI (IST) from `time_of_event`

**DOI** = **India calendar date of the booking event**, from **`time_of_event`** converted to IST (same convention as `rail_booking_meta` IST DOI).

```sql
CAST(time_of_event AT TIME ZONE 'Asia/Kolkata' AS date) AS doi_ist
```

### DOJ (IST) from `date_of_journey`

Apply the **same IST calendar-date pattern** to **`date_of_journey`** (UTC instant in storage) so **DOJ** is comparable to **DOI** on India wall-calendar days.

```sql
CAST(date_of_journey AT TIME ZONE 'Asia/Kolkata' AS date) AS doj_ist
```

If **`date_of_journey`** is **NULL**, **DOJ_IST** is undefined — exclude or bucket separately for `ap_days` (same discipline as rail journey instants).

### Advance purchase days (`ap_days`)

Define **`ap_days`** as the **calendar-day gap** between **DOI (IST)** and **DOJ (IST)**:

```sql
date_diff('day', doi_ist, doj_ist) AS ap_days
```

This matches **DOJ_IST − DOI_IST** in the sense of “**how many whole calendar days from booking date to journey date**” (Trino/Athena `date_diff` with unit **`day`**). Confirm sign and edge cases (same-day book & travel → `0`) with your metric owner if finance uses a different convention.

### Transaction count

```sql
COUNT(DISTINCT order_uuid) AS bus_transactions
```

Always compute **after** **M1–M5** (and any extra filters the question requires).

### Deduping when multiple rows share one `order_uuid`

The table is **event-grain**; you can still see **more than one row per `order_uuid`** even at **`event_type = 101`** (e.g. updates). Then:

- **`COUNT(DISTINCT order_uuid)`** still counts each cart **once** (good for **transaction counts**).
- For **DOI / DOJ / `ap_days`**, pick **one row per `order_uuid`** with an explicit rule (e.g. **`MIN(time_of_event)`** for DOI, **`MAX(date_of_journey)`** or **`MIN`** for DOJ — **align with bus analytics owners**) or aggregate in a subquery before `date_diff`.

## Event taxonomy (`event_class`, `event_type`)

### `event_class` (catalog)

| Code | Meaning |
|------|---------|
| **2** | **Item event** — “all are bus related events” (ticket-item stream in this table). |
| **3** | **Payment event** — catalog text associates **3** with payment-class events (payment facts may also exist in **`transaction.bus_payment_events`**; confirm cross-table usage with owners). |

For the **M4** slice, **`event_class = 2`** restricts to **bus item** events.

### `event_type` (catalog enumerated meanings)

| Code | Meaning |
|------|---------|
| **1** | **Create order** — `order_uuid` generated successfully at Neon. |
| **51** | **Tentative success** — order created; **awaiting payment** (≈7 minute window; if no payment, moves to **59**). |
| **52** | **Vendor tentative failure** — seat confirmation failed at **vendor**; not a redBus-side failure. |
| **59** | **Tentative expired** — tentative succeeded but **no payment** within the window. |
| **60** | *(Catalog returned an empty description for 60.)* |
| **101** | **Confirmed** — payment received; **TIN generated** at Neon (**only** event type where **TIN** is produced per catalog). |
| **102** | **Confirmation failure**. |
| **400** | **Item discarded** — manually discarded order that had been created successfully (not expired/failed). |
| **800** | **Update event** — any post-create update on the `order_uuid` (ratings, boarding/dropping changes before DOJ, traveller contact updates, etc.). |

For the **M5** slice, **`event_type = 101`** is **post-payment confirmation** with **TIN**.

### `status` (sample values from catalog)

`CREATED`, `TENTATIVE_SUCCESSFUL`, `CONFIRMED`, `CONFIRMATION_FAILURE`, `TENTATIVE_EXPIRED`, `VENDOR_TENTATIVE_FAILURE`, `TENTATIVE_BLOCK_FOR_OFFLINE`, `DISCARDED`, `CANCELLATION_SUCCESSFUL`, … (use distincts in SQL when logic depends on full set).

### `sales_channel` (partial catalog value map)

Catalog includes many literals; examples: `DROIDAPP` (Android mother app), `MOBILEWEB`, `RB:MOBILEWEB#iosapp`, **`RB:MOBILEWEB#droidapp`**, `REDRAIL#android`, `SNAPMINT_MOBWEB`, various `*_MOBWEB` partner shells, etc. **Always validate** literals for your region/product line.

### `country_code` (partial catalog value map)

Examples: **`IND`** (India), `SGP`, `MYS`, `IDN`, `PER`, `COL`, `VNM`, `KHM`, …

### `user_type` (catalog)

| Value | Meaning |
|-------|---------|
| `NEW` | First **bus** transaction for **`rb_user_id`** on redBus. |
| `RETURNING` / `returning` | User has **≥1 prior** bus transaction before this one. |
| `GUEST` / `guest` | Non–logged-in user. |

## Column definitions (from MCP catalog)

Types and descriptions follow **catalog** exports (typos like “hexedecimal”, “Landmark provided”, “Commision” are **verbatim** from source descriptions).

### Event identity & lifecycle

| Column | Type | Definition |
|--------|------|------------|
| `time_of_event` | timestamp | **UTC** time when the event was generated (**M1**). |
| `event_type` | int | Lifecycle state for the `order_uuid` / transaction — see **Event taxonomy**. |
| `event_class` | int | **2** = item (bus) event; **3** = payment-class per catalog dictionary. |
| `status` | string | **Ticket / order status** string (see sample values above). |
| `transaction_id` | string | **Unique id per ticket event transaction** (catalog). |
| `event_id` | string | Event identifier (catalog type metadata inconsistent—treat as string/id). |
| `tin` | string | **TIN** assigned; catalog: **present only for confirmed** events (`event_type = 101`). |
| `old_tin` | string | Prior TIN when applicable (catalog description empty). |
| `pnr` | string | **Operator PNR** — “unique code given by bo”. |
| `display_pnr` | string | Display-facing PNR (catalog description empty). |
| `vendor_pnr` | string | Vendor PNR (catalog description empty). |
| `seat_wise_pnr` | string | Seat-wise PNR payload (catalog: JSON logical type). |

### Order, item, journey keys

| Column | Type | Definition |
|--------|------|------------|
| `order_uuid` | string | **Cart UUID** containing the item (“card uuid” in catalog wording). |
| `item_uuid` | string | **Unique hexadecimal UUID** for an item / line. |
| `journey_uuid` | string | For **connecting** services: joins **A→B** and **B→C** legs. |
| `leg` | int | **Leg index** on a connecting itinerary (`0/1/2` in samples): first leg **A→B**, second **B→C**, etc. |
| `order_id` | string | Legacy **cart id** (numeric string); **deprecated** toward UUIDs. |
| `order_item_id` | string | Legacy **item id**; **deprecated** toward UUIDs. |
| `route_id` | int | **Route** identifier. |
| `service_id` | string | Distinguishes **multiple bus services** under one operator. |
| `is_journey` | boolean | **True** if **connecting** (multi-leg) service. |
| `has_layover` | boolean | **True** when itinerary includes a **layover** between legs. |

### Timestamps & journey clock

| Column | Type | Definition |
|--------|------|------------|
| `date_of_issue` | timestamp | **Purchase** timestamp (“Date when ticket was purchased”). |
| `confirmation_time` | timestamp | When **confirmation API** called; catalog notes this is **not** the RDS `DateOfIssue` field—currently aligned to **creationTime** semantics upstream. |
| `date_of_journey` | timestamp | **Journey start** instant (catalog: “journey start date”). |
| `user_selected_date` | string | User-selected journey date (string form). |
| `departure_time` | timestamp | Scheduled **departure**. |
| `departure_time_local` | timestamp | Local departure clock (catalog description empty). |
| `arrival_time` | timestamp | **Bus arrival** time. |
| `dropping_time` | timestamp | **Drop** time. |
| `primary_boarding_time` | timestamp | User **boarding** time. |
| `primary_boarding_time_local` | timestamp | **Bus start from its origin** — catalog: **not** the user’s boarding clock. |
| `primary_dropping_point_time` | timestamp | Primary drop time (catalog description empty). |
| `cancellation_reference_time` | timestamp | Reference instant for cancellation windows (catalog description empty). |
| `user_cancellation_reference_time` | timestamp | For **TPP** flows where cancellation may occur **after DOJ** (catalog). |
| `date_of_event` | string | Catalog type tags suggest timestamp lineage but column is **string**—treat cautiously until confirmed. |

### Geography, locations, boarding

| Column | Type | Definition |
|--------|------|------------|
| `country_code` | string | **ISO-like** market code (`IND`, …). |
| `business_unit` | string | **Business unit** where booking occurred (e.g. `CTU_IN`, `CLARO_CO`, …). |
| `source_location` | string | Source location **name**. |
| `source_location_id` | int | Source location id. |
| `src_location_id` | int | **Start location id** when user searches from BP/DP vs pure city (catalog). |
| `src_location_name` | string | **Name** for `src_location_id`. |
| `destination_location` | string | Destination **name**. |
| `destination_location_id` | int | Destination id. |
| `boarding_point` | string | Boarding point label. |
| `boarding_point_id` | int | Boarding point id. |
| `boarding_point_landmark` | string | Boarding **landmark** text. |
| `boarding_address` | string | Boarding **address** JSON (catalog logical type JSON). |
| `boarding_grid_point` | string | **Grid point** identifier for boarding. |
| `boarding_grid_point_id` | int | Numeric grid id for boarding. |
| `dropping_point` | string | Dropping point label. |
| `dropping_point_id` | int | Dropping point id. |
| `dropping_grid_point_id` | int | Dropping grid id. |
| `departure_land_mark` | string | Departure-side **landmark** (catalog spelling `land_mark`). |
| `boarding_point_contact_no` | string | **Operator** contact at boarding point (JSON logical type in catalog). |
| `pick_up_details` | string | Pickup details JSON (catalog). |
| `drop_off_details` | string | Drop-off details (catalog description empty). |
| `state` | string | **Customer address state** from customer info page (catalog wording: “Cust Info age”). |

### Channel, identity, device

| Column | Type | Definition |
|--------|------|------------|
| `sales_channel` | string | **Booking / client channel** literal (see partial enum above). |
| `app_version` | string | **App version** used to book. |
| `mri_session_id` | string | **Session id** for device/app; resets after ~**30 minutes** inactivity or cache clear (catalog). |
| `rb_user_id` | int | **redBus user id** when logged in. |
| `user_type` | string | **New / returning / guest** semantics — see table above. |
| `mobile` | string | Booking customer **mobile** (catalog: **hashed**, PI compliant). |
| `email_id` | string | Booking customer **email** (catalog: **hashed**, PI compliant). |
| `contact_no` | string | Contact number (catalog description empty). |
| `name` | string | **Booked user** display name. |
| `phone_block_key` | string | Blocking / bucketing key for phone (sparse catalog description). |
| `confirm_ip` | string | IP at confirmation (catalog description empty). |
| `nationality` | string | Purchaser nationality (catalog description empty). |

### Traveller arrays (PII)

| Column | Type | Definition |
|--------|------|------------|
| `travellers_name` | array of string | Passenger names from customer info page. |
| `travellers_gender` | array of string | Passenger genders. |
| `travellers_age` | array of int | Passenger ages. |
| `travellers_date_of_birth` | array of string | DOB strings per passenger. |
| `travellers_id_proof` | array of string | ID proof values. |
| `travellers_id_proof_type` | array of string | ID proof **types** (passport, DNI, …). |
| `travellers_citizenof` | array of string | Citizenship per passenger. |
| `traveller_country` | string | Catalog text says “Array…” but type is **string**—verify real payload with `typeof` / sample queries. |
| `mpax_attributes` | string | **Serialized attribute bundle** collected from purchaser (email, phone, name, gender, age, optional GST fields, etc.). |

### Operator, bus, seat, inventory

| Column | Type | Definition |
|--------|------|------------|
| `operator_id` | int | **Operator / service provider id**. |
| `vendor_id` | string | Vendor id (catalog description empty). |
| `service_provider_name` | string | **Operator name**. |
| `service_name` | string | Service name (catalog description empty). |
| `bus_type_id` | int | **Bus category** id (MULTI-AXLE, SLEEPER, … per catalog). |
| `bus_type` | string | Bus type label (catalog description empty). |
| `is_ac` | boolean | **AC** bus flag. |
| `is_sleeper` | boolean | **Sleeper** vs seater. |
| `is_rzone_booking` | boolean | R-Zone booking flag (catalog description empty). |
| `is_city_express` | boolean | **City Express** product indicator. |
| `operator_feature` | string | Operator feature JSON (catalog description empty). |
| `amenities` | array of int | **Amenity id** list. |
| `seat_name` | array of string | **Seat identifiers** booked. |
| `seat_type` | array of string | Seat **types** booked. |
| `seat_price` | array of int | **Per-seat** price components. |
| `seat_count` | int | **Seat count** for the TIN / item. |
| `seat_layout_image` | string | Seat layout **image** reference. |
| `no_seat_layout` | string | Whether booking has **no layout** (catalog logical type boolean but storage string with `true`/`false` samples). |
| `so_dist_seat` | string | Social-distancing seat flag / encoding (catalog description empty). |

### Money, tax, offers

| Column | Type | Definition |
|--------|------|------------|
| `ticket_fare` | double | **Pre-discount** transaction amount — **not** necessarily cash paid (catalog). |
| `base_fare` | double | **Base fare** component. |
| `discount` | double | Discount **value**. |
| `service_tax` | double | **Service tax** component. |
| `levies_charges` | double | Levies (catalog description empty). |
| `toll_fee` | double | Toll component (catalog description empty). |
| `concession` | double | Concession amount (catalog description empty). |
| `transaction_charge` | double | **Operator payout** component (“amount to be given to operators”). |
| `transaction_charge_true_value` | double | Alternate / true transaction charge (catalog description empty). |
| `commission` | double | **Neon commission** (“Commision neon charges” in catalog). |
| `amount_available` | double | **Reschedule / rebook** wallet of already-paid value reusable downstream. |
| `currency` | string | Transaction **currency** (`INR`, `SGD`, …). |
| `selected_payment_currency` | string | User **payment currency** selection. |
| `purchase_item_currency` | string | Currency **operator** expects. |
| `currency_conversion` | string | FX / conversion JSON (catalog). |
| `offer_split` | string | Offer attribution split (redBus vs BO, etc.). |
| `op_offer_value` | string | Operator offer value (catalog logical type number). |
| `deal_share_id` | string | Deal share linkage (catalog description empty). |
| `is_bpg_offer` | boolean | Best-price guarantee style offer flag (catalog description empty). |
| `is_bpg_rb` | boolean | BPG RB flag (catalog description empty). |
| `is_return_offer` | int | Return-offer indicator (catalog tags boolean; storage int with `0/1/2`). |
| `is_earned_scratch_card` | boolean | Scratch-card promo earned flag (catalog description empty). |
| `total_child_fare_disc` | double | **Total child fare discount** on order. |
| `vendor_total_child_fare_disc` | double | **Vendor-funded** child fare discount. |
| `child_fare_disc_src` | int | **0** none · **1** RPW · **2** GDS (catalog). |

### Policies, flex, connectivity

| Column | Type | Definition |
|--------|------|------------|
| `cancellation_policy` | string | **Cancellation %** rules by time window. |
| `tcp_cancellation_policy` | string | TCP cancellation policy blob (catalog description empty). |
| `service_time_for_cancellation` | string | Service time text driving cancellation (catalog description empty). |
| `reschedule_policy` | string | **Reschedule** policy text. |
| `is_reschedulable` | boolean | Ticket can be rescheduled. |
| `is_rescheduled` | boolean | Already rescheduled flag (catalog description empty). |
| `is_flexible_booking` | boolean | Flexible fare/terms flag (catalog description empty). |
| `is_flexi_op` | boolean | Operator flexi product flag (catalog description empty). |
| `is_round_trip` | boolean | **Round trip** indicator (catalog spelling “roun trip”). |
| `is_return_trip` | boolean | **Contains return** leg indicator. |

### Add-ons, wallet, misc flags

| Column | Type | Definition |
|--------|------|------------|
| `addons` | string | JSON list of **add-ons** (insurance, BCP, etc.—catalog long description). |
| `is_addon_selected` | boolean | User picked a redBus add-on. |
| `is_wallet_active` | boolean | Wallet active at booking. |
| `is_gst_in_selected` | boolean | User selected **GSTIN** for business booking. |
| `is_aggregator` | int | Aggregator role indicator (`0–3`, catalog: “whether the bo is aggregator or we are the aggregaator”). |
| `is_covid_guidelines_checked` | boolean | COVID guideline acknowledgement flag. |

### Ingest & Kafka lineage

| Column | Type | Definition |
|--------|------|------------|
| `kafka_timestamp` | bigint | Kafka event time (bigint; catalog logical timestamp tag). |
| `kafka_partition` | int | Kafka partition id (`1–4` in catalog samples). |

## Measures vs dimensions

- **Rail / minimal bus slice:** **`COUNT(DISTINCT order_uuid)`** for **transactions** (with **M1–M5**); **DOI_IST** / **DOJ_IST** / **`ap_days`** — see **Rail cross-product use case**.
- **Dimensions:** `country_code`, `business_unit`, `sales_channel`, `event_type`, `status`, `route_id`, `operator_id`, IST date/hour from `time_of_event`, `user_type`, booleans for product shape (AC, sleeper, connecting, …).
- **Additive money:** fare / tax / charge fields are **not automatically additive across rows** because **multiple events** exist per `order_uuid` / `item_uuid`; aggregate only at a grain validated by analytics/finance (often **dedupe to confirmation** or use payment tables for cash).
- **TIN / seat counts:** `tin` and `seat_count` are meaningful mainly on **`event_type = 101`** per catalog.

## Joins from this table

| Direction | Other table | Keys | Notes |
|-----------|-------------|------|-------|
| Outbound | `transaction.bus_payment_events` | TBC on `order_uuid` / `item_uuid` / payment id | Payment lifecycle may be **`event_class = 3`**; confirm keys. |
| Outbound | `transaction.bus_cancellation_events` | TBC | Post-confirm cancels. |
| Outbound | `transaction.bus_refund_events` | TBC | Monetary reversals. |

## Pitfalls

- **Multi-event grain:** naive `SUM(ticket_fare)` without dedupe **over-counts** funnel transitions.
- **`ticket_fare` vs paid amount:** catalog explicitly says ticket fare is **not** “amount customer paid”—use payment facts for net cash when required.
- **IST vs UTC:** align reporting to **`time_of_event` → IST**; do not mix `date_of_issue` / `date_of_journey` without owner rules.
- **Channel literals:** always **`DISTINCT sales_channel`** check when rolling out new filters.
- **Schema drift:** MCP search may omit columns; verify critical fields against Glue before production SQL.

# Table: `mum_datalake.rails_user_interaction.traveller_page_details`

> **Owner baseline:** **`__time`** is the **only** canonical **event / reporting timestamp** (**UTC**); **always** convert to IST for India calendar or wall-clock reporting (`GLOBAL_FILTERS.md`). **Mandatory bounded filter on `__time` (UTC)**. **PK / join rules**, **SG / FC / LB** fields, and the **`rail_channel` `CASE`** on **`channel` + `business_unit` + `os`** (same as **`search_details`**) are owner-confirmed. **Other columns** remain **unverified**—if a use case needs them for filters, joins, or metric logic beyond the documented patterns, the **agent must ask the user for clarification**.  
> **Naming:** **`traveller_page_details`** (double **l**), schema **`rails_user_interaction`** (with **s**).

## Summary

| Field | Value |
|-------|--------|
| **Catalog table** | `mum_datalake.rails_user_interaction.traveller_page_details` |
| **Catalog kind** | **Iceberg** (`Glue` storage), per MCP table search. |
| **Purpose** | **Traveller (passenger) page** telemetry in the rail booking funnel: journey context (stations, train, **`doj`**, class, quota, fare-related fields), **Seat Guarantee**, **free cancellation**, and **lower berth** messaging where applicable—see **`is_sg_shown`**, **`is_fc_shown`**, and score columns below. |
| **Grain** | **One row per MRI ingested interaction record** at **`mri_uuid`** (MRI row identifier for this table). |
| **Primary key** | **`mri_uuid`** — **unique within this table only**; see **Joins**. |
| **Reporting & event timestamp** | **`__time` only** — **UTC.** Use **`__time`** for **all** time-based reporting, trends, and IST rollups: **bound it in UTC** in `WHERE`, then **always** convert to IST in `SELECT` / `GROUP BY` for Indian business time (`context/GLOBAL_FILTERS.md`). **Do not** substitute **`kafka_timestamp`**, **`mri_sys_log_timestamp`**, **`request_timestamp`**, **`response_timestamp`**, **`departure_time`**, **`arrival_time`**, or **`doj`** as the primary event clock unless the user explicitly confirms after you ask. |
| **Cross-table join keys** | Prefer **`mri_session_id`**, **`mri_client_id`**, and/or **`rb_user_id`** with other **`mum_datalake.rails_user_interaction.*`** facts **per use case** (possibly plus **`__time`** windows). **Do not join this table to other tables on `mri_uuid`**—that id is **not shared** across `rails_user_interaction` tables. |
| **Partition columns** | **Unverified / optional** — not required for baseline queries if **`__time`** is bounded; confirm in Glue only if cost tuning needs it. |
| **Distribution keys (catalog)** | **Unverified** in MCP — ignore unless **`DESCRIBE`** / owners supply detail. |

## Catalog coverage gap (read before trusting column lists)

`dataplatformCatalogColumns` returns a **limited, similarity-ranked** column set per query. The **column catalog** below merges MCP searches and may still **omit** columns. Before production SQL, run:

`DESCRIBE mum_datalake.rails_user_interaction.traveller_page_details`

and reconcile this file.

## Time zone & reporting (`__time`)

**Rule:** **`__time`** is the **single** authoritative timestamp for **filtering, reporting, and IST conversion** on this table (**UTC**).

1. **Filter** with **finite UTC bounds** on **`__time`** only (see Mandatory filters). Do not swap in other time columns for pruning without **user clarification**.
2. **IST reporting** — for any **Indian wall-clock or calendar aggregation**, derive from **`__time`** only; follow **`context/GLOBAL_FILTERS.md`**:

```sql
CAST(__time AT TIME ZONE 'Asia/Kolkata' AS TIMESTAMP) AS __time_ist
```

3. **Other date/time columns** (**`doj`**, **`departure_time`**, **`arrival_time`**, **`kafka_timestamp`**, ingest fields, bigint epoch columns, …) — **unverified** for time semantics. **Agent:** if the question depends on them for **time logic**, **ask the user** before using them in SQL.

## Derived channel (for analysis & joins)

Raw **`channel`**, **`os`**, and **`business_unit`** match the **`search_details`** instrumentation shape. Use the **same canonical `CASE`** as in **`mum_datalake.rails_user_interaction.search_details.md`** (Derived channel section) whenever you need **RB_ANDROID / RR_IOS / …** vocabulary—for example **`JOIN`** to **`mum_datalake.rails_user_interaction.rail_booking_meta`** **`ON`** this derived **`rail_channel` = `rail_booking_meta.channel`**.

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
END AS rail_channel  -- join to rail_booking_meta.channel on this alias
```

Copy is **identical** to **`mum_datalake.rails_user_interaction.search_details.md`** (Derived channel). Prefer **`AS rail_channel`** so the output does not shadow the base **`channel`** column.

## Owner-verified product fields (SG / FC / LB)

| Column | Definition |
|--------|------------|
| **`is_sg_shown`** | **`true`** if **Seat Guarantee** was **shown** on the traveller page. |
| **`is_fc_shown`** | **`true`** if **free cancellation** was **shown** on the traveller page. |
| **`sg_premium_percentage`** | **% of base fare** presented as **Seat Guarantee** premium (not raw currency). |
| **`sg_confirmation_probability`** | Waitlist **confirmation probability** from the **data science model**; **not** shown to the user. |
| **`lb_prediction_percentage`** | **Lower berth** likelihood **shown** to the user (backend DS). **`NULL`** ⇒ lower berth messaging **not** shown. |

## Other columns (**unverified — ask user if needed**)

| Topic | Agent rule |
|-------|------------|
| **`event_type`**, **`event_src`**, **`communication_type`**, most journey / fare / diagnostic columns | **Unverified.** If the use case needs them for `WHERE`, joins, or interpretation, **ask the user** for definitions or allowed values. Do **not** reuse **`search_details`** `event_type` defaults here without explicit user say-so. |

## Mandatory filters

| ID | Predicate (SQL) | Reason |
|----|-------------------|--------|
| **M1** | **Bounded `__time` in UTC**, e.g. `__time >= TIMESTAMP '…' AND __time < TIMESTAMP '…'` (literals interpreted as **UTC**) | **Required** for Iceberg pruning and bounded scans on every query unless the user explicitly waives with rationale. |

**IST reporting:** keep **`WHERE`** predicates on **`__time` in UTC**; compute IST-only columns in **`SELECT` / outer **`GROUP BY`** per **`GLOBAL_FILTERS.md`** (do not replace **`__time` UTC bounds** with IST-only filters for pruning unless you knowingly rewrite equivalently).

_Additional predicates (`event_type`, channel subset, etc.) remain **use-case dependent** unless owners add mandatory rows._

## Column catalog (from MCP — incomplete; mostly **unverified**)

Reference only. **Verified usage:** **`__time`** (UTC + IST convert); **PK / join keys**; **`rail_channel`** from the **`CASE`** on **`channel`**, **`business_unit`**, **`os`**; **SG / FC / LB** fields above. **For any other column or non-standard use of raw `channel`, ask the user before relying on it.** _MCP types—confirm in Athena if used._

### Identity & session

| Column | Type (MCP) | Definition |
|--------|------------|------------|
| **`mri_uuid`** | string | **Primary key** for this table. **Never join to other `rails_user_interaction` tables on `mri_uuid`.** |
| **`mri_session_id`** | string | **Join correlator** (with **`mri_client_id`** / **`rb_user_id`** as needed)—see Joins. |
| **`mri_client_id`** | string | **Join correlator.** |
| **`rb_user_id`** | bigint | **Join correlator** when present. |
| **`user_type`** | string | **Unverified** — **ask user** if filtering or interpreting. |
| **`is_new_user_rail`** | boolean | **Unverified** — **ask user** before use. |

### Channel & ingest metadata

| Column | Type (MCP) | Note |
|--------|------------|------------|
| **`channel`** | string | With **`os`** + **`business_unit`**, use **Derived channel** **`CASE`** → **`rail_channel`** (matches **`search_details`**, joinable to **`rail_booking_meta.channel`**). |
| **`os`** | string | Same as **`channel`** (triple drives **`rail_channel`**). |
| **`business_unit`** | string | Same as **`channel`**. |
| **`event_type`** | string | **Unverified** — **ask user** for enum / filter rules. |
| **`event_src`** | string | **Unverified**. |
| **`communication_type`** | string | **Unverified**. |
| **`mri_sys_location`** | string | **Unverified**. |
| **`kafka_partition`** | int | **Unverified** (ingest metadata). |
| **`kafka_timestamp`** | timestamp | **Unverified** for business event time — **do not** replace **`__time`** without **user clarification**. |

### Timestamps

| Column | Type (MCP) | Note |
|--------|------------|------------|
| **`__time`** | timestamp | **Canonical: mandatory UTC filter + sole source for reporting time + IST conversion.** |
| **`mri_sys_log_timestamp`** | timestamp | **Unverified** — **ask user** before filtering or interpreting. |
| **`request_timestamp`** | bigint | **Unverified** — **ask user** (units, TZ, meaning) before use. |
| **`response_timestamp`** | bigint | **Unverified** — **ask user** before use. |

### Request / diagnostics (**unverified — ask user if used**)

| Column | Type (MCP) | Note |
|--------|------------|------------|
| **`request_url`** | string | **Unverified** — may be sensitive; **ask user** before selecting. |
| **`err_code`** | string | **Unverified** — **ask user** for meanings. |

### Journey / inventory context (**unverified — ask user if used**)

| Column | Type (MCP) | Note |
|--------|------------|------|
| **`train_number`** | int | **Unverified** semantics. |
| **`from_station_code`** | string | **Unverified** semantics. |
| **`to_station_code`** | string | **Unverified** semantics. |
| **`src_code`** | string | **Unverified** semantics. |
| **`dest_code`** | string | **Unverified** semantics. |
| **`doj`** | date | Journey date context — **not** the reporting clock; **`__time`** for time. **Ask user** if analysis depends on **`doj`**. |
| **`departure_time`** | string | **Unverified** — **ask user**. |
| **`arrival_time`** | string | **Unverified** — **ask user**. |
| **`class_name`** | string | **Unverified** — **ask user**. |
| **`quota`** | string | **Unverified** — **ask user**. |
| **`total_fare`** | float | **Unverified** for additivity / definition — **ask user** before revenue-style metrics. |
| **`availability_status`** | string | **Unverified** — **ask user**. |
| **`avalability_number`** | int | **Unverified** (catalog typo **avalability**) — **ask user**. |

### UX flags & scores (owner-verified — same as section above)

| Column | Type (MCP) | Definition |
|--------|------------|------------|
| **`is_sg_shown`** | boolean | Seat Guarantee **shown** on traveller page. |
| **`is_fc_shown`** | boolean | Free cancellation **shown** on traveller page. |
| **`sg_premium_percentage`** | double | **% of base fare** as SG premium. |
| **`sg_confirmation_probability`** | double | WL confirmation model; **not** user-visible. |
| **`lb_prediction_percentage`** | double | Lower berth **shown** to user; **`NULL`** ⇒ not shown. |

## Measures vs dimensions

- **Time dimension for reporting:** **`__time`** → IST as above; **no other default**.
- **Fare / revenue / inventory columns:** **unverified** for additivity and grain—**ask the user** before `SUM` or headline metrics on **`total_fare`**, availability fields, etc.
- **Owner-verified model fields:** summarize **`sg_*` / `lb_prediction_percentage`** appropriately (not careless `SUM` on percentages); see definitions above.
- **Safe join dimensions (owner):** **`mri_session_id`**, **`mri_client_id`**, **`rb_user_id`**, derived **`rail_channel`** (from **`channel` + `business_unit` + `os`**). Other dimensions (**`doj`**, **`event_type`**, stations, …)—**ask user** if the analysis depends on them.

## Joins

Join to other **`mum_datalake.rails_user_interaction.*`** Iceberg interaction tables **`on use case`** using **`mri_session_id`**, **`mri_client_id`**, and/or **`rb_user_id`** (plus any predicates the question requires)—see **`context/JOIN_REGISTRY.md`**.

**Funnel step attribution (optional):** When the use case needs **which SRP / traveller / payment page** preceded a downstream action, use **session timestamp windows** (`LEAD(__time)` per `mri_session_id`, **6h** tail on last row)—**not** a default for every join. Covers adjacent hops (SRP→traveller, traveller→payment, traveller→**booking**) and **non-adjacent** hops (booking→SRP, payment→SRP). For **bookings**, join downstream **`rail_booking_meta`** (preferred), not **`rail_ticket_events`**, unless raw ticket fields are required. Full patterns: **`context/RAIL_FUNNEL_TIMESTAMP_ATTRIBUTION.md`**.

Join to **`mum_datalake.rails_user_interaction.rail_booking_meta`** **`ON`** **`rail_channel`** (from the **`CASE`** above, same as **`search_details`**) **`=`** **`rail_booking_meta.channel`**, plus any session / user / time predicates the question requires (**expect variable cardinality** unless you constrain grain). Completed orders: **`order_uuid`** when linking to booking facts.

| Rule | Detail |
|------|--------|
| **Do join** | Shared session / device / account keys above (plus predicates as needed). |
| **Funnel (if applicable)** | Half-open **`(anchor_time, next_anchor_time)`** on **`mri_session_id`** per **`RAIL_FUNNEL_TIMESTAMP_ATTRIBUTION.md`**. |
| **Do not join across tables on** | **`mri_uuid`** — unique **per table** only; identifiers are **not** portable cross-table join keys. |
| **Do not assume** | Timestamp windows are **mandatory** — use only when the question requires funnel attribution. |

**Optional later:** full **`DESCRIBE`**, partition list, and per-column definitions—only needed if analytics start depending on **unverified** fields; until then **ask the user** when those fields appear in a request.

See **`context/JOIN_REGISTRY.md`** for join registry rows.

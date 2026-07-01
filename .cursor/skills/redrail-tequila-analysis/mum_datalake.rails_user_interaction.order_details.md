# Table: `mum_datalake.rails_user_interaction.order_details`

> **DRAFT — pending your review.** **Product** semantics (payment page, **`order_uuid`**, joins) are owner-led. **Column names and types below include a DataPlatform MCP catalog merge** (semantic column search; samples of enum values where the catalog returned them). **Still run** `DESCRIBE mum_datalake.rails_user_interaction.order_details` **in Athena/Glue for authoritative types**, hidden columns, and partition keys—MCP can **omit** columns and under-sample **`event_type`** / enum domains.

## Product context

In the RedRail funnel, **`order_details`** holds MRI events from the **`order_details` UI step** — this is **the payment page** (checkout / pay). That is **product naming**, not a Glue catalog tier: the physical table still lives under **`mum_datalake.rails_user_interaction`** like **`search_details`**.

## Catalog path & discovery (same as `search_details`)

- **Fully qualified table:** **`mum_datalake.rails_user_interaction.order_details`** — same **`mum_datalake`** catalog and **`rails_user_interaction`** schema as **`mum_datalake.rails_user_interaction.search_details`**.
- **MCP / catalog search (`dataplatformCatalogTables` / `dataplatformCatalogColumns`):** use **`order_details`**, **`rails_user_interaction`,** and/or **`mum_datalake.rails_user_interaction.order_details`** (mirror how you locate **`search_details`**). Glue has **no** object named **`mum_datalake payment`** — avoid treating **`payment`** like a schema or database keyword in lookups; **`payment`** is still fine **in prose** when describing what the page is.

## DataPlatform MCP snapshot (table record)

From **`dataplatformCatalogTables`** (**`search_query`:** e.g. **`order_details rails_user_interaction mum_datalake`**):

| Field | Value |
|-------|--------|
| **Full name (catalog)** | `rails_user_interaction.order_details` |
| **Qualified for SQL** | **`mum_datalake.rails_user_interaction.order_details`** |
| **Table type** | **Iceberg** |
| **Storage** | **Glue** |
| **Description** | *(empty in catalog)* |
| **Primary / sort / distribution keys** | *(empty in catalog record)* |

## Summary

| Field | Value |
|-------|--------|
| **Catalog table** | `mum_datalake.rails_user_interaction.order_details` |
| **Catalog kind** | **Iceberg** / **Glue** — **confirmed** via MCP table search. |
| **Purpose** | **Payment-page** telemetry (same step as **`order_details` in-product**): **`rails_user_interaction`** MRI rows for actions while the user is paying (offer applied, wallet used, retries, gateway interactions, etc.—exact payloads from catalog). |
| **Business entity: `order_uuid`** | When the user hits the **payment page**, an **order** is created. **`order_uuid`** identifies that **checkout order**. **One logical order** ⇒ **one `order_uuid`** (**many table rows** per `order_uuid`). |
| **Storage grain** | **One row per recorded action / event** on the **payment** step — **many rows per `order_uuid`** (e.g. offer applied vs wallet debit as separate emissions). |
| **Row key (MRI)** | **`mri_uuid`** — assumed **unique per ingested row** on **this table only** (same pattern as other `rails_user_interaction` MRI facts); **do not** use **`mri_uuid`** to join across sibling interaction tables. |
| **Mandatory time column** | **`__time`** — **UTC.** Bound **`__time`** on every query. For IST calendar / wall-clock reporting, **always** convert **`__time`** before day / week / month aggregation (`GLOBAL_FILTERS.md`). |
| **`rail_booking_meta` link** | When the booking **completes successfully**, the **same `order_uuid`** appears **`mum_datalake.rails_user_interaction.rail_booking_meta`** (PK **`order_uuid`**). Use **`order_uuid`** as the join key for **completed** orders; **`order_details`** without **`rail_booking_meta`** may be abandoned or in-progress — confirm lifecycle with MRI. |

## Time zone & reporting (`__time`)

Use **`__time` only** as the authoritative **UTC** clock for pruning and reporting trends on this table (same Athena pattern as **`search_details`** / **`traveller_page_details`**):

```sql
CAST(__time AT TIME ZONE 'Asia/Kolkata' AS TIMESTAMP) AS __time_ist
```

- **`WHERE`:** bounded **`__time`** in **UTC**.
- **`SELECT` / `GROUP BY`:** IST dimensions from **`__time`** when the stakeholder asks for India day / week / month.

Other timestamp columns (**if present**): treat as **draft / verify** via `DESCRIBE` before using for time logic.

## Grain, counting, and fan-out

| Question | Guidance |
|----------|------------|
| **Count interaction rows** | Count **rows** (or distinct **`mri_uuid`**) with clear filters — expect **multiple** per **`order_uuid`**. |
| **Count distinct orders touched (payment session)** | **`COUNT(DISTINCT order_uuid)`** (within bounded **`__time`** and filters). |
| **Join to `rail_booking_meta`** **`ON`** **`order_uuid`** | **Interaction side is `order_details`; summary side is 1 booking row.** De-duplicate **`order_details`** to order grain first if you must avoid **fan-out** of booking facts (sums, dimensional attributes duplicated per interaction row). |
| **Abandoned / failed checkout** | Orders may exist in **`order_details`** without a row **`rail_booking_meta`** — **confirm** abandonment semantics with MRI. |

## Derived `rail_channel` (MCP: columns present)

Catalog search returns **`channel`**, **`business_unit`**, and **`os`**. Use this canonical **`CASE`** (same as **`search_details`** / **`traveller_page_details`**) and **`JOIN`** **`rail_booking_meta.channel`** **`ON`** **`rail_channel`** = **`rail_booking_meta.channel`** when needed.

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

**Observed raw `channel` samples (MCP, not exhaustive):** `MOBILE_APP`, `MOBILE_WEB`, `WEB_DIRECT` · also map **`SNAPMINT_MOBWEB`** → **`SNAPMINT_MOBILEWEB`**. **`os`:** `Android`, `iOS` for app rows · **`business_unit`:** `RAILS`, `REDRAIL`.

## Joins

| Goal | Keys | Cardinality notes |
|------|------|-------------------|
| **Completed booking facts** | **`order_uuid`** = **`rail_booking_meta.order_uuid`** | **`order_details` many rows ⇄ booking one row:** aggregate interactions first or aggregate booking once if you intentionally explode |
| **Other `rails_user_interaction.*` facts** | **`mri_session_id`**, **`mri_client_id`**, **`rb_user_id`** (**pick per analysis**) | Variable; siblings do **not** share **`mri_uuid`** |
| **Funnel (optional)** | Traveller→**payment** (this table), payment→**booking** (`rail_booking_meta` via **`order_uuid`** or time window), **payment→SRP**, etc. | Session **`LEAD(__time)`** windows + **6h** tail — **only when** the use case needs step attribution. Booking downstream: prefer **`rail_booking_meta`**, not **`rail_ticket_events`**. See **`context/RAIL_FUNNEL_TIMESTAMP_ATTRIBUTION.md`**. |

See **`context/JOIN_REGISTRY.md`**.

## Mandatory filters

| ID | Predicate (SQL) | Reason |
|----|-------------------|--------|
| **M1** | **Bounded `__time`** in UTC, e.g. `__time >= TIMESTAMP '…' AND __time < TIMESTAMP '…'` | **Required** pruning / bounded scan unless the user waives with rationale. |

_No other mandatory filters documented until owners add defaults (e.g. default **`event_type`** if product standardises it)._

## Column catalog (merged from DataPlatform MCP — **incomplete**)

`dataplatformCatalogColumns` returns **top semantic matches per query**, not a full `DESCRIBE`. The list below **unions many searches**; **`DESCRIBE` is still authoritative** for completeness. **Physical spellings** **`availablity_*`** and **`total_deductable`** are **as in the catalog** (likely typos vs English “availability” / “deductible”).

### Identity, session, MRI

| Column | Type (MCP) | Notes |
|--------|------------|--------|
| **`mri_uuid`** | string | Per-row MRI id; **not** a cross-table join key. |
| **`order_uuid`** | string | Checkout order on the payment page; **`JOIN`** **`rail_booking_meta`** when completed. |
| **`mri_session_id`** | string | Join to other **`rails_user_interaction`** tables per use case. |
| **`mri_client_id`** | string | Device id; join correlator. |
| **`rb_user_id`** | bigint | Account id when present (**MCP spelling**). |
| **`user_type`** | string | Sample values: **`NEW`**, **`GUEST`**, **`RETURNING`**. |
| **`is_new_user_rail`** | boolean | Align with **`search_details`** semantics if reused. |

### Time, request, ingestion

| Column | Type (MCP) | Notes |
|--------|------------|--------|
| **`__time`** | timestamp | **Mandatory UTC** filter + IST reporting clock. |
| **`request_timestamp`** | bigint | Epoch-style; confirm unit (ms vs s) before arithmetic. |
| **`response_timestamp`** | bigint | Same caution. |
| **`mri_sys_log_timestamp`** | bigint | **bigint in MCP** (not `timestamp`); confirm usage vs **`__time`**. |
| **`request_url`** | string | Sample: OrderInfo API URL — may be sensitive / PII-adjacent. |
| **`app_code`** | bigint | App/build discriminator — confirm with MRI. |
| **`kafka_timestamp`** | timestamp | Ingest telemetry. |
| **`kafka_partition`** | int | Samples: **`0`**, **`1`**, **`2`**. |
| **`kafka_offset`** | bigint | Ingest offset. |
| **`kafka_topic`** | string | Sample: **`rails-mri`**. |
| **`event_src`** | string | Sample: **`LOCO`**. |
| **`communication_type`** | string | Sample: **`API Events`**. |
| **`mri_sys_location`** | string | Sample: **`MUM`**. |

### Channel & product (**→ `rail_channel`**)

| Column | Type (MCP) | Notes |
|--------|------------|--------|
| **`channel`** | string | See **Derived `rail_channel`** (samples above). |
| **`os`** | string | Typically **`Android`** / **`iOS`** for app; **`CASE`** still handles web. |
| **`business_unit`** | string | **`RAILS`** / **`REDRAIL`**. |

### Instrumentation & outcome

| Column | Type (MCP) | Notes |
|--------|------------|--------|
| **`event_type`** | string | Catalog sample **`ORDER_GET_ORDER`** only — **there may be more values** at full volume; use `DISTINCT` with bounded **`__time`**. |
| **`status`** | boolean | Interpretation **TBD** (success vs error flag vs API OK — confirm). |

### Geography & device

| Column | Type (MCP) | Notes |
|--------|------------|--------|
| **`country`** | string | Sample: **`IND`**. |
| **`client_ip`** | string | Sensitive; handle per policy. |
| **`currency`** | string | Samples: **`INR`**, **`UNKNOWN`**. |

### Journey / inventory context on the basket (as serialized in OrderInfo payload)

| Column | Type (MCP) | Notes |
|--------|------------|--------|
| **`doj`** | string | **String** type in MCP (parse/cast cautiously vs `DATE`). |
| **`class_name`** | string | Travel class label. |
| **`quota`** | string | Quota / bucket. |
| **`availablity_number`** | int | Catalog spelling **`availablity_*`**. |
| **`availablity_status`** | string | Same typo prefix. |

### Money: fare, addons, payable, wallet, offers

| Column | Type (MCP) | Notes |
|--------|------------|--------|
| **`base_fare`** | double | Not necessarily additive across multiple rows **`order_uuid`**. |
| **`sg_addon_premium`** | double | Seat-guarantee-style addon line in payload — confirm definition. |
| **`fc_addon_premium`** | double | Free-cancellation-style addon premium — confirm. |
| **`total_payable`** | double | **Grain-sensitive** **`SUM`**. |
| **`total_deductable`** | double | Catalog spelling (**deductable**); confirm meaning vs discounts + wallet. |
| **`wallet_core`** | double | Balance / bucket component — confirm. |
| **`wallet_offer`** | double | Confirm vs **`wallet_offer_usable`**. |
| **`wallet_offer_usable`** | double | |
| **`wallet_max_usable`** | string | Samples **`20`**, **`40`** (numeric text). |
| **`total_wallet_balance`** | double | |
| **`total_wallet_used`** | double | |
| **`wallet_message`** | string | UX / API message text. |
| **`offer_category`** | string | |
| **`offer_code`** | string | |
| **`offer_code_type`** | string | Samples include **`INVALID`**, **`OFFERCODE`**, **`DISCOUNT_CASHBACK_OFFER`**. |
| **`offer_value`** | double | |

### Offer / API response diagnostics (strings)

| Column | Type (MCP) | Notes |
|--------|------------|--------|
| **`offer_response`** | string | Samples: **`SUCCESS`**, **`FAILURE`**. |
| **`offer_status_code`** | string | Sample **`200`**. |
| **`offer_message`** | string | |
| **`err_code`** | string | Example sample **`700.15`**. |
| **`err_msg`** | string | Example **`Invalid Response`**. |
| **`err_detailed_msg`** | string | Example transactional error text — treat as verbose diagnostic. |

## Measures vs dimensions (**draft caution**)

- **Row-level sums** on **`total_payable`**, **`base_fare`**, wallet and offer **`double`** columns can **double-count** across **`order_uuid`** — pin **grain** (per **`mri_uuid`** row vs per order vs per distinct event) **before** `SUM`.
- **Dimensions:** IST date from **`__time`**, **`order_uuid`**, **`rail_channel`**, session/device/user IDs, **`event_type`** (once enum is validated).

## Owner checklist (after you approve this draft)

- [ ] **`DESCRIBE`** — reconcile **every** column and type vs this file; append any **missing from MCP**.  
- [ ] **`event_type`** — full enum plus whether **defaults** (`ORDER_GET_ORDER` only vs multi-type) mandate an extra mandatory filter.  
- [ ] **Semantics** — document **`status`**, **`total_deductable`**, **`wallet_*`**, **`offer_*`**, **`sg_addon_premium` / `fc_addon_premium`** for analysts.  
- [ ] **`doj`** — canonical parsing ( **`date(cast(...))`** vs cleanse).  
- [ ] **`mri_sys_log_timestamp`** / **`request_timestamp`** — units and when to prefer over **`__time`** (prefer **never** unless owner signs).  
- [ ] Partition keys (if any) for cost tuning.  

When finalized, mirror any new join rows already stubbed in **`JOIN_REGISTRY.md`**.

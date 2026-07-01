# Table: `mum_datalake.user_interaction.search_details`

> **DRAFT — keep and extend as needed.** You can update this file whenever an analysis requires new filters, columns, or joins. **Bus (redBus) user search** — **not** RedRail. Do **not** confuse this object with **`mum_datalake.rails_user_interaction.search_details`** (rail search; separate doc). Column notes merge **DataPlatform MCP** rows where **`table_full_name` = `user_interaction.search_details`**; semantic search can omit columns — confirm with **`DESCRIBE mum_datalake.user_interaction.search_details`** before production SQL.

## Summary

| Field | Value |
|-------|--------|
| **Document status** | **Draft** — edit this file as needed per analysis; re-validate against Glue/owners when scope changes. |
| **Catalog table** | **`mum_datalake.user_interaction.search_details`** (SQL may use **`user_interaction.search_details`** if your session omits the catalog prefix). |
| **Purpose (catalog)** | **Individual user search interactions**: event type, device, geography, interaction timestamp, and related search context (bus product). |
| **Grain** | **One row per bus search interaction** (per MRI row / **`mri_uuid`** at ingest grain — confirm duplicate behaviour with owners if APIs emit retries). |
| **Row key (MRI)** | **`mri_uuid`** — unique id for the row on **this** table (catalog). |
| **Mandatory time column** | **`__time`** — search interaction timestamp in **UTC**; bound on every query (**M1**). |
| **Physical design hints (catalog)** | **Distribution-style keys:** **`__time`**, **`country`**. |

### Not the rail table

| Object | Product |
|--------|---------|
| **`mum_datalake.user_interaction.search_details`** (this file) | **Bus** search telemetry. |
| **`mum_datalake.rails_user_interaction.search_details`** | **Rail / RedRail** search — see `context/tables/mum_datalake.rails_user_interaction.search_details.md`. |

## `time_of_event` vs **`__time`** (wording)

Stakeholders often say **“time of event”** for the search clock. On **this** table the physical column is **`__time`** (timestamp, **UTC**). In SQL, **always filter and prune on `__time`**. You may **`AS time_of_event`** in a `SELECT` list for readability, but **`WHERE`** predicates should reference **`__time`** unless a view exposes an alias.

## Time zone (UTC → IST) — **reporting**

1. **`__time`** is stored in **UTC**.
2. For **India calendar-day DOI** and IST wall-clock reporting, convert **`__time`** to **`Asia/Kolkata`** (values are already UTC instants; no intermediate `AT TIME ZONE 'UTC'`), then take **`date`** for day buckets.

**Athena / Trino pattern** (same style as other `context/tables` docs):

```sql
CAST(__time AT TIME ZONE 'Asia/Kolkata' AS TIMESTAMP) AS __time_ist

CAST(__time AT TIME ZONE 'Asia/Kolkata' AS date) AS doi_ist
```

Use **bounded `__time` in UTC** in **`WHERE`** for pruning; compute IST in **`SELECT` / `GROUP BY`**.

## Mandatory filters

### Universal (cost / safety)

| ID | Predicate | Reason |
|----|-------------|--------|
| M1 | **Bounded `__time`** in UTC (e.g. `__time >= TIMESTAMP '...' AND __time < TIMESTAMP '...'` with literals as **UTC**). | Table scale; distribution key per catalog. Waive only with explicit user rationale. |

### Documented slice — **RB Android · India** (bus search)

Use when the analysis scope is **RedBus Android app** searches from **India** (adjust only with user / owner consent).

| ID | Predicate | Reason |
|----|-------------|--------|
| M2 | `channel = 'MOBILE_APP'` | **Native mobile app** channel (catalog enum includes `MOBILE_APP`, `MOBILE_WEB`, `WEB_DIRECT`, white-label variants, `SEO`, … — validate distincts). |
| M3 | `os = 'Android'` | **Android** device family (catalog: `Android` / `iOS`). |
| M4 | `country = 'IND'` | **India** geography (`country` is **user location at search** per catalog; codes include `IND`, `SGP`, `MYS`, …). |

**Optional (recommended when scoping to bus product only):** `bu = 'BUS'` — catalog maps **`bu`** to **bus** travel interactions (`BUS`). Confirm with distincts; do not add if the question spans multiple business units.

### Optional — **baseline route search row** (draft)

Catalog sample for **`event_type`** on **`user_interaction.search_details`**: **`Search-Routes`** (“user searched for available bus routes”). Other values may exist — run **`DISTINCT event_type`** (and **`src_event_type`**) before making this a hard mandatory filter. If your metric is “route searches only”, add e.g. **`event_type = 'Search-Routes'`** as an explicit filter once confirmed.

## DOI, DOJ, and **`ap_days`** (conventions)

| Field | Definition |
|-------|------------|
| **DOI (IST)** | **India calendar date of the search** — **`CAST(__time AT TIME ZONE 'Asia/Kolkata' AS date)`** (**`doi_ist`**). This is the **date of incidence** for the search in IST (analogous to saying “DOI from time of event in IST”). |
| **DOJ** | **Date of journey** the user searched for — use the **`doj`** column (**`date`**). **`doj` is already in IST** (India wall-calendar travel date as persisted on this table). **Do not** run UTC→IST conversion on **`doj`**; use the column value directly for DOJ and for **`ap_days`** against **`doi_ist`**. Same rule on **`rails_user_interaction.search_details`** (see that doc). |
| **`ap_days`** | **Advance purchase (calendar days):** **`doj` (IST date) − `doi_ist`** — e.g. `date_diff('day', doi_ist, doj)` when both are **dates** on the same calendar convention. |

```sql
CAST(__time AT TIME ZONE 'Asia/Kolkata' AS date) AS doi_ist,
doj,
date_diff('day', doi_ist, doj) AS ap_days
```

- **Same-day search and travel:** `ap_days = 0` when **`doj`** equals **`doi_ist`**.
- **`doj` NULL:** **`ap_days`** undefined — exclude or impute per analysis rules.

## `event_type` and `src_event_type` (catalog samples)

| Column | Catalog examples | Notes |
|--------|------------------|--------|
| **`event_type`** | `Search-Routes` | Higher-level interaction classification; **verify full domain** in Athena. |
| **`src_event_type`** | `search`, `Search-RoutesV4` | Finer-grained “which search API / version” style label (catalog). |

## Column definitions (partial — **user_interaction.search_details** only)

| Column | Type | Definition (catalog) |
|--------|------|-------------------------|
| **`mri_uuid`** | string | Unique id per **search_details** row (does not reference another table per catalog). |
| **`__time`** | timestamp | When the user performed the **search interaction** (**UTC**); **M1**. |
| **`doj`** | date | **Travel date** intent for the search. **Stored as IST calendar date** (do not time-zone convert). |
| **`channel`** | string | Access path: `MOBILE_APP`, `MOBILE_WEB`, `WEB_DIRECT`, `SEO`, white-label channels, … |
| **`os`** | string | Device OS: **`Android`**, **`iOS`**, … |
| **`country`** | string | **User geographic location** at search (`IND`, `SGP`, …). |
| **`bu`** | string | Business unit (e.g. **`BUS`** for bus travel). |
| **`event_type`** | string | Search interaction type (e.g. **`Search-Routes`**). |
| **`src_event_type`** | string | Initiated search variant (e.g. **`Search-RoutesV4`**, **`search`**). |
| **`wl_operator`** | string | Operator brand / name in the search context (e.g. RedBus, Greyhound, …). |
| **`is_rtc_loyalist`** | boolean | RedBus Travel Club loyalist flag (catalog). |
| **`discr`** | float | User discretionary **relevance** rating for results (1–5 scale in catalog samples). |
| **`limit`** | int | Max bus results shown for the interaction (catalog-coded meanings for several integers). |
| **`request_timestamp`** | bigint | Request time **epoch ms** (catalog). |
| **`response_timestamp`** | bigint | Response time **epoch ms** (catalog). |
| **`kafka_timestamp`** | bigint | Kafka event time **epoch ms** (catalog). |
| **`mri_sys_log_timestamp`** | bigint | MRI logging timestamp (catalog). |

## Measures vs dimensions

- **Search counts:** `COUNT(*)` or **`COUNT(DISTINCT mri_uuid)`** at search grain, with **M1–M4** (and optional **`event_type`** / **`bu`**) as required by the question; use **`doi_ist`** for India daily rollups.
- **`ap_days`:** distribution / segmentation only after **`doi_ist`** and **`doj`** are both defined.

## Joins

Document keys when you join to **`transaction.bus_ticket_events`**, **`user_interaction.search_route_details`**, or other bus funnel tables — **do not** reuse rail **`rail_channel`** `CASE` expressions from **`rails_user_interaction.search_details`** without validating bus channel semantics.

## Pitfalls

- **`rails_user_interaction.search_details` vs `user_interaction.search_details`:** different **schema**, **product**, and **`event_type`** vocabularies — wrong table **silently** breaks metrics.
- **Pruning:** never replace **bounded `__time` (UTC)** with IST-only filters alone.
- **Channel overlap:** `MOBILE_APP` + `Android` is **not** India-specific until **`country = 'IND'`** (and partner white-label apps may also be Android — tighten filters if needed).
- **Catalog gaps:** MCP column search is incomplete; **`DESCRIBE`** is authoritative for new columns and exact types.
- **`doj` vs `__time`:** **`__time`** is **UTC** (convert for IST DOI); **`doj`** is **already IST** — mixing the two by double-converting `doj` will skew **`ap_days`** and joins.

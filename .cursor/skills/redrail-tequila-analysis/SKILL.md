---
name: redrail-tequila-analysis
description: >-
  Runs redRail and cross-LOB analytics on Tequila MCP (dataplatform) with first-attempt correctness.
  Enforces transaction-volume ranking for top routes/cities, city-level (not station-code) geography,
  station metadata from rails_user_interaction.rail_booking_meta, direct vs unified SRP filters,
  channel literals, join keys from JOIN_REGISTRY, and per-table context files in this folder.
  Use when analyzing redRail data via Tequila MCP, dataplatform, MRI, bus–rail cross-sell, rail funnel,
  NPS, hotel LOB, top routes/cities, rail booking volume, city/state/distance analysis, or any
  redRail / Tequila SQL or metrics question.
---

# redRail Tequila MCP analysis

Get **correct redRail analysis on the first attempt** by applying mandatory checks before writing SQL, calling MCP tools, or presenting results.

**MCP server:** Tequila (`user-dataplatform_mcp` / `https://tequila-mcp.redbus.com/mcp`).

## Skill library (read before analysis)

**Every analysis must consult the relevant files below** — not only this `SKILL.md`. Table context files define grain, mandatory filters, time columns, channel literals, and anti-patterns. Pattern docs define joins and attribution rules.

### Workflow — which files to open

```
- [ ] 1. This file (SKILL.md) — checklist + MCP workflow
- [ ] 2. JOIN_REGISTRY.md — any multi-table join
- [ ] 3. Per-table context file(s) for every table in the query
- [ ] 4. RAIL_FUNNEL_TIMESTAMP_ATTRIBUTION.md — funnel step attribution (SRP → traveller → payment → booking)
- [ ] 5. HOTEL_LOB_QUERY_PATTERNS.md — hotel search / booking questions only
- [ ] 6. reference.md — SQL sketches, geography grain, anti-patterns
```

Do **not** guess column names, channel values, or join keys when a context file exists for that table.

### Pattern & registry docs

| File | Use when |
|------|----------|
| [JOIN_REGISTRY.md](JOIN_REGISTRY.md) | **Any join** between tables in this skill — preferred keys, cardinality, fan-out warnings |
| [RAIL_FUNNEL_TIMESTAMP_ATTRIBUTION.md](RAIL_FUNNEL_TIMESTAMP_ATTRIBUTION.md) | Linking funnel steps by session + time window (which SRP → traveller → payment → booking) |
| [HOTEL_LOB_QUERY_PATTERNS.md](HOTEL_LOB_QUERY_PATTERNS.md) | Hotel SRP search volume, hotel confirmed bookings, hotel user/txn metrics |
| [reference.md](reference.md) | Geography grain, transaction-volume rankings, SQL sketches, anti-patterns |

### Rail interaction tables (`rails_user_interaction.*`)

Executable SQL uses **`rails_user_interaction.<table>`** (no `mum_datalake.` prefix). See each file for mandatory `__time` filters and default `event_type` values.

| File | Table | Use when |
|------|-------|----------|
| [mum_datalake.rails_user_interaction.search_details.md](mum_datalake.rails_user_interaction.search_details.md) | `search_details` | Rail **search / SRP** volume, **direct vs unified SRP** (`is_unified_srp_call`), channel/os, `rail_channel` CASE |
| [mum_datalake.rails_user_interaction.train_details.md](mum_datalake.rails_user_interaction.train_details.md) | `train_details` | SRP **tuple** inventory (position, type, RE/cluster) per search |
| [mum_datalake.rails_user_interaction.coach_details.md](mum_datalake.rails_user_interaction.coach_details.md) | `coach_details` | Coach-level availability, Seat Guarantee, fare/quota on SRP |
| [mum_datalake.rails_user_interaction.search_train_coach.md](mum_datalake.rails_user_interaction.search_train_coach.md) | `search_train_coach` | **Prefer** over manual search → train → coach join when coach-level SRP fields are needed |
| [mum_datalake.rails_user_interaction.traveller_page_details.md](mum_datalake.rails_user_interaction.traveller_page_details.md) | `traveller_page_details` | Traveller / passenger page funnel step |
| [mum_datalake.rails_user_interaction.order_details.md](mum_datalake.rails_user_interaction.order_details.md) | `order_details` | Payment-page telemetry |
| [mum_datalake.rails_user_interaction.rail_booking_meta.md](mum_datalake.rails_user_interaction.rail_booking_meta.md) | `rail_booking_meta` | **Default** rail booking/txn summary (`order_uuid`); city/state/station, offers, wallet, add-ons |
| [mum_datalake.rails_user_interaction.distance_mapping.md](mum_datalake.rails_user_interaction.distance_mapping.md) | `distance_mapping` | Route **distance (km)** for station pairs seen in txn data |

### Transaction & cross-LOB tables

| File | Table | Use when |
|------|-------|----------|
| [mum_datalake.transaction.bus_ticket_events.md](mum_datalake.transaction.bus_ticket_events.md) | `bus_ticket_events` | Bus bookings, **bus–rail cross-sell**, `sales_channel` literals (e.g. `RB:MOBILEWEB#droidapp`), route/city via `lis.config_locations` |
| [mum_datalake.user_interaction.search_details.md](mum_datalake.user_interaction.search_details.md) | `user_interaction.search_details` | **Bus** search interactions (not rail — rail search is `rails_user_interaction.search_details`) |

### NPS / UGC tables

Rail NPS: always filter **`survey_id IN (40, 41)`**. Dedupe per `(order_number, survey_id)` before joining to booking meta.

| File | Table | Use when |
|------|-------|----------|
| [mum_datalake.ugc.nps_survey_request_sent.md](mum_datalake.ugc.nps_survey_request_sent.md) | `nps_survey_request_sent` | NPS **send** volume tied to `order_number` |
| [mum_datalake.ugc.nps_survey_response.md](mum_datalake.ugc.nps_survey_response.md) | `nps_survey_response` | NPS **score** responses |
| [mum_datalake.ugc.nps_survey_info_response.md](mum_datalake.ugc.nps_survey_info_response.md) | `nps_survey_info_response` | NPS **journey multi-select** follow-up (`tin` ↔ `order_number`) |

## When to apply

- User asks for redRail / rail booking / train OTA analysis
- User mentions Tequila, dataplatform, MRI, or Iceberg SQL for rails
- Analysis involves **top routes**, **top cities**, **city/state**, **distance**, or **destination** breakdowns
- User wants metrics, trends, or rankings on redRail transaction or funnel data
- **Bus–rail cross-sell**, channel filters, or direct vs unified SRP
- **Rail funnel** (search → traveller → payment → booking) or **NPS**
- **Hotel LOB** search or booking metrics

## Pre-analysis checklist (mandatory)

Run this checklist **before** `dataplatformCreateQuery` or hand-written SQL. Do not skip steps.

```
- [ ] 0. Skill library — open JOIN_REGISTRY + per-table context files for every table in the query
- [ ] 1. Ranking metric — top routes / top cities use transaction volume
- [ ] 2. Geography grain — city level, not station code
- [ ] 3. Station metadata — use rail_booking_meta for city/state/destination/distance
- [ ] 4. Time scope — partition filter on a bounded window (__time / time_of_event / date_of_event per table doc)
- [ ] 5. Channel / SRP — use literals and flags from table context (e.g. is_unified_srp_call, sales_channel)
- [ ] 6. SQL shown to user before execution
```

### 1. Top routes and top cities → transaction volume

Any **top routes** or **top cities** analysis must be driven by **count of transaction volume** (completed rail bookings / ticket transactions), not by:

- search volume, impressions, or page views
- session counts or unique users alone
- RIS lookups (PNR, live status, schedule) unless the user explicitly asks for informational traffic

**Default ranking metric:** `COUNT(DISTINCT <transaction_id>)` or `COUNT(*)` on confirmed booking events — confirm the exact transaction key from the relevant table context file or catalog.

When presenting results, state explicitly: *"Ranked by transaction volume."*

### 2. City-level analysis → not station code

City-level analysis **must not** group, filter, or rank by **station code** alone.

- **Station code → city code** mapping: `lis.config_station_locations` (rail) or `lis.config_locations` (bus)
- Always join or enrich to **city code / city name** before aggregating at city grain
- Multiple station codes can map to one city — aggregating at station code **splits** a city and produces wrong rankings

See join patterns in [reference.md](reference.md) and [JOIN_REGISTRY.md](JOIN_REGISTRY.md).

### 3. Station metadata → rail_booking_meta

For **city, state, destination, and distance** attributes tied to a station code, use:

`rails_user_interaction.rail_booking_meta`

For search-grain distance, prefer [distance_mapping.md](mum_datalake.rails_user_interaction.distance_mapping.md). Do not invent parallel mappings or hardcode station lists. Confirm column names via table context or `dataplatformCatalogColumns` if unsure.

### 4. Direct vs unified rail SRP

For **direct rail SRP** only, filter per [search_details.md](mum_datalake.rails_user_interaction.search_details.md):

- `is_unified_srp_call = FALSE` (direct SRP)
- Apply channel/os filters from table context when scoping to a platform (e.g. Android app)

### 5. Bus–rail cross-sell

When joining bus transactions to rail search:

- Bus: [bus_ticket_events.md](mum_datalake.transaction.bus_ticket_events.md) — `event_type = 101`, `sales_channel` literals, city via `lis.config_locations`
- Rail search: [search_details.md](mum_datalake.rails_user_interaction.search_details.md) — direct SRP filter, `channel` + `os`
- Join on `rb_user_id` unless funnel attribution requires session windows ([RAIL_FUNNEL_TIMESTAMP_ATTRIBUTION.md](RAIL_FUNNEL_TIMESTAMP_ATTRIBUTION.md))

## MCP workflow

Copy and track progress:

```
- [ ] Step 1: Classify analysis type (ranking / geography / funnel / cross-LOB / NPS / hotel / other)
- [ ] Step 2: Open skill library files (JOIN_REGISTRY + per-table context)
- [ ] Step 3: Apply pre-analysis checklist
- [ ] Step 4: Validate tables/columns (catalog) if writing or reviewing SQL — only when context files are insufficient
- [ ] Step 5: Create query via dataplatformCreateQuery OR draft SQL applying rules + context file filters
- [ ] Step 6: Self-check SQL against checklist and JOIN_REGISTRY
- [ ] Step 7: Present SQL to user — ask before execute
- [ ] Step 8: Execute only on confirmation; pass session_id + prompt for audit
```

### Step 1 — Classify analysis type

| Type | Skill files to read |
|------|---------------------|
| **Top routes / top cities** | Checklist rules 1–3; `rail_booking_meta.md`; `reference.md` |
| **City / state breakdown** | `rail_booking_meta.md`; `distance_mapping.md`; `reference.md` |
| **SRP / search volume** | `search_details.md`; `search_train_coach.md` if coach fields needed |
| **Funnel / conversion** | `RAIL_FUNNEL_TIMESTAMP_ATTRIBUTION.md`; `JOIN_REGISTRY.md`; funnel table docs |
| **Bus–rail cross-sell** | `bus_ticket_events.md`; `search_details.md`; `JOIN_REGISTRY.md` |
| **NPS** | All three `nps_*.md` files; `rail_booking_meta.md`; `JOIN_REGISTRY.md` |
| **Hotel LOB** | `HOTEL_LOB_QUERY_PATTERNS.md` |
| **RIS / informational** | Out of scope for rules 1–3 unless user mixes booking + RIS — clarify |

### Step 4 — Catalog tools

Read tool descriptors under `mcps/user-dataplatform_mcp/tools/<tool>.json` before calling.

| Tool | When |
|------|------|
| `dataplatformCatalogTables` | Find tables **not** yet documented in this skill folder |
| `dataplatformCatalogColumns` | Confirm join keys and attribute columns **after** reading table context |
| `dataplatformCatalogGlossary` | Resolve ambiguous terms (BP, DP, city code) |
| `dataplatformValidateSqlQuery` | Validate hand-written SQL against intent |

**Never** call catalog tools inside or concurrently with `dataplatformCreateQuery` — the query agent does its own discovery.

### Step 5 — Create query

Prefer `dataplatformCreateQuery` with a natural-language prompt that **embeds the checklist rules and context-file constraints**, e.g.:

> Top 20 redRail routes by **transaction volume** in March 2026. Join station codes to **city level** via `lis.config_station_locations`. Use `rails_user_interaction.rail_booking_meta` for destination and distance. Filter to confirmed bookings only. Direct rail SRP only (`is_unified_srp_call = false`).

For follow-ups, pass `session_id` from the prior response.

### Step 6 — Self-check SQL

Before showing SQL to the user, verify:

- [ ] Every table in the query has a matching context file consulted (or catalog validated)
- [ ] Joins match [JOIN_REGISTRY.md](JOIN_REGISTRY.md) preferred keys
- [ ] `GROUP BY` / `ORDER BY` for top-N uses **transaction volume**, not searches or sessions (unless explicitly a search metric)
- [ ] Output grain is **city** (or route at city-pair level), not raw station code
- [ ] Mandatory time column filtered per each table's context file
- [ ] Channel / SRP filters match table context literals

### Step 7–8 — Execute

- Present generated SQL; **do not execute** without explicit user confirmation
- On execute: `dataplatformExecuteIcebergQuery` with `session_id` and `prompt` from `dataplatformCreateQuery`
- On failure: report the exact error; do not silently change ranking grain or metric

## Output contract

| Deliverable | Content |
|-------------|---------|
| SQL | Final query with checklist rules and context-file filters applied |
| Metric note | State ranking basis (transaction volume, search volume, penetration %, etc.) |
| Grain note | State geography grain (city-level via config tables) |
| Time window | Explicit start/end or partition range (UTC + IST if reporting) |
| Channel note | State channel / SRP filters when applied |
| Execution | Only after user confirms |

## Extending this skill

Add new rules as numbered checklist items in this file. Add new table context files as `mum_datalake.<schema>.<table>.md` and **register them in the Skill library section above** and in [JOIN_REGISTRY.md](JOIN_REGISTRY.md) when joins are defined. Keep each rule **actionable** (what to do, which table, what to avoid).

## Additional resources

- Join keys, cardinality, fan-out: [JOIN_REGISTRY.md](JOIN_REGISTRY.md)
- Funnel timestamp attribution: [RAIL_FUNNEL_TIMESTAMP_ATTRIBUTION.md](RAIL_FUNNEL_TIMESTAMP_ATTRIBUTION.md)
- Hotel LOB recipes: [HOTEL_LOB_QUERY_PATTERNS.md](HOTEL_LOB_QUERY_PATTERNS.md)
- SQL sketches, anti-patterns: [reference.md](reference.md)

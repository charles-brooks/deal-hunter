# Implementation Plan (Epics → Stories → Tasks)

## EPIC A — Project scaffolding & foundations

**Goal:** Stand up the repo, app skeleton, CI, and infrastructure primitives so the team can run code locally and in a container.

### A1. Repo & environments

* **Tasks**

  * Initialize monorepo: `/server` (Django+DRF), `/workers` (Celery), `/infra` (docker‑compose), `/docs`, `/scripts`.
  * Add `pyproject.toml` + `ruff` + `black` + `mypy`.
  * Docker compose with `web`, `worker`, `redis`, `postgres`, `minio` (or S3 creds), `pgadmin`.
  * Seeds for `.env.example` (secrets: DB, S3, OpenAI, BrowserBase, external APIs).
* **Acceptance**

  * `docker compose up` launches app on `http://localhost:8000`, Celery worker connects, healthcheck passes.

### A2. Django + PostGIS + Celery wiring

* **Tasks**

  * Enable **GeoDjango**; install PostGIS extension in DB.
  * Add `apps/deals` with initial `Region`, `Deal` models (minimal), migrations, and Django admin.
  * Wire **Celery + django‑celery‑beat** and a sample cron (`echo_hello`).
* **Acceptance**

  * `POST /health` returns 200.
  * Celery Beat logs show the scheduled task firing.

---

## EPIC B — Data model & ingestion (proactive scan first)

**Goal:** Ingest proactive scan results, normalize to a canonical schema, and **radius‑filter** candidates.

### B1. Schemas & migrations (full models)

* **Tasks**

  * Implement `Region`, `Deal`, `MarketSnapshot`, `Underwriting`, `AgentTrace`, `Scorecard` (as designed in spec).
  * Add admin pages and model factories (pytest fixtures).
* **Acceptance**

  * Migrations apply cleanly; admin allows CRUD.

### B2. Geocoding & radius filtering

* **Tasks**

  * `services/geocode.py`: wrapper for Mapbox/Google (mockable interface).
  * Store geometry as `GeometryField(geography=True, srid=4326)`.
  * Implement query helper using `__dwithin` (PostGIS `ST_DWithin`) for “within N miles of center”.
* **Acceptance**

  * Given `Region(center="Boston, MA", 50mi)`, filtering returns only points within 50 miles.

### B3. Proactive scan ingestion pipeline

* **Tasks**

  * `ingest/proactive_scan_loader.py`: reads proactive scan outputs → maps to canonical `Deal` fields.
  * Currency normalization (Frankfurter or static USD at MVP) with `price_native`, `price_usd`.
  * Dedupe by `(normalized_address + source_id + rounded_price)`.
* **Acceptance**

  * `POST /api/ingest/proactive_scan` creates `Deal` rows; duplicates skipped; all rows have geometry (after geocoding).

> **Deliverable at end of Epic B:** A dashboard list view of raw candidates inside radius + base fields.

---

## EPIC C — Deterministic enrichment

**Goal:** Create reliable market/risk features that don’t require browsing or LLMs.

### C1. Public stats clients

* **Tasks**

  * `clients/acs.py`, `clients/fema.py`, `clients/walkscore.py`, `clients/laus.py`, `clients/fmr.py`: thin, cached wrappers (retry, backoff, TTL).
  * Configurable API keys and allowlists.
* **Acceptance**

  * Each client returns typed dataclasses with values + `source_url` recorded.

### C2. Enrichment task & snapshot model population

* **Tasks**

  * Celery task `deals.enrich` does: (ACS → FEMA → WalkScore → LAUS → FMR).
  * Persist to `MarketSnapshot` with **citations** (URLs/timestamps) in `sources`.
* **Acceptance**

  * For a sample deal, `GET /api/deals/{id}` shows `market` populated with fields & source links.

---

## EPIC D — Vision analysis (GPT‑5)

**Goal:** Use GPT‑5 vision to tag condition, finish tier, and capex/value‑add signals with **structured outputs**.

### D1. OpenAI Responses client

* **Tasks**

  * `llm/responses.py`: unified client supporting **JSON‑Schema structured outputs** and image inputs.
  * Define `VisionTags` schema: `{condition, finish_tier, capex_flags[], value_add[], premiums[], notes}`.
* **Acceptance**

  * Unit test: call with 1–2 sample images; output validates against schema.

### D2. Vision pass task

* **Tasks**

  * Celery task `deals.vision_pass(deal_id)` → downloads top images → calls `VisionTags` → stores to `Deal.raw_attrs['vision']` and appends an `AgentTrace`.
* **Acceptance**

  * For any deal with images, `vision` block is present; trace contains token counts.

---

## EPIC E — BrowserBase market scout (allowlisted)

**Goal:** Add targeted, terms‑compliant browsing (city/county portals, broker OMs) and summarize with citations.

### E1. BrowserBase integration

* **Tasks**

  * `browse/browserbase.py`: create session → Playwright CDP connect → `get(url)` → capture HTML & screenshot → store to S3/MinIO.
* **Acceptance**

  * Given an allowlisted URL, artifacts exist in storage; returns `{url, html_s3, image_s3}`.

### E2. Market scout agent

* **Tasks**

  * Define JSON schema output: `{laus_trend, permits_summary, code_enforcement_notes, headlines:[{title,url}], citations[]}`.
  * Toolchain: (BrowserBase fetch) → pass HTML snippets to GPT‑5 → structured summary with citations.
  * Enforce domain **allowlist**; cap pages/time per deal; log in `AgentTrace`.
* **Acceptance**

  * For top N candidates, `AgentTrace(role='market_agent')` includes citations and structured JSON.

---

## EPIC F — Underwriting engine (rules‑first)

**Goal:** Compute NOI(as‑is) and **NOI(stabilized)**, cap rates, and DSCR grid (LTV × rate scenarios). Distress‑aware and conservative.

### F1. Revenue & expense calculators

* **Tasks**

  * Implement helpers: `monthly_gpr(unit_mix)`, `gross_annual_revenue(...)`, `total_opex(line_items)`, `noi(...)`.
  * Defaults for OPEX by class/age, with **vision**-based adjustments (e.g., HVAC/roof flags add basis points).
* **Acceptance**

  * Unit tests with fixture inputs produce expected outputs.

### F2. Stabilization logic

* **Tasks**

  * `stabilize_noi`: **rent‑to‑market** (bounded by **HUD FMR** anchor), **target occupancy** (94–95%), **OPEX ratio** band + reserves.
  * Heuristics configurable per asset class; guardrails on uplift %.
* **Acceptance**

  * Given partial data, function returns stable NOI within configured bounds; flags outliers.

### F3. Debt & DSCR

* **Tasks**

  * `rates/provider.py` (stub): fixed scenarios or read Treasury/SOFR daily; store used assumptions.
  * `debt_service(loan_amount, annual_rate, term_months)`; `dscr(noi, annual_debt_service)`.
  * Produce **DSCR grid** and `dscr_min`, `dscr_base`.
* **Acceptance**

  * Grid returns deterministic values for a canned scenario; edge cases (0 NOI) handled.

### F4. Suggested offer & flags

* **Tasks**

  * `suggested_offer(noi_stab, target_cap)`; compute **uplift %** (noi_stab vs as‑is); distress flags (REO, short sale terms, flood penalties).
* **Acceptance**

  * Correct price given target cap; flags show when rules trigger.

---

## EPIC G — Scoring, ranking, & digest

**Goal:** Rank deals with a transparent 0–100 score and push a human‑readable daily digest.

### G1. Scoring function

* **Tasks**

  * `scorecard.py` with weights: Distress(15) + Price value(15) + Market(15) + Risk(10) + Building(20) + Underwriting(20) + Completeness(5).
  * Return `score` + `reasons[]`.
* **Acceptance**

  * Deterministic scores for fixture deals; reason codes populated.

### G2. Digest + notifications

* **Tasks**

  * Render “Top‑10” text/HTML with price, cap(as‑is/ stab), **NOI uplift %**, DSCR_min, flood flag, 2 images, and links.
  * Send via Slack webhook or email.
* **Acceptance**

  * Daily job emits a digest with the top N candidates per region.

---

## EPIC H — Analysis packet generator (Excel + PDF)

**Goal:** Produce an export that **mirrors your spreadsheet** sections/labels verbatim so reviewers feel at home.

> Must match:
> • **Page 1** — “Prelim / List Detail”, “Prelim Comp Study”, “PRO‑FORMA GPR”, “Operating Revenue”. 
> • **Pages 3–4** — “Operating Expenses” lines, “NOI”, “Cap Ex Item(s)”, “Pro Forma Cap % / Suggested Offer”. 
> • **Pages 5–6** — “Financing & Returns”: Loan Rate, Downpayment, Closing Costs, Amortization, Debt Service, Capital Required, Cash flow (Annual, Pre‑reserve), Cash‑on‑Cash, Reserves. 

### H1. Excel (live formulas)

* **Tasks**

  * `export/xlsx.py` (xlsxwriter): tabs/sections and **cell formulas** replicating calculations (GPR, NOI, PMT/DSCR, CoC).
  * Styles to mimic template headings; include hidden sheet with inputs/assumptions.
* **Acceptance**

  * Opening the file shows all sections; changing a variable cell updates dependent fields.

### H2. PDF (fixed layout)

* **Tasks**

  * Jinja2 → HTML → WeasyPrint (or wkhtmltopdf) renderer that mirrors section ordering and labels.
  * Append **citations** (from BrowserBase & public stats) at the end.
* **Acceptance**

  * Visual parity check against your example; all sections present, labels identical.

---

## EPIC I — Dashboard UI (Django)

**Goal:** A clean dashboard to explore, filter, and export deals.

### I1. List + filters + map

* **Tasks**

  * DRF endpoints for deals, regions, exports.
  * UI filters: region radius, price band, distress flags.
  * Leaflet (or MapLibre) map with pins colored by score; click → detail.
* **Acceptance**

  * Filters work; map centers on region; list syncs with map.

### I2. Detail view

* **Tasks**

  * Panels: Prelim, Comp Study, Pro‑Forma GPR, Opex, CapEx/Suggested Offer, Financing & Returns, **MarketSnapshot** (with source links), **AgentTrace** table, images carousel, export buttons.
* **Acceptance**

  * Everything renders for a sample deal; export buttons download Excel/PDF.

---

## EPIC J — Evaluation & ablations

**Goal:** Measure impact and cost of agentic features.

### J1. Metrics & logging

* **Tasks**

  * Collect stage timings, token/API costs, and counts per deal; store daily rollups.
* **Acceptance**

  * `/metrics` endpoint returns JSON with per‑stage averages.

### J2. Ablation toggles

* **Tasks**

  * Config flags: `enable_browser_agent`, `enable_vision`, `underwrite_mode (rules | rules_plus_llm)`.
  * Record flags used into each `AgentTrace` and `Scorecard`.
* **Acceptance**

  * Toggling flags changes runs; results logged for comparison.

### J3. Labeling workflow (lightweight)

* **Tasks**

  * Admin action: mark deal as `Keep | Watch | Pass` with reason.
  * Compute **Precision@K** and **Recall@band** for daily cohorts.
* **Acceptance**

  * `/evaluation` page charts precision & recall over time.

---

## EPIC K — Source expansions (optional, gated)

**Goal:** Add licensed sources safely.

### K1. ATTOM foreclosure overlay

* **Tasks**

  * Client wrapper; join on APN/address/lat‑lon; persist foreclosure events & flags.
* **Acceptance**

  * Deals with events show distress overlay; score reflects it.

### K2. RESO/MLS active listings

* **Tasks**

  * Connector (MLS Grid/CoreLogic Trestle); map fields to canonical schema (RESO dictionary names).
  * Respect terms/licensing; document sync cadence; backfill images & OM links.
* **Acceptance**

  * New active deals appear in daily runs and flow through enrichment → analysis.

---

# Cross‑cutting Definitions

## Definition of Done (per story)

* Unit tests (≥1 per core function) pass.
* Feature has idempotent Celery task (retries/backoff).
* Secrets pulled from env; configuration documented.
* Observability: logs with request IDs; errors surfaced with actionable messages.
* Docs updated (`/docs/<feature>.md`).

## Repo structure (suggested)

```
/server
  /apps/deals
  /apps/api
  /export (xlsx, pdf)
  /llm (responses client, schemas)
  /clients (acs, fema, walkscore, laus, fmr, rates)
  /browse (browserbase)
  /services (geocode, currency, underwriting, scoring)
  /tests
/workers (Celery entrypoint)
/infra (docker, compose, migrations)
/docs
/scripts
```

## Key function signatures (for Codex)

```python
# Geo / regions
def geocode(text: str) -> tuple[float, float]: ...
def deals_within(center_lon: float, center_lat: float, miles: float) -> QuerySet[Deal]: ...

# Enrichment clients (return dataclasses with values + source_url)
def get_acs(lat: float, lon: float) -> ACSData: ...
def get_fema_zone(lat: float, lon: float) -> FEMAZone: ...
def get_walkscore(addr: str, lat: float, lon: float) -> WalkScoreData: ...
def get_laus(cbsa: str) -> LAUSData: ...
def get_fmr(county_fips: str, br: int) -> FMRData: ...

# Vision (structured outputs)
def vision_tags(image_urls: list[str]) -> VisionTags: ...

# BrowserBase
def fetch_pages_allowlisted(urls: list[str]) -> list[Artifact]: ...
def market_scout_from_artifacts(artifacts: list[Artifact]) -> MarketNotes: ...

# Underwriting
def gross_annual_revenue(monthly_gpr: float, vacancy: float, late_fees: float, other_rev: float) -> float: ...
def total_opex(lines: dict[str, float]) -> float: ...
def noi(gross_rev: float, opex: float) -> float: ...
def stabilize_noi(unit_mix: list[UnitType], fmr_anchor: float, occupancy_target: float,
                  opex_ratio: float, reserves_per_unit: float, vision_adjust: float = 0.0) -> float: ...
def annual_debt_service(loan_amount: float, annual_rate: float, term_months: int) -> float: ...
def dscr(noi: float, ads: float) -> float: ...
def suggested_offer(noi_stab: float, target_cap: float) -> float: ...

# Scoring
def score(deal: Deal, signals: dict) -> tuple[int, list[str]]: ...

# Export
def export_analysis_xlsx(deal_id: int) -> bytes: ...
def export_analysis_pdf(deal_id: int) -> bytes: ...
```

---

# Roadmap (phased, execution‑ready)

* **Phase 1 (Foundations):** Epics A–B
  *Outcome:* Running app, proactive scan ingest, radius filter, minimal list.

* **Phase 2 (Signal building):** Epic C
  *Outcome:* Solid market/risk enrichment with citations.

* **Phase 3 (Agents):** Epics D–E
  *Outcome:* Vision tags + BrowserBase market notes (allowlisted) logged in `AgentTrace`.

* **Phase 4 (Underwriting):** Epic F
  *Outcome:* As‑is vs. stabilized NOI, DSCR grid, suggested offer, flags.

* **Phase 5 (Ranking & comms):** Epic G
  *Outcome:* Daily Top‑10 digest; scored backlog.

* **Phase 6 (Exports):** Epic H
  *Outcome:* **Excel (formulas)** + **PDF** packets that **match your template** (Prelim, Comp Study, Pro‑Forma GPR/Operating Revenue, Opex, CapEx/Suggested Offer, Financing & Returns).  

* **Phase 7 (UI & eval):** Epics I–J
  *Outcome:* Dashboard list/detail/map, exports, metrics + ablation toggles, precision@K/recall tracking.

* **Phase 8 (Source expansion):** Epic K
  *Outcome:* Licensed feeds (ATTOM/RESO) & auctions integrated, distress overlay live.

---

## Final notes for Codex

* Prefer **pure functions** for underwriting & scoring (easy to unit test).
* Use **pydantic** models for all structured outputs and external client returns.
* Wrap all external calls with **retry/backoff** and **rate‑limit** decorators.
* Enforce **JSON Schema** on all GPT‑5 outputs; reject/retry on invalid shape.
* For the analysis packet, keep *one* source of truth for calculations (Python) and replicate in Excel via formulas so humans can tweak and validate.
* For the dashboard front-end, use the org-ui component package (installable locally at /home/workstation/CAR/CAR-Stack/web/) and the org-ui-docs MCP tool for local development. Be sure that we use the org-ui dashboard template (base) for the dashboard.

# Distressed Deal Hunter — Project Specification (R&D)

**Purpose**
An internal, US‑only R&D system that **finds and filters $5–20M distressed properties** inside **radius‑defined regions** (e.g., “within 50 miles of Boston”), enriches them with market/risk signals, performs **as‑is vs. stabilized underwriting**, and produces a **shareable analysis packet** (Excel/PDF) that mirrors the team’s existing spreadsheet format. The system emphasizes **agentic components** (vision, browser research) and reports **precision, recall, cost, and latency** to judge viability for a formal implementation.

---

## 1) Scope

### In‑scope

* Region definition by **center + radius**; multi‑region daily runs.
* Candidate discovery from **licensed feeds** (RESO/MLS when available), **ATTOM** (public record + foreclosure/REO events), and **auction platforms** (where permitted).
* **Distress detection** via text/metadata, price dynamics, and **vision** cues.
* **Deterministic enrichment** (ACS, FEMA NFHL, Walk Score, BLS LAUS, HUD FMR).
* **Browser‑assisted market research** via **BrowserBase** on allowlisted domains (city/county, .gov/.edu, broker OMs).
* **Underwriting**: NOI(as‑is) vs **NOI(stabilized)** (rent‑to‑market, occupancy normalization, OPEX/reserves), **cap rates**, **DSCR** across a rates/LTV grid.
* **Scoring & ranking** with reason codes; Slack/email digests & dashboard.
* **Export** of a “Deal Analysis” packet (Excel with formulas + PDF) that mirrors your template’s structure and field names (Prelim, Comp Study, Pro‑Forma GPR, Operating Expenses, CapEx/Suggested Offer, Financing & Returns).  
* **Evaluation & ablations**: precision@K, recall, latency, token/API cost.

### Out‑of‑scope

* Automated scraping of consumer portals that prohibit bots (e.g., Zillow, Apartments.com).
* Non‑US datasets; production‑grade multi‑broker feed management.

---

## 2) Architecture

### Stack

* **Django** (+ DRF) — UI, API, admin.
* **Celery + Celery Beat** — daily orchestration & retries.
* **Postgres + PostGIS** — persistence & **radius** filters with `ST_DWithin`.
* **Object storage** (S3/MinIO) — images, OMs, agent artifacts.
* **GPT‑5** (Responses API + Agents SDK) — vision, structured outputs, tool use.
* **BrowserBase + Playwright (CDP)** — controlled browsing (allowlisted sites).
* Optional: **pgvector** for embeddings, **WeasyPrint/wkhtmltopdf** for PDFs, **xlsxwriter/openpyxl** for Excel exports.

### High‑level flow

```
Celery Beat (daily)
  └─ Ingest (proactive scan results from MLS/RESO, ATTOM, Auctions)
     └─ Normalize + Geocode + Currency
        └─ Radius filter (PostGIS ST_DWithin)
           └─ Distress heuristics (text + vision precheck)
              └─ Enrichment (ACS, FEMA, WalkScore, LAUS, FMR)
                 ├─ Vision agent (images/OM)
                 ├─ BrowserBase market scout (allowlist)
                 └─ Underwriting (as‑is vs stabilized + DSCR grid)
                    └─ Score & route (digest + dashboard)
                       └─ Export (Excel/PDF analysis packet)
                          └─ Evaluation (metrics + ablations)
```

---

## 3) Data Sources & Compliance

* **RESO/MLS** via aggregator (e.g., MLS Grid/CoreLogic Trestle) — standardized listing fields + `SpecialListingConditions` for REO/short sale/auction when present.
* **ATTOM** — public record + **foreclosure/REO/auction** events; join on APN/address/lat‑lon.
* **Auction platforms** (Auction.com/Hubzu/Ten‑X/LoopNet) — events & OMs; respect terms.
* **Public enrichment**: ACS (demographics), FEMA NFHL (flood), Walk Score (US/CA), BLS LAUS (unemployment), HUD FMR (rent anchors).
* **Geocoding**: Mapbox or Google.
* **BrowserBase**: targeted browsing for OMs and government/official sites—**not** bulk portal ingestion.

---

## 4) Regions = “Within N miles of City”

* Store region center (`"Boston, MA" → lat/lon`) via geocoding.
* Use PostGIS geography with SRID 4326; filter with:

```sql
SELECT * FROM deals
WHERE ST_DWithin(
  geog,
  ST_SetSRID(ST_MakePoint(:lon,:lat),4326)::geography,
  :radius_miles * 1609.344
);
```

---

## 5) Data Model (Django)

```python
from django.contrib.gis.db import models
from django.contrib.postgres.fields import ArrayField

class Region(models.Model):
    name = models.CharField(max_length=120, unique=True)
    center_lat = models.FloatField()
    center_lon = models.FloatField()
    radius_miles = models.FloatField(default=50)

class Deal(models.Model):
    external_id = models.CharField(max_length=120, db_index=True)
    source = models.CharField(max_length=80)   # 'proactive','attom','reso','auction'
    url = models.URLField(blank=True)
    address = models.CharField(max_length=300)
    geog = models.GeometryField(geography=True, srid=4326)
    price_native = models.DecimalField(max_digits=15, decimal_places=2, null=True)
    currency_native = models.CharField(max_length=8, default="USD")
    price_usd = models.DecimalField(max_digits=15, decimal_places=2, null=True)
    property_type = models.CharField(max_length=50)
    year_built = models.IntegerField(null=True, blank=True)
    building_sf = models.IntegerField(null=True, blank=True)
    images = ArrayField(models.URLField(), default=list, blank=True)
    brochure_url = models.URLField(blank=True)
    raw_attrs = models.JSONField(default=dict, blank=True)
    is_distressed_hint = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)

class MarketSnapshot(models.Model):
    deal = models.OneToOneField(Deal, on_delete=models.CASCADE, related_name="market")
    census_tract = models.CharField(max_length=20, blank=True)
    hh_income = models.IntegerField(null=True, blank=True)
    renter_share_pct = models.FloatField(null=True, blank=True)
    pop_3yr_trend_pct = models.FloatField(null=True, blank=True)
    fema_zone = models.CharField(max_length=20, blank=True)
    flood_flag = models.BooleanField(default=False)
    walk_score = models.IntegerField(null=True, blank=True)
    laus_unemp_rate = models.FloatField(null=True, blank=True)
    fmr_2br = models.IntegerField(null=True, blank=True)
    sources = models.JSONField(default=dict, blank=True)

class Underwriting(models.Model):
    deal = models.OneToOneField(Deal, on_delete=models.CASCADE, related_name="uw")
    noi_current = models.DecimalField(max_digits=14, decimal_places=2, null=True, blank=True)
    noi_stabilized = models.DecimalField(max_digits=14, decimal_places=2, null=True, blank=True)
    cap_rate_as_is = models.FloatField(null=True, blank=True)
    cap_rate_stab = models.FloatField(null=True, blank=True)
    dscr_min = models.FloatField(null=True, blank=True)
    dscr_base = models.FloatField(null=True, blank=True)
    dscr_grid = models.JSONField(default=dict, blank=True)
    flags = ArrayField(models.CharField(max_length=60), default=list, blank=True)

class AgentTrace(models.Model):
    deal = models.ForeignKey(Deal, on_delete=models.CASCADE, related_name="traces")
    role = models.CharField(max_length=40)  # 'market_agent','vision_agent',...
    input = models.JSONField()
    output = models.JSONField()
    citations = ArrayField(models.URLField(), default=list, blank=True)
    tokens = models.IntegerField(null=True, blank=True)
    created_at = models.DateTimeField(auto_now_add=True)

class Scorecard(models.Model):
    deal = models.OneToOneField(Deal, on_delete=models.CASCADE, related_name="score")
    score = models.IntegerField()
    reasons = ArrayField(models.CharField(max_length=80), default=list, blank=True)
```

---

## 6) Agents

### 6.1 Model

* **GPT‑5** (Responses API) with **Structured Outputs (JSON Schema)** to guarantee machine‑readable results.

### 6.2 Roles & Tools

* **Image Appraiser (Vision)**
  Inputs: top property photos / brochure snippets.
  Output schema: `{condition: A|B|C|D, finish_tier: basic|mid|premium, capex_flags:[], value_add:[], premiums:[], notes}`

* **Market Scout (Browser)**
  Tools: `web_search` (your search provider), `http_fetch` via **BrowserBase** session.
  Allowlist: `.gov`, `.edu`, `census.gov`, `bls.gov`, `huduser.gov`, `hazards.fema.gov`, official city/county domains, broker OMs.
  Output schema: `{laus_trend, permits_summary, code_enforcement_notes, headlines:[{title,url}], citations:[]}`

* **Underwriter (Rules‑first)**
  Tools: `estimate_noi_stabilized`, `dscr_grid`, `suggested_offer`.
  Output schema: `{noi_as_is, noi_stab, cap_as_is, cap_stab, dscr_min, dscr_base, flags:[]}`

* **Ranker**
  Tool: `score(deal, signals)` → `0–100` + reason codes.

---

## 7) Distress Detection (signals)

* **Text**: “as‑is”, “TLC”, “REO”, “short sale”, “auction”, “price reduced”, “motivated seller”, “code violations”.
* **Listing metrics**: DOM outlier, repeated price cuts, low occupancy.
* **Vision**: boarded windows, tarps, roof/parking deterioration, dated interiors.
* **Overlays**: foreclosure events (ATTOM), flood risk (FEMA NFHL).

---

## 8) Enrichment

* **ACS** (income, renter share, trend).
* **FEMA NFHL** (zone code, SFHA flag).
* **Walk Score** (Walk/Transit/Bike).
* **BLS LAUS** (metro/county unemployment trend).
* **HUD FMR** (county/ZIP rent anchors).
* **Rates**: Treasury curve / SOFR → rate scenarios for debt grid.

All API hits are **throttled + cached** where permitted; `MarketSnapshot.sources` stores URLs/timestamps for audit.

---

## 9) Underwriting Method

### As‑is

```
EGI_as_is = (actual rent + other income) – loss_to_lease – concessions – vacancy
NOI_as_is = EGI_as_is – OPEX_as_is – reserves
Cap_as_is = NOI_as_is / Price
```

### Stabilized

* **Rent to market** using **HUD FMR** as a conservative floor; optionally adjust directionality with external trend series; bound agent estimates to a % band around anchors.
* **Occupancy**: normalize to 94–95% (class‑dependent).
* **OPEX**: class/age baseline (e.g., 35–45% of EGI for MF) with **vision‑driven** adjustments (roof/HVAC/parking flags); add reserves.

```
EGI_stab = (Σ units × market_rent_i) × target_occupancy + other_income
NOI_stab = EGI_stab – OPEX_norm – reserves
Cap_stab = NOI_stab / Price
```

### Debt & DSCR

```
LoanAmount = LTV × Price (or SuggestedOffer)
MonthlyPMT = (r/12 × LoanAmount) / (1 – (1 + r/12)^(-n_months))
AnnualDebtService = 12 × MonthlyPMT
DSCR = NOI / AnnualDebtService
```

Test a grid (e.g., LTV 55–70%; rates from Treasury/SOFR + spreads); store **dscr_grid**, **dscr_min**, and **dscr_base**.

### Suggested Offer (cap‑based)

```
SuggestedOffer = NOI_stab / TargetCap
```

---

## 10) Scoring (0–100 default weights)

* **Distress evidence (15)** — text cues, price cuts, vision red flags, foreclosure overlay.
* **Price & relative value (15)** — in $5–20M band, discount vs anchors.
* **Market pulse (15)** — ACS income/pop trend; LAUS direction.
* **Risk (10)** — FEMA SFHA penalties.
* **Building (20)** — condition, finish tier, value‑add/premiums.
* **Underwriting (20)** — cap(as‑is)/cap(stab), **NOI uplift %**, **DSCR_min**.
* **Completeness (5)** — has OM/rent roll/images.

Weights live in config for ablation.

---

## 11) BrowserBase Integration (pattern)

* Create a session (`Browserbase.sessions.create`), connect via Playwright CDP, **visit allowlisted** URLs (city/county planning, permit portals, code enforcement, broker OMs), capture HTML + screenshots, store artifacts to S3, pass HTML to GPT‑5 for concise JSON outputs with **citations**.
* Cap pages/time per deal; log tokens and URLs in **AgentTrace**.

---

## 12) Analysis Packet (Excel + PDF) — **Template Parity**

The system generates a **like‑for‑like analysis** matching your PDF’s sections and line items:

* **Prelim / List Detail** (price, list cap, units, occupancy, renovations, HVAC, year built, rent/ft², comments). Mirrors the **“Prelim”** block and **“List Detail”** on page 1. 
* **Prelim Comp Study** (small comps grid: property, avg rent, rent/ft²) and **PRO‑FORMA GPR** (post‑stabilization unit types, qty, sqft, total monthly/annual GPR, operating revenue lines). Matches **page 1** structure. 
* **Operating Expenses**: named line items (Mgmt Fees, Accounting $750, General Cleaning $1,200, Snow $500, Landscape $1,250, Plumbing $700, etc.), **Total Annual Expense**, and **NOI** — same ordering/labels as **pages 3–4**. 
* **CapEx & Suggested Offer** (target cap % → price). Same subsection shown on pages 3–4. 
* **Financing & Returns**: Cap Rate (CapEx inclusive), Loan Rate, Downpayment %, Closing %, Amortization (360/30 shown), Principal Loan Amount, **Debt Service** (monthly & annual), **Capital Required**, **Cash flow (Annual, Pre‑reserve)**, **Cash‑on‑Cash**, and a multi‑year **Reserves** table — as on **pages 5–6**. 

**Exports**

* **Excel**: mirrors headings & formulas so reviewers can tweak assumptions.
* **PDF**: HTML template → PDF for circulation; includes a **citations** appendix (links gathered by BrowserBase).

---

## 13) API, Tasks, and Config

### REST (internal)

* `POST /api/run` — run for region(s); optional overrides (price band, weights).
* `GET /api/deals?region=Boston_50mi&min=5000000&max=20000000`
* `GET /api/deals/{id}` — enriched detail + underwriting + score + traces.
* `POST /api/deals/{id}/analysis/export?format=xlsx|pdf`

### Celery tasks (illustrative)

* `regions.refresh_centers` → geocoding cache.
* `candidates.fetch` → proactive scan results (bbox prefilter); persist raw → radius filter.
* `candidates.distress_precheck` → text + quick vision.
* `deals.enrich` → ACS/FEMA/WalkScore/LAUS/FMR.
* `deals.vision_pass` → GPT‑5 vision structured tags.
* `deals.market_agent` → BrowserBase allowlisted research (top candidates).
* `deals.underwrite` → NOI(as‑is/stab), DSCR grid, flags.
* `deals.score_and_publish` → scorecard + digest + dashboard.
* `deals.export_analysis` → Excel/PDF packet.

### Configuration

YAML/ENV for:

* Regions (center, radius, types).
* Price band (min/max USD).
* Data providers (keys, toggles).
* Agent models, allowlists, tool limits.
* Underwriting defaults (vacancy, OPEX ratio bands, reserves/unit, LTV & rates grid).
* Scoring weights.

---

## 14) Dashboard

* **List**: filters (region radius, price band, distress flags), columns for Cap(as‑is), Cap(stab), **NOI uplift %**, DSCR_min, flood flag, score.
* **Detail**: images + vision tags, OM link, **MarketSnapshot** values with **citations**, underwriting grid (LTV & rate toggles), **AgentTrace** (URLs, tokens/cost), map pin.
* **Exports**: buttons to download **Excel** (live formulas) and **PDF** (fixed layout).

---

## 15) Observability, Cost, and Guardrails

* Central logging + request IDs; **AgentTrace** per deal (tools used, URLs, tokens).
* Allowlist for BrowserBase; page/time caps; polite throttling.
* API quota management & caching where permitted.
* Secrets via env/secret manager; audited roles in Django admin.
* TOS compliance: avoid prohibited sites; prefer licensed feeds and official APIs.

---

## 16) Evaluation & Ablations

* **Metrics**: Precision@K (Keep), Recall@band, stage‑wise latency, token/API cost/deal.
* **Ablations**:

  * `browser_agent: on/off`
  * `vision: on/off`
  * `underwrite_mode: rules_only | rules_plus_llm`
  * weights variant A/B
* **Labeling**: daily triage (“Keep / Watch / Pass + reason”); log in DB.

---

## 17) Risks & Mitigations

* **Data access** — secure RESO/MLS agreements; start with proactive scan results + ATTOM + auctions.
* **TOS** — BrowserBase only for allowlisted targets; no portal scraping.
* **LLM variability** — enforce **structured outputs**; validate schemas; conservative bounds around rent and OPEX.
* **Costs** — cap agent calls to top‑ranked candidates; cache stats; batch requests.
* **False positives** — keep “reason codes” & citations; easy human override.

---

## 18) Deliverables

* Django app (models, admin, API, dashboard).
* Celery workers & Beat schedules.
* Provider client wrappers (ACS, NFHL, Walk Score, LAUS, FMR, feeds).
* GPT‑5 agent wrappers (vision, market, underwriting).
* BrowserBase integration module.
* Analysis packet templates (Excel + PDF) matching your **Prelim**, **Comp Study/Pro‑Forma GPR/Operating Revenue**, **Operating Expenses**, **CapEx/Suggested Offer**, and **Financing & Returns** sections.  
* Evaluation notebook + dashboards for metrics.

---

## 19) Roadmap (phased)

**Phase A — MVP**

* Ingest proactive scan results (ATTOM/auction coverage).
* Regions & radius filtering (PostGIS).
* Deterministic enrichment (ACS, NFHL, WalkScore, LAUS, FMR).
* Vision tags (structured outputs).
* Rules‑first underwriting + DSCR grid.
* Scoring + basic dashboard + daily digest.
* **Excel/PDF analysis packet** mirroring the template’s sections/labels.  

**Phase B — Source expansion & market agent**

* Add RESO/MLS feed; add auctions (permitted), join with ATTOM foreclosure.
* BrowserBase market scout with allowlists & citations.
* Score calibration by asset class/metro.

**Phase C — Optimization & study**

* Ablations (browser/vision/LLM assist).
* pgvector memory for comps & doc snippets.
* Fine‑tune defaults per metro; export one‑pager PDFs at scale.

---

## 20) Appendix: Key helpers (pseudocode)

**DSCR & payments**

```python
def annual_debt_service(loan_amount, annual_rate, term_months):
    r = annual_rate / 12.0
    n = term_months
    pmt = (loan_amount * r) / (1 - (1 + r) ** (-n))
    return 12.0 * pmt

def dscr(noi, ads):
    return 0.0 if not ads else float(noi) / float(ads)
```

**Suggested offer @ target cap**

```python
def suggested_offer(noi_stabilized, target_cap):
    return 0.0 if not target_cap else float(noi_stabilized) / float(target_cap)
```

**BrowserBase (allowlisted browse & capture)**

```python
def browse_and_capture(urls):
    # create session -> CDP connect -> visit allowlisted -> capture HTML + screenshots
    # return artifacts + store to S3, record URLs in AgentTrace
    ...
```

**Vision (structured outputs)**

```python
# Responses API call with JSON Schema for: condition, finish_tier, capex_flags, value_add, premiums, notes
```

---

### Template references

* **Page 1**: “Prelim / List Detail”, “Prelim Comp Study”, “PRO‑FORMA GPR”, “Operating Revenue” — headings + field names we mirror in the packet. 
* **Pages 3–4**: “Operating Expenses” (line items), “NOI”, “Cap Ex Item(s)”, “Pro Forma Cap % / Suggested Offer”. 
* **Pages 5–6**: “Financing & Returns” (Cap Rate incl. CapEx, Loan Rate, Downpayment, Closing Costs, Amortization, Debt Service, Capital Required, Cash flow, Cash‑on‑Cash, Reserves). 

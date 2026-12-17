# Sovereign Risk Lab — Methodology

This is the methodology as written and approved **before** any code was written, plus the revisions made
during implementation (Phase Two's index was revised twice after source verification; both revisions and
the reasons for them are recorded below). Where this document and the code differ, `README.md` describes
what the code currently does.

## Phase One — Currency & Inflation Risk Model (Approved 2026-09-08)

### Scope
First model in `sovereign-risk-lab`: a comparative currency and inflation risk model for Zimbabwe, Kenya, and Malawi. Companion African football transfer economy model is phase two, in the same repo.

### Redenomination handling
Zimbabwe has redenominated twice this decade (RTGS$ → ZWL 2019, ZWL → ZiG April 2024). Pre/post-2024 series are NOT spliced into a synthetic continuous series — the break is flagged explicitly in the data and in the charts.

### Metrics tracked (per country)
1. Headline inflation (YoY CPI %, annual; monthly where feasible)
2. Inflation volatility — coefficient of variation of annual YoY inflation over a trailing window (chosen over monthly IMF IFS/SDMX for robustness — documented as a deliberate simplification, extensible later)
3. Official exchange rate (local currency per USD)
4. Parallel/black-market exchange rate (materially present for Zimbabwe only)
5. Currency risk premium = (parallel − official) / official × 100
6. Currency devaluation/redenomination events (discrete, dated event log)
7. Central bank policy rate — level and change history
8. FX reserves — total USD, and reserve adequacy in months of import cover
9. External debt — total stock and debt/GDP
10. IMF program status — categorical (none / SMP / ECF / EFF / RSF), plus arrears status

### Composite Currency Stability & Sovereign Risk Index (CSRI)
Weighted composite of min-max normalized (0-100, direction-adjusted so 100 = most stable) sub-indicators, following the building-block approach used by established country risk indices (Institutional Investor Country Credit, Euromoney Country Risk):

| Component | Weight |
|---|---|
| Inflation level & volatility | 25% |
| FX spread (official vs parallel) | 20% |
| Reserve adequacy (months import cover) | 20% |
| External debt/GDP | 15% |
| Policy rate volatility | 10% |
| IMF program/qualitative risk flag | 10% |

Weights are a disclosed judgment call, stated as an assumption/limitation in the README, not a derived standard.

**Revision (2026-12-02) — FX spread scoring.** Changed from min-max to a fixed scale, because only Zimbabwe has a parallel-rate series and min-max over one value returned a flat 50 midpoint that ignored the measured premium. New rule: `score = 100 × (50 − premium%) / 50`, clipped to 0–100, anchored on the start of Reinhart's (2002) "high" premium tier (≥ 50%). Weights unchanged. Sanity check: validate the ranking against an external reference (sovereign credit ratings / EMBI-type spreads) before trusting the model.

### Data sources

| Metric | Source | Access |
|---|---|---|
| CPI/inflation (annual) | World Bank `FP.CPI.TOTL.ZG`; IMF DataMapper `PCPIPCH` | Programmatic |
| Official exchange rate | IMF IFS (SDMX); central bank sites | Mixed — IMF IFS programmatic, central banks mostly manual |
| Parallel rate (Zimbabwe) | ZimRate API (zimrate.com) | Programmatic — third-party unofficial aggregator, labeled as such |
| Parallel rate (Kenya, Malawi) | — | Manual/N/A — no reliable programmatic source found |
| Devaluation/redenomination events | IMF Article IV reports, central bank announcements | Manual, cited CSV |
| Central bank policy rate | RBZ, CBK, RBM press releases | Manual, cited CSV — no public API found |
| FX reserves | World Bank `FI.RES.TOTL.CD`, `FI.RES.TOTL.MO` | Programmatic |
| External debt | World Bank International Debt Statistics API | Programmatic |
| IMF program status | IMF press releases | Manual, cited |

### Architecture
`raw/` (manual uploads, each source+date recorded) → `scripts/ingest_*.py` (API pulls) → `scripts/process.py` (cleaning, normalization, index calc) → `data/processed/*.json` → frontend (reads processed JSON only, no logic in HTML/JS).

## Phase Two — African Football Transfer Economy Model (Approved 2026-09-09, index revised twice on 2026-09-09 after source verification and implementation)

### Scope
Africa-wide analysis of player export economics — every country with material outbound transfer activity — with Zimbabwe, Kenya, and Malawi retained as explicit named comparators throughout, even where their export volumes are small. That thinness is itself an honest finding to state, not a gap to paper over: CIES's own expatriate-tracking report does not mention any of the three at all.

Transfer fees, wages, and player-development payments are treated as an "invisible export," the same lens phase one used for currency and reserves. The original intent was to quantify how much value an exporting country *captures* versus how much leaks to intermediaries — but source verification found that isn't measurable at country-of-origin level with real data, so that question is now addressed narratively, not by a scored index component.

Deliberately out of scope: a player-valuation or scouting predictive model. That's a different skillset (performance-based ML) and would break the macro/political-risk throughline that ties both phases together.

### Source verification findings (2026-09-09)
Before building the index, each proposed data source was checked directly:
- **World Bank GDP (`NY.GDP.MKTP.CD`) and remittances (`BX.TRF.PWKR.CD.DT`)** — confirmed live and working (e.g. Zimbabwe GDP $41.5bn, Kenya $120.4bn, Malawi $11.3bn, 2024). Used only for comparator-country context, not as an index input.
- **CIES Football Observatory Monthly Report 100** ("Football Expatriates 2020–2025") — real, current, country-level expatriate counts for five African nations: Nigeria 926, Ghana 677, Senegal 511, Côte d'Ivoire 484, Cameroon 327 (2020–2025 totals). Zimbabwe, Kenya, Malawi are absent from it entirely. **On closer read of the full report** (done while implementing the pipeline): only Nigeria gets a year-by-year trend (2020: 319 → 2025: 500) and a destination breakdown (top 5: Czech Republic 65, Turkey 59, Israel 53, Portugal 53, Slovakia 52 — notably none are "Big 5" European leagues). Ghana, Senegal, Côte d'Ivoire, and Cameroon appear only as a single 2020–2025 aggregate total, with no trend or destination data at all. This was not visible from the initial summary-level review and changes what the index can honestly compute (see FEFI below).
- **FIFA Global Transfer Report 2025 / Football Agents Report 2025** — publish global and confederation-level transfer volume and agent-fee totals, but CAF's agent-fee figure (USD 70.3k across 13–14 transfers in 2025, vs. UEFA's $842.3m) appears to measure fees paid by CAF-side *engaging* clubs, not commission taken from departing African players — the wrong side of the transaction for a "leakage on export" metric, and too small a sample to index on regardless.
- **Solidarity mechanism / training compensation** — no current, country-level annual data published anywhere found. The only concrete figure is historical: a 2020 Asser International Sports Law Blog analysis of FIFA's own 2018–2019 reporting found only 19.3% of solidarity contributions owed globally ($351.5m) were actually paid, with CAF federations filing disproportionately few disputes relative to transfer volume. Six years old, global not per-country — usable as cited historical context, not as an index input.
- **Named case-study transfers** — verified real individuals with real clubs: Zimbabwe (Marvelous Nakamba/Luton Town, Tawanda Chirewa/Wolves, Jordan Zemura/Udinese, Phila Kadewere/Nantes), Kenya (Collins Sichenje/Charlton Athletic — real €1.9m fee from FK Vojvodina, Job Ochieng/Real Sociedad, Suleiman Okwaro/Stade de Reims, Amos Wanjala/Valencia academy), Malawi (John Banda & Schumacher Kuwali/UD Songo Mozambique, Charles Petro/Sheriff Tiraspol Moldova). One name surfaced for Malawi ("Rayane Hamidou"/Al-Tai) did not read as verifiably Malawian against the other sources and is excluded pending independent confirmation.

### Metrics tracked
**Indexed (systematic, comparable across the five countries with real CIES figures):**
1. Expatriate volume — 2020–2025 aggregate count, CIES Monthly Report 100

**Case-study only (real, but available for one country, not comparable across the set):**
2. Nigeria's year-by-year expatriate trend and top-5 destination countries — CIES Monthly Report 100

**Narrative only (real, but case-study-level or historical, not a systematic annual series — presented as context, never forced into the index):**
3. Named transfer fees for individual case-study players (Zimbabwe/Kenya/Malawi), where publicly known
4. GDP and remittance inflows (World Bank) for Zimbabwe/Kenya/Malawi — shown for economic scale/context, not as a computed ratio against a fabricated income figure
5. The 2018–2019 solidarity-mechanism compliance gap and CAF dispute-filing disparity, explicitly dated and flagged as historical/global
6. FIFA's 2025 confederation-level agent-fee breakdown, flagged with the engaging-club-side caveat above

### Football Export Footprint Index (FEFI)
Renamed from the originally-approved "Export Value Capture Index." First revision (after initial source verification) kept two components — expatriate volume and destination concentration — at 60/40. **Second revision, after implementing the pipeline and reading the full CIES report rather than a summary:** destination-concentration data turns out to exist for only one of the five countries (Nigeria), so it cannot be a comparable index component at all. Rather than approximate it from one country's partial data, FEFI is now a single-component index:

| Component | Weight |
|---|---|
| Expatriate volume (2020–2025 total) | 100% |

Computed only for the five countries with a verified figure: Nigeria, Ghana, Senegal, Côte d'Ivoire, Cameroon. Zimbabwe, Kenya, and Malawi are not scored (not scored as zero either) — they're absent from the index by design, covered instead through case-study transfers and World Bank macro context. `football/scripts/config.py`'s `FEFI_WEIGHTS` is kept as a dict specifically so a second component can be added later without changing call sites, if a broader destination-level source is found.

Sanity check (automated in `football/tests/test_process.py` and `football/scripts/process.py`'s `run_sanity_checks`): Nigeria must rank first, since it has the highest sourced total (926) of the five.

### Known limitations (stated upfront in the README)
- FEFI measures export *volume*, not export *footprint* in any richer sense (destination spread, value capture) — both were planned and both were dropped after verification found no comparable data source.
- Transfer data for Zimbabwe, Kenya, and Malawi is genuinely thin — expect named case studies, not volume statistics, for these three; they do not appear in CIES's expatriate tracking at all.
- CIES publishes annually with a lag, so this model refreshes yearly, not weekly like phase one's currency pipeline.
- No aggregate, country-of-origin transfer *income* series exists in any source found — only individual named transfer fees. This is stated as a hard data-availability limit, not something to approximate.

### Data sources

| Metric | Source | Access |
|---|---|---|
| Expatriate volume (5 countries), Nigeria trend + destinations | CIES Football Observatory Monthly Report 100 | Manual, cited PDF |
| Named case-study transfer fees (Zimbabwe/Kenya/Malawi) | Club/league press coverage, cited per player | Manual, cited |
| GDP, personal remittances (comparator context only) | World Bank `NY.GDP.MKTP.CD`, `BX.TRF.PWKR.CD.DT` | Programmatic |
| Historical solidarity-mechanism compliance | FIFA Global Transfer Market Report 2019, via Asser Int'l Sports Law Blog (2020) | Manual, cited, explicitly dated as historical |
| 2025 confederation agent-fee breakdown | FIFA Football Agents Report 2025 | Manual, cited, engaging-club-side caveat noted |

### Architecture
Same pattern as phase one — raw (manual, cited) → `football/scripts/process.py` (cleaning, normalization, index calc) → `football/data/processed/*.json` → frontend (reads processed JSON only) — housed in a `football/` directory in the same `sovereign-risk-lab` repo.

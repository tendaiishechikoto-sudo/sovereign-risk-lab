# Sovereign Risk Lab — Currency & Inflation Risk Model

A comparative currency stability and sovereign risk model for **Zimbabwe, Kenya, and Malawi**. Three countries I've lived in, built on live IMF and World Bank data, plus cited manual research where no live API exists. Part one of a two-part portfolio project — part two, an African football transfer-economy model, is built, tested, and live in [`football/`](football/) ([dashboard](https://tendaiishechikoto-sudo.github.io/sovereign-risk-lab/football/frontend/)).


## What this is, in one sentence

A Python pipeline pulls live inflation, FX reserve, and external-debt data from the World Bank and IMF, pulls a live Zimbabwe official-vs-parallel FX rate from a third-party aggregator, combines it with a small, explicitly-cited set of manually-researched figures (central bank policy decisions, devaluation events, IMF program status, none of which is exposed by any public API), computes a disclosed-weight composite risk index, and renders all of it in a dependency-light, hand-built dashboard.

## Live dashboard

- Phase one — currency & inflation risk: https://tendaiishechikoto-sudo.github.io/sovereign-risk-lab/frontend/
- Phase two — football transfer economy: https://tendaiishechikoto-sudo.github.io/sovereign-risk-lab/football/frontend/

GitHub Pages' classic "deploy from a branch" option only serves the repo root or a `/docs` folder — it can't point at `/frontend` directly, so this repo deploys via the Actions-based method instead (`.github/workflows/pages.yml`), which publishes the whole repo as-is.

**One-time setup:** in the repo on GitHub, go to Settings → Pages → Source → **GitHub Actions** (not "Deploy from a branch"). After that, every push to `main` redeploys automatically. The dashboard will be at:

```
https://tendaiishechikoto-sudo.github.io/sovereign-risk-lab/frontend/
```

(Note the `/frontend/` at the end — that's where `index.html` actually lives.)

The dashboard reads `data/processed/*.json`. That directory ships **empty** (see below) — it is populated either by running the pipeline yourself or by the scheduled GitHub Action, and `pages.yml` also redeploys automatically right after `refresh-data.yml` commits new data.

## Why `data/processed/` is empty in this repo

This project's non-negotiable is *never present fabricated or placeholder data as if it were real*. `data/processed/*.json` is generated output, not source material, and it depends on live network calls to the World Bank, IMF, and ZimRate at the moment the pipeline runs — so it isn't checked in as a static snapshot pretending to be current.

Two ways to populate it:

1. **Run it yourself:** `python scripts/process.py` (needs outbound network access to `api.worldbank.org`, `imf.org`, and `zimrate.com`).
2. **Let CI do it:** `.github/workflows/refresh-data.yml` runs the pipeline weekly and commits the refreshed JSON automatically, so the published dashboard stays current without manual upkeep.

Until either has run at least once, opening `frontend/index.html` shows an explicit "no processed data found" banner instead of blank charts or invented numbers.

## Architecture

```
raw/manual/*.csv  ──┐
                     ├──►  scripts/process.py  ──►  data/processed/*.json  ──►  frontend/ (reads JSON only)
World Bank API    ──┤        (pandas/numpy)
IMF DataMapper API ─┤
ZimRate API        ─┘
```

- `scripts/config.py` — single source of truth for country codes, indicator codes, index weights, file paths.
- `scripts/ingest_worldbank.py`, `ingest_imf_datamapper.py`, `ingest_zimrate.py` — live API pulls. Each raises a clear `DataFetchError` on any network failure or unexpected response shape; nothing here silently falls back to 0 or a cached guess.
- `scripts/ingest_manual.py` — loads and *validates* `raw/manual/*.csv`: every row must carry a `source_url` and `date_retrieved`, or the loader refuses to proceed.
- `scripts/process.py` — cleans/aligns the data, computes derived metrics, computes the composite index, runs sanity checks, writes `data/processed/*.json`.
- `frontend/index.html` + `style.css` + `script.js` — presentation only. No business logic; every number on screen comes from a JSON file. No charting library — the charts are hand-built inline SVG (see `references` note below on why).
- `tests/` — pytest unit tests for the calculation logic (offline, deterministic fixtures) and for the ingestion scripts' JSON parsers (offline, using a real captured ZimRate payload plus schema-accurate World Bank/IMF fixtures).

## Methodology

Full methodology (metrics tracked, why each one, composite index formula, data-source table) was written and approved *before* any code was written — see [`methodology.md`](methodology.md) in this repo. Summary:

### Metrics tracked per country

Headline inflation, inflation volatility (coefficient of variation over a trailing window — computed on the annual series, not monthly IMF IFS/SDMX data; see "Known simplifications" below), official exchange rate, parallel-market exchange rate (Zimbabwe only), currency risk premium, currency devaluation/redenomination events, central bank policy rate decisions, FX reserves (USD and months-of-import-cover), external debt / GDP, IMF program status.

### Composite Currency Stability & Sovereign Risk Index (CSRI)

A weighted blend of sub-indicators scored 0–100 (higher = more stable) — the same building-block approach used by established country-risk indices such as Institutional Investor Country Credit ratings. Most components are min-max normalized across the three countries; the FX spread is the exception (see below):

| Component | Weight |
|---|---|
| Inflation level & volatility | 25% |
| FX spread (official vs. parallel) | 20% |
| Reserve adequacy (months import cover) | 20% |
| External debt / GDP | 15% |
| Policy-rate volatility | 10% |
| IMF program / qualitative risk flag | 10% |

**How the FX spread is scored.** Only Zimbabwe has a measurable parallel rate, so min-max (which ranks countries against each other) has nothing to rank against. The spread is therefore scored on a **fixed scale**: `score = 100 × (50 − premium%) / 50`, clipped to 0–100. A 0% premium (a unified market) scores 100, and 50% or more scores 0. The 50% end point is where Reinhart (2002) puts the start of the "high" parallel-premium tier (low < 10%, moderate 10–50%, high ≥ 50%; [MPRA 13194](https://mpra.ub.uni-muenchen.de/13194)). The straight line between the two end points is a disclosed judgment call. Zimbabwe's ~19% premium (moderate tier) currently scores about 61. Before this change, a single-country component fell back to a flat 50 whatever the premium, so the score did not respond to the data.

**These weights are a disclosed judgment call, not a derived statistical result.** When a component can't be computed for a country (e.g. no live parallel-market rate for Kenya or Malawi — see below), it is *excluded and the remaining weights renormalized*, with the exclusion and its reason recorded in the output JSON and surfaced in the dashboard's methodology section — never silently treated as zero.

### Data provenance — programmatic vs. manual

| Metric | Source | Access |
|---|---|---|
| CPI / inflation | World Bank `FP.CPI.TOTL.ZG`; IMF DataMapper `PCPIPCH` (cross-check) | Programmatic |
| FX reserves, reserve adequacy | World Bank `FI.RES.TOTL.CD`, `FI.RES.TOTL.MO` | Programmatic |
| External debt, GDP | World Bank `DT.DOD.DECT.CD`, `NY.GDP.MKTP.CD` | Programmatic |
| Zimbabwe official & parallel FX rate | [ZimRate](https://zimrate.com/api-docs) | Programmatic — **third-party aggregator, not an RBZ figure**; see provenance note below |
| Kenya / Malawi parallel FX rate | — | Not available — no programmatic source identified during methodology research; field is `null` with a stated reason, not fabricated |
| Currency devaluation/redenomination events | IMF Article IV reports, central bank announcements | Manual, cited — `raw/manual/devaluation_events.csv` |
| Central bank policy rate decisions | RBZ / CBK / RBM press releases | Manual, cited — `raw/manual/policy_rate_decisions.csv`. **This is a curated set of key decisions, not a complete series** — none of the three central banks publishes a queryable rate-history API. |
| IMF program status | IMF press releases | Manual, cited — `raw/manual/imf_program_status.csv`. One row (Kenya) is explicitly flagged as needing re-verification rather than asserted as current — see the file. |

Every manual row carries a `source_url` and `date_retrieved`; `scripts/ingest_manual.py` refuses to load a row missing either.

**ZimRate provenance note:** ZimRate tags one of its upstream sources `official_api`, but that source is a generic exchange-rate API's USD/ZWG quote — not a direct scrape of the Reserve Bank of Zimbabwe's own published rate (RBZ has no public API). The dashboard labels this explicitly rather than presenting it as an RBZ figure. Its `parallel_market` tag aggregates informal/street-rate price checks.

### Known simplifications (disclosed, not hidden)

- **Inflation volatility is computed on the annual series** (coefficient of variation over a trailing 5-year window), not monthly IMF IFS/SDMX data. Monthly IFS access requires the heavier `sdmx1` client and a different, less standardized query pattern; the annual measure is simpler, more robust, and still a defensible statistic — but it's coarser. Swapping in monthly data is a natural extension (see `scripts/ingest_imf_datamapper.py` docstring).
- **Zimbabwe's currency redenomination is not spliced into one continuous series.** RTGS$ (2019) → ZWL → ZiG (April 2024) are treated as a discontinuity, flagged in the event log, not smoothed over.
- **The composite index weights are a stated assumption**, not fitted or derived. A hiring manager should be able to disagree with them — that's why they're in `config.py` as a named constant and printed in the dashboard's methodology section, not buried in a formula.
- **The IMF DataMapper cross-check can be unreachable when the pipeline runs on GitHub Actions (or other cloud CI).** `imf.org` sits behind an Akamai edge that, in practice, sometimes blocks requests from cloud/datacenter IP ranges outright — this is access control on IMF's end, not a bug in the ingestion code (confirmed by fetching the same URL successfully from a different network path). Because this series is explicitly a *cross-check* — reported alongside, but never merged into, the World Bank-sourced inflation figures that actually drive the CSRI and panel charts (see `scripts/ingest_imf_datamapper.py` docstring) — `scripts/process.py` treats a failure here as non-fatal: it records `imf_datamapper_crosscheck.json` as `{"available": false, "reason": "..."}` and surfaces the failure in `meta.json`'s `sanity_check_warnings` (rendered in the dashboard's methodology section), rather than either crashing the whole run or silently omitting the gap.
- **The live Zimbabwe FX snapshot (ZimRate) can be unreachable from cloud CI for the same reason as the IMF cross-check above** — the same access-control pattern (reachable from a normal network path, blocked from GitHub Actions runner IPs) has been observed against `zimrate.com`. Unlike the IMF series, this one *is* a real CSRI input (`fx_spread`, 20% weight) and drives the dashboard's dedicated Zimbabwe FX panel, so it can't just be dropped silently. Instead, a failed fetch is handled with the exact same pattern already used for Kenya/Malawi's missing parallel-market data: `raw_components["ZWE"]["fx_spread_pct"]` is set to `null`, an explicit reason is recorded in `components_excluded_reasons`, the CSRI weights are renormalized over the remaining components for that run, `zwe_fx_detail` in `latest_snapshot.json` becomes `{"available": false, "reason": "..."}`, the gap is surfaced in `meta.json`'s `sanity_check_warnings`, and the frontend's FX panel renders an explicit "unavailable this run" message instead of crashing on missing fields or showing a stale number.

## Running it

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# Validate manual data (no network needed)
python scripts/ingest_manual.py

# Run the full pipeline (needs network access to worldbank.org, imf.org, zimrate.com)
python scripts/process.py

# Then open frontend/index.html in a browser (or serve it: python -m http.server, from the repo root)
```

## Testing

```bash
pytest tests/ -v
```

24 tests, all offline: calculation-logic tests (normalization, index math, exclusion handling — including a regression test for a real bug caught during development, where a blank CSV cell serialized as an invalid bare `NaN` in the JSON output and broke `JSON.parse` in the browser even though Python's own `json` module tolerated it; and a regression test for the ZimRate cloud-CI outage described above, asserting a failed fetch degrades to an excluded, renormalized component rather than crashing or fabricating a value) and ingestion-parser tests against fixture JSON, one of which is a real captured ZimRate API response.

## Limitations

- This is a portfolio project, not investment or policy advice.
- The composite index's weighting is a disclosed judgment call (see Methodology).
- Manual data (policy rates, devaluation events, IMF status) is a curated snapshot, current as of the `date_retrieved` on each row — re-verify before relying on it, especially IMF program status, which changes on the IMF Executive Board's own schedule.
- No monthly inflation series (see Known simplifications).
- Kenya and Malawi have no parallel-market FX field populated — not because it doesn't matter, but because no reliable programmatic source was found for either during methodology research.
- **That gap cuts against the ranking, not just the coverage.** The FX spread component (20% weight) is only scored where a premium can be measured, which today means Zimbabwe alone. But Malawi has the largest official–parallel gap of the three: the IMF's 2025 Article IV staff report puts it at around 100% (IMF Country Report No. 25/226; see the [IMF press release](https://www.imf.org/en/news/articles/2025/07/22/pr25261-malawi-imf-executive-board-concludes-2025-article-iv-consultation), which names the wide official–parallel spread as a driver of inflation), and an IFPRI/National Planning Commission policy note (Feb 2026) estimates about 140% ([MaSSP Policy Note 56](https://massp.ifpri.info/2026/02/26/policy-note-56-does-malawis-exchange-rate-regime-keep-prices-low-evidence-and-policy-implications/)), against Zimbabwe's live ~19%. Because missing components are excluded and the remaining weights renormalized, Malawi is never penalised for that premium, which is one reason it ranks most stable. These published estimates are cited here as context only; they are not fed into the index, because one-off report figures are not a comparable, refreshable series.

## Phase Two — African Football Transfer Economy Model

**Status: data pipeline and frontend built and tested.** See [`methodology.md`](methodology.md) for the full approved methodology and the source-verification trail behind every decision below.

Lives in `football/`, mirroring this repo's own architecture: `football/raw/manual/*.csv` (cited, dated) → `football/scripts/process.py` → `football/data/processed/*.json` → `football/frontend/` (reads JSON only). Same non-negotiables as phase one: no fabricated numbers, no silent failure, every manual figure sourced and dated.

The dashboard is reachable at `https://tendaiishechikoto-sudo.github.io/sovereign-risk-lab/football/frontend/` once GitHub Pages has deployed (same Actions-based deploy as phase one — see below). It deliberately reuses phase one's `frontend/style.css` rather than forking a copy (one design system for the whole lab); football-only styles and a five-country categorical palette (Nigeria/Ghana/Senegal/Côte d'Ivoire/Cameroon) are appended in `football/frontend/style.css`, loaded second. Each dashboard links to the other in its header.

**What it actually measures right now:** a **Football Export Footprint Index (FEFI)** — expatriate player volume (2020–2025), sourced from CIES Football Observatory Monthly Report 100 — for the five African nations that report gives a real, sourced figure for: Nigeria, Ghana, Senegal, Côte d'Ivoire, Cameroon. Zimbabwe, Kenya, and Malawi are not tracked by CIES at all; rather than score them as zero, they're covered separately through named case-study transfers (real players, real clubs, one real transfer fee — Collins Sichenje's €1.9m move to Charlton Athletic) and World Bank GDP/remittance context, with an explicit statement that no aggregate transfer-income series exists for them.

**What was originally planned but dropped after verification, and why:**
- A "value capture vs. leakage" score (agent commissions, FIFA solidarity/training-compensation payments) — no current, country-level data exists anywhere found. What's real is kept as cited narrative context (`value_capture_context.json`): FIFA's 2025 confederation agent-fee breakdown (CAF: USD 70.3k across 13–14 transfers, likely the wrong side of the transaction for an export-leakage metric) and a historical 2018 solidarity-mechanism compliance figure (19.3% of amounts owed actually paid, per a 2020 legal-scholarship analysis of FIFA's own reporting).
- A "destination concentration in Big-5 leagues" score — the source report gives this breakdown for only one African nation (Nigeria), so it can't be computed comparably across the index. Nigeria's real destination data (top 5: Czech Republic, Turkey, Israel, Portugal, Slovakia — notably *none* in a Big-5 league) is kept as a standalone case study instead of being generalized.

Run it the same way as phase one:

```bash
cd football
python scripts/ingest_manual.py   # validate manual data, no network needed
python scripts/process.py         # full pipeline (needs network access to worldbank.org)
pytest tests/ -v                  # 10 tests, all offline
```

**Next steps:** broadening FEFI's country coverage or destination-concentration data if a fuller source is found; a `refresh-football-data.yml` run against real GitHub Actions network access (the World Bank comparator pull is blocked in this project's development sandbox, not on Actions runners — see `/methodology.md`).

## License

MIT — see [`LICENSE`](LICENSE).

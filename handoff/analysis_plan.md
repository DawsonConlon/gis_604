# GIS 604: Emergency Response GIS Analysis, CSV Only (Databricks + Multi-Agent)

## >>> IMMEDIATE SCOPE (this session) <<<
Only these three things. Then stop and regroup to plan the analysis build.
1. **Databricks setup.** One-time setup steps 1–8 below (CLI install, browser login by Dawson, verify access, schemas + Volume, CSV upload, git init + private GitHub repo after confirmation, Git folder link by Dawson, Python 3.12 venv).
2. **`handoff/`** folder for any AI picking up the project:
   - `handoff/README.md`: what the project is, current state, how to run things, next steps.
   - `handoff/data_profile.md`: the CSV facts and cleaning rules.
   - `handoff/environment.md`: Databricks workspace layout, CLI profile, repo, Python env.
   - `handoff/decisions.md`: settled decisions and why.
   Updated at the end of every work session.
3. **`lab_notebook/`**, a dated chronological log of everything done, every human decision Dawson made (quoted where possible), and what was rejected and why. One file per session (`lab_notebook/2026-12-07.md`) plus `lab_notebook/README.md` explaining the format.
   Today's entry covers: profiling, the enrichment sources found and verified then deferred by Dawson, no GitHub skills, the timezone discovery, CSV-only scope, Free Edition, Agent SDK, CLI access, and GitHub Git folder.

Everything below is the agreed analysis plan for later. It is not built this session.

## Context
Dawson wants to build GIS skills with industry-standard tools and learn multi-agent orchestration.
Input: `~/Downloads/combined_city_calls.csv` only (no outside datasets for now; enrichment is a later phase).
Runs in **Databricks Free Edition**. Agents run with the **Claude Agent SDK (Python)**. Repo: `/Users/dawsonconlon/coding/claude_code/gis_604` (empty). No GitHub skills will be installed.

## What the CSV is (fully profiled 2026-12-07)
One row = one call: `city, dispatch_datetime, arrival_datetime, response_time (s), final_call_type, latitude, longitude`.
3,004,527 rows across all of 2025. `response_time = arrival - dispatch` on 100% of rows.

| | NYC | SF | Seattle | Waterloo |
|---|---|---|---|---|
| Rows | 2.45M | 273K | 176K | 106K |
| Service | Police | **Fire/EMS** | Police | Police |
| Median / p90 | 11 min / 1.9 h | 4.6 / 16 min | 35 min / 4.7 h | 10 / 40 min |
| 60 s or less (self-initiated) | 16% | 2% | 3% | 17.5% |
| Call types | 476 | 30 | 187 | 82 |

**Cleaning rules this forces:**
1. Timestamps are **local time mislabeled `Z`**. Volume is lowest at 04–05 and peaks midday in every city. Strip the `Z`; don't convert.
2. Drop 1 duplicate. Drop bad coordinates with a per-city bbox: Waterloo's 407 rows at (0, −85.49) plus about 50 more just outside a city (about 0.02% total).
3. Flag rows over 24 h as `is_outlier` and leave them out of medians.
4. Tag self-initiated call types (e.g. "VISIBILITY PATROL: DIRECTED", "PROACTIVE INITIATIVE") and exclude them from response-time stats. They stay in workload/density maps.
5. SF is fire/EMS and the others are police, so **cross-city comparisons use city-relative metrics only**.
6. Coordinates are snapped to block or intersection points, so analysis is done on **H3 hexagons**, not raw points.

## The analyses (all from the CSV)
Each one teaches a standard GIS technique and answers a real question.

| # | Question | GIS technique | Tools |
|---|---|---|---|
| 1 | Where do calls happen and where are responses slow? | **Hexagonal binning** (H3 res 8, about 0.7 km²): call density, median and p90 response per hex | Databricks H3 SQL, Kepler.gl maps |
| 2 | Are slow areas clustered or random? | **Spatial autocorrelation**: Global Moran's I per city | PySAL `esda`, H3 k-ring weights |
| 3 | Exactly where are the statistically significant slow/fast zones? | **Hot spot analysis**: Getis-Ord Gi* (FDR-corrected) plus Local Moran's I (LISA) clusters and outliers | PySAL `esda` |
| 4 | Do hot spots move by time of day or season? | **Space-time analysis**: Gi* by time block (night/morning/afternoon/evening) and by month, with a Mann-Kendall trend test per hex (an open-source "Emerging Hot Spot Analysis") | PySAL, `pymannkendall` |
| 5 | Is the city's demand center shifting through the day? | **Central tendency and dispersion**: mean center and standard deviational ellipse by hour | GeoPandas/NumPy |
| 6 | Which call types drive slow areas? | **Spatial composition**: call-category mix per hex, and whether slow hot spots are just low-priority calls (compare Gi* across categories) | Spark SQL + call-type map |
| 7 | Which city delivers the most *spatially even* service? | **Cross-city benchmarking** with relative metrics: Gini of hex medians, p90/p50 ratio, share of hexes in hot spots | Spark SQL |

Out of scope for now (later, with enrichment): demographics/equity regression, neighborhood boundaries, station drive-times.

## Pipeline in Databricks (medallion layout)
Catalog `workspace` (Free Edition default), schemas `gis604_bronze / gis604_silver / gis604_gold`, Volume `gis604_bronze.raw` for the CSV. (Table names below drop the `gis604_` prefix for brevity.)
```
notebooks/
  00_setup_ingest.py     CSV -> bronze.calls (raw, as-is)
  01_silver_clean.py     rules 1-6 above -> silver.calls (+ geom st_point, h3 res 7/8/9, local hour/dow/month)
  02_call_type_map.py    loads reviewed reference/call_type_map.csv -> silver.call_types
  03_hex_metrics.py      analysis 1 -> gold.hex_metrics
  04_hotspots.py         analyses 2+3 -> gold.morans, gold.hotspots
  05_space_time.py       analysis 4 -> gold.hotspots_by_time, gold.hex_trends
  06_centers_ellipses.py analysis 5 -> gold.centers_by_hour
  07_composition.py      analysis 6 -> gold.hex_call_mix, gold.hotspots_by_category
  08_cross_city.py       analysis 7 -> gold.city_benchmarks
  09_data_quality.py     row reconciliation -> gold.data_quality
src/gis604/              pure Python (cleaning rules, H3 weights, Gi* wrappers), unit tested locally
tests/                   pytest on small fixtures
```
Heavy work (3M rows) stays in Spark SQL with H3. PySAL runs on hex-level aggregates pulled to pandas. Those are only thousands of rows per city, so it's fast on Free Edition serverless.

## Multi-agent orchestration (Claude Agent SDK, run locally)
**Rule: notebooks do the math, agents do the interpretation.** Agents never compute statistics from raw data; every number they cite must come from a gold table.

**Agent 0, call-type classifier (runs first, one time).** Drafts `reference/call_type_map.csv` for all 775 types: category (medical, fire, violent, property, traffic, disturbance, proactive, admin, other), priority tier, and `self_initiated`. **You review it before it's used.** This is a small, safe first agent task.

**Main analysis run (after the gold tables exist):**
```
                 Lead orchestrator (claude-opus-5-5)
         reads gold.data_quality, plans, dispatches in parallel
   ┌──────────┬──────────┬──────────┬──────────┬──────────┐
 Data QA   Hot spot  Space-time  Composition  Cross-city
 analyst   analyst    analyst     analyst      analyst
   └──────────┴──────────┴────┬─────┴──────────┴──────────┘
                    structured findings (JSON)
                              │
                     Lead drafts one report
                              │
              Critic/verifier re-checks every number
          (fail -> lead revises; max 2 rounds) -> final report
```
- **Tools the agents get:** `query_gold(sql)` is read-only, `SELECT` only on schema `gold`, via the Free Edition SQL warehouse. `view_map(name)` looks at the rendered map PNGs. That's all. No write access.
- **Each specialist returns** a list of `{claim, evidence_sql, value, confidence, caveats}`. This is what makes merging consistent and every claim traceable.
- **The critic** re-runs each `evidence_sql` and rejects any claim whose number doesn't match. It also enforces the standing caveats: SF is fire/EMS, and self-initiated calls are excluded.
- **Output:** `reports/emergency_response_gis_report.md` (plus HTML) with maps embedded, a methods section, and the critic's pass log.
- **Cost:** a few dollars per full run on Opus 5.5. Auth is `ant auth login` or `ANTHROPIC_API_KEY`.

## How it runs (decided: CLI access + GitHub Git folder)
- **Code** lives in `gis_604` on the Mac and is pushed to GitHub. Databricks has a **Git folder** linked to that repo, so you can open every notebook in the web UI like Jupyter.
- **I run things** through the Databricks CLI on your Mac. Each command asks for your approval.
  - Push code, then `databricks repos update` pulls the latest code into the Git folder.
  - `databricks jobs submit` runs a notebook on serverless compute.
  - I check results by querying tables with the SQL Statement Execution API (`databricks api post /api/2.0/sql/statements`).
- **You** open Databricks to look at the notebooks, Kepler.gl maps and tables after each run.
- **Data** lives in Unity Catalog. Free Edition's default catalog is `workspace`, with schemas `gis604_bronze / gis604_silver / gis604_gold` and a Volume `gis604_bronze.raw` for the CSV.
- **Agents** run on the Mac (Python 3.12). They read gold tables through the SQL warehouse and call Claude.

### One-time setup (current state: no Databricks CLI, Python 3.9.6, Homebrew yes, `gh` signed in as DawsonConlon)
1. **You:** sign up for Databricks Free Edition in the browser and send me the workspace URL.
2. **Me:** `brew tap databricks/tap && brew install databricks`.
3. **You:** `! databricks auth login --host <workspace-url>` (opens the browser). The token is saved in `~/.databrickscfg`, never in the repo.
4. **Me:** verify with `databricks current-user me` and `databricks catalogs list`. Create the schemas and the Volume.
5. **Me:** upload the CSV with `databricks fs cp ~/Downloads/combined_city_calls.csv dbfs:/Volumes/workspace/gis604_bronze/raw/`.
6. **Me:** `git init`, create the GitHub repo with `gh` (private by default, and I'll confirm before creating), and push.
7. **You (2 clicks in the UI):** link GitHub in Databricks Settings → Linked accounts, then Workspace → Create → Git folder → the repo URL.
8. **Me:** install Python 3.12 with `brew install python@3.12`, plus a venv for tests and agents (pandas, geopandas, h3, esda, libpysal, pymannkendall, pytest).
9. **At the agent phase:** Anthropic auth with `ant auth login` or `ANTHROPIC_API_KEY`, and a Databricks SQL warehouse connection for `query_gold`.

## Build order
1. **Setup steps 1–8 above.** Then the repo skeleton and `src/gis604/cleaning.py` with tests (local, on a 50K-row sample).
2. **Run notebooks 00–01 in Databricks.** Check row counts against the profile (3,004,527 raw; about 0.02% dropped).
3. **Agent 0** drafts the call-type map. You review it. Then notebook 02.
4. **Notebooks 03–09**, one analysis at a time. We look at the maps together after each one.
5. **Agent orchestrator** (`agents/orchestrator.py` plus `agents/prompts/*.md`), first run, review, tune.
6. **Final report.**

## Verification
- `pytest`: cleaning rules, H3 neighbor weights, and Gi* detecting a planted cluster in synthetic data.
- `gold.data_quality`: raw → clean row counts per city, with the reason for every drop (expect about 0.02% bad coordinates and 1 duplicate).
- Sanity checks: local-hour volume curves low at 04–05; hex maps eyeballed in Kepler.gl; the Moran's I p-value reported.
- Agent run: the critic log shows every claim verified; any claim without `evidence_sql` fails.

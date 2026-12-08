# Handoff: GIS 604 Emergency Response Analysis

**Read this first if you are an AI (or person) picking up this project.**
Last updated: 2026-12-07 (session 1)

## What this project is
A GIS analysis of ~3M emergency calls for service across four cities (NYC, San Francisco,
Seattle, Waterloo Region ON) in 2025, built in **Databricks Free Edition**, with a
**multi-agent Claude Agent SDK** layer that interprets the results and produces one verified report.

The owner (Dawson) has two learning goals:
1. Build higher-level GIS skills with industry-standard tools (H3, Databricks spatial SQL, PySAL).
2. Learn AI agent orchestration (lead agent + parallel specialists + critic).

## Files in this folder
| File | What it holds |
|---|---|
| `README.md` | This file: status, how to work, next steps |
| `data_profile.md` | Everything known about the input CSV and the cleaning rules it forces |
| `environment.md` | Databricks workspace layout, CLI, GitHub, local Python env |
| `decisions.md` | Settled decisions and why. **Do not reopen these without asking Dawson** |
| `analysis_plan.md` | The approved plan for the analyses and the agent design (not built yet) |

The chronological record of every session and every human decision is in `../lab_notebook/`.

## Current status
- [x] CSV fully profiled (see `data_profile.md`)
- [x] Analysis plan approved (CSV only; enrichment deferred)
- [x] Databricks CLI v1.30.0 installed (Homebrew)
- [x] Python 3.12 venv at `.venv/` with pandas, geopandas, h3, esda, libpysal, pymannkendall, pytest
- [x] Dawson's own Databricks Free Edition workspace (`dbc-d3b49060-b482`), CLI profile `gis604`, admin verified
- [x] Schemas `gis604_bronze/silver/gold` + Volume `gis604_bronze.raw` created; CSV uploaded (385,092,962 bytes, row counts per city verified in Databricks SQL)
- [x] GitHub repo public at github.com/DawsonConlon/gis_604
- [x] Databricks Git folder linked at `/Workspace/Users/conlondawson@gmail.com/gis_604`
- [x] Setup complete (session 1 ended 2026-12-07)
- [ ] Analysis build: **not started.** The next step is proposed but not yet approved (see below)

## How to work on this project
- **Ask before big moves.** Dawson approves the plan step by step; setup first, then regroup.
- **Notebooks do the math, agents do the interpretation.** Agents never compute stats from raw rows.
- **Keep both doc folders current.** At the end of every session, update this handoff folder
  and add or extend that day's `lab_notebook/YYYY-MM-DD.md` entry, including Dawson's decisions in his words.
- The raw CSV is never committed to git (see `.gitignore`).

## Next steps (start of session 2)
1. Check that Dawson found the CSV in the UI (Catalog > workspace > gis604_bronze > Volumes > raw). It is a file, not a table yet.
2. Get approval for the proposed step, then build in this order, checking with Dawson after each part:
   - `src/gis604/cleaning.py` + `tests/` (pytest, 50K-row local sample)
   - `notebooks/00_setup_ingest.py`: CSV to `workspace.gis604_bronze.calls`
   - `notebooks/01_silver_clean.py`: rules + H3 to `workspace.gis604_silver.calls`, then verify row counts
3. Then the call-type classifier agent (agent 0), whose output Dawson reviews.
4. Before any Databricks write: run the ownership check in `environment.md`, and always pass `-p gis604`.
5. On the first notebook push, work out how to pull the Git folder from the CLI.

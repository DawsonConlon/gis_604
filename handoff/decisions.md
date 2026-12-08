# Settled Decisions

Each line is decided. Reopen one only if Dawson asks. Full context and wording are in `../lab_notebook/`.

| # | Date | Decision | Why |
|---|---|---|---|
| D1 | 2026-12-07 | Platform: **Databricks Free Edition** | Dawson has (or will create) Free Edition |
| D2 | 2026-12-07 | Agent framework: **Claude Agent SDK (Python)**, run locally | Dawson chose it to learn agent orchestration as a transferable skill |
| D3 | 2026-12-07 | **Notebooks compute, agents interpret.** Every agent claim cites a gold-table query, and a critic agent verifies each number | LLMs shouldn't compute stats; it keeps the final report traceable |
| D4 | 2026-12-07 | **No GitHub skills installed** (e.g. Databricks agent skills, third-party geopandas skills) | Dawson's call |
| D5 | 2026-12-07 | **CSV only for now.** No enrichment datasets (census, neighborhoods, StatCan) | Dawson found it "way too overwhelming"; build up later |
| D6 | 2026-12-07 | Any future enrichment source must be verified (publisher, license, reachable) and **approved by Dawson before any code** | Dawson's requirement |
| D7 | 2026-12-07 | Timestamps are treated as **local time** (the `Z` suffix is wrong) | Hourly volume curves prove it (see data_profile.md) |
| D8 | 2026-12-07 | Cross-city comparisons use **city-relative metrics only** | SF is fire/EMS; the others are police |
| D9 | 2026-12-07 | Self-initiated calls excluded from response-time stats, kept in workload | They show artificially near-zero response times |
| D10 | 2026-12-07 | Workflow: **Claude can run Databricks via the CLI** with Dawson approving each command | Dawson chose this over "you run, I write" |
| D11 | 2026-12-07 | Code sync: **GitHub repo + Databricks Git folder** | Standard workflow, keeps history |
| D12 | 2026-12-07 | Keep a `handoff/` folder (for other AIs) and a `lab_notebook/` (chronological log of work and human decisions) | Dawson's request |
| D13 | 2026-12-07 | Session 1 scope stops at setup, then regroup before building analyses | Dawson's request |
| D14 | 2026-12-07 | Use **Dawson's own** Free Edition workspace, never the shared group-project one; run the ownership check before any write | The first URL was a shared workspace for a separate project |
| D15 | 2026-12-07 | GitHub repo is **public**: github.com/DawsonConlon/gis_604 | Dawson's choice |

# Environment

## Local (Dawson's Mac)
- Repo: `/Users/dawsonconlon/coding/claude_code/gis_604`
  - Note: the parent folder `claude_code/` is itself a git repo (another project). `gis_604` is its own
    separate git repo nested inside, the same as the sibling project folders.
- Python: **3.12** (Homebrew `python@3.12`). The system Python 3.9.6 is too old, so don't use it.
  - Project venv: `.venv/`. Run things with `.venv/bin/python` / `.venv/bin/pytest`.
  - Installed: pandas, pyarrow, geopandas, shapely, h3, esda, libpysal, pymannkendall, pytest.
- Databricks CLI: **v1.30.0** via Homebrew (`databricks/tap/databricks`; only that formula was marked trusted).
- GitHub CLI `gh`: signed in as `DawsonConlon`.

## Databricks (Free Edition)
- Workspace URL: `https://dbc-d3b49060-b482.cloud.databricks.com` (workspace id 7474650583633835). **Dawson is admin.**
- CLI profile `gis604` points here. The old shared workspace is profile `shared_group_project` (don't use it for this project).
- SQL warehouse id: `af8d9ea875bda086` (Free Edition serverless starter warehouse)
- Pre-existing schema `workspace.data604` belongs to Dawson but is not part of this project, so don't touch it.
- **WRONG WORKSPACE, DO NOT USE:** `dbc-0dc390fd-1cc0.cloud.databricks.com` is a shared workspace owned by someone else,
  for a separate group project. Dawson is only a member there. Nothing was created in it.
- **Safety check before any write (mandatory):** `databricks current-user me -p gis604` must show the `admins` group,
  and `databricks catalogs get workspace -p gis604` must show the owner as this workspace's admins group,
  with the host matching the URL above. If either check fails, stop and ask Dawson.
- Always pass `-p gis604` explicitly; never rely on the CLI default profile.
- CLI auth: `databricks auth login --host <url>` (browser OAuth). Credentials are in `~/.databrickscfg`, never in the repo.
- Compute: serverless only (Free Edition).
- Unity Catalog layout:
  - Catalog: `workspace` (Free Edition default)
  - Schemas: `gis604_bronze`, `gis604_silver`, `gis604_gold`
  - Volume: `workspace.gis604_bronze.raw` holds the raw CSV
- Code sync: GitHub repo, then Databricks **Git folder** at `/Workspace/Users/conlondawson@gmail.com/gis_604`
  (object id 1598373894139949, `is_git_folder: true`). It does NOT appear in `databricks repos list`;
  find it with `databricks workspace get-status <path>`. Test how to pull from the CLI on the first notebook push.

## How Claude runs things in Databricks (approved workflow)
1. Write a notebook locally (`notebooks/*.py`, Databricks source format), commit, push.
2. `databricks repos update <repo-id> --branch main` pulls it into the Git folder.
3. `databricks jobs submit` runs the notebook on serverless compute.
4. Check outputs with the SQL Statement Execution API (`databricks api post /api/2.0/sql/statements`).
5. Dawson opens the notebook in the Databricks UI to view maps and tables.
Every CLI command is shown to and approved by Dawson.

## Agents (later phase)
- Claude Agent SDK (Python), run locally from `.venv`.
- Auth: `ant auth login` or `ANTHROPIC_API_KEY` (not set up yet).
- Read-only access to `gis604_gold` through the SQL warehouse.

---
name: 'job-search-automation restructure'
type: architecture-spine
purpose: build-substrate
altitude: feature
paradigm: 'pipes-and-filters over a shared SQLite repository'
scope: 'Moving the 29 flat root modules into the jobsearch/ package, moving personal config out of code, and the later single jobs CLI'
status: draft
created: '2026-11-09'
updated: '2026-11-10'
binds: []
sources:
  - '_bmad-output/forge/restructure-codebase/forged-idea.md'
  - 'AGENTS.md'
companions: []
---

# Architecture Spine: job-search-automation restructure

## Design Paradigm

**Pipes and filters over a shared repository.** Each stage is a filter that reads and advances job records. The SQLite store (`data/jobs.db`) is the one shared repository. Folders are named after pipeline stages, never after technical layers.

```mermaid
flowchart LR
  G[Gmail] --> I[ingest] --> S[scoring] --> A[actions] --> U[ui: dashboard / MCP / hot-jobs]
  I -.-> DB[(store: data/jobs.db)]
  S -.-> DB
  A -.-> DB
  U -.-> DB
```

## Invariants & Rules

### AD-1: Group by pipeline stage [ADOPTED]

- **Binds:** all modules
- **Prevents:** a module ending up in two plausible homes, or a layered split (domain/persistence/presentation) creeping back in
- **Rule:** Every module lives in exactly one of `jobsearch/{ingest,scoring,store,actions,ui}/`, assigned as listed in the Structural Seed. The only modules at package top level are `jobsearch/model.py`, `jobsearch/config.py`, `jobsearch/bootstrap.py` and `jobsearch/run.py` (the orchestrator).

### AD-2: Dependency direction

- **Binds:** all modules
- **Prevents:** import cycles and stages reaching upward, such as the store depending on parsing (today `store.py` imports `email_parser`)
- **Rule:** Imports between stages follow only the arrows below. `model`, `config` and `bootstrap` are leaves: any module may import them, and they import no `jobsearch` module except that `config` may use `bootstrap`. No module imports `run.py` or `ui`.

```mermaid
flowchart TD
  run[run.py] --> ui & actions & scoring & ingest & store
  ui --> actions & scoring & ingest & store
  actions --> scoring & store
  scoring --> ingest & store
```

### AD-3: One job identity, defined in `jobsearch/model.py` [ADOPTED]

- **Binds:** ingest, store, scoring, tests
- **Prevents:** a second identity scheme (AGENTS.md), e.g. a copied `_normalize_for_dedup` in ingest that drifts from the one `Job.key()` uses
- **Rule:** `Job`, `_JOB_ID_RE` and `_normalize_for_dedup` move together from `email_parser` into `jobsearch/model.py`. Every other module imports them from there, and none redefines them. Parsing helpers (`_clean`, `_detect_work_type`) stay in `ingest`.

### AD-4: Relative paths, anchored by one bootstrap [ADOPTED]

- **Binds:** every entry point (root shims, MCP server, `hot_jobs`, `run.py`, later the `jobs` CLI), `store`, `backup`, `config`
- **Prevents:** one entry point resolving `data/jobs.db` against the wrong folder, which silently creates an empty DB; each entry point growing its own `os.chdir`
- **Rule:**
  - Paths stay relative to the repo root (`store.DB_PATH = Path("data/jobs.db")`).
  - `jobsearch/bootstrap.py` provides `enter_repo_root()`, which (1) changes directory to the repo root and (2) calls `load_dotenv(<repo root>/.env)` with that explicit path.
  - Every entry point calls it **before** importing `store`, `backup` or `config`. It replaces the ad-hoc `os.chdir` calls in `mcp_server.py` and `hot_jobs.py`.
  - Library modules never call `os.chdir` or `load_dotenv` themselves.

### AD-5: Backups reach the configured destination [ADOPTED]

- **Binds:** `store/backup.py`, its callers, tests
- **Prevents:** (a) after the move, `.env` isn't found and backups silently fall back to the local `backups/` folder instead of Drive; (b) a test snapshotting its temp DB over today's real backup
- **Rule:**
  - `BACKUP_DIR` keeps coming from `.env`, which AD-4 loads before `backup` is imported (`backup` reads it at import time).
  - Callers keep the form `backup.maybe_backup()`, called through the module, never `from … import maybe_backup`, so test stubs (`mock.patch.object(mod.backup, "maybe_backup")`) still intercept it.

### AD-6: MCP stdout stays the protocol channel [ADOPTED]

- **Binds:** `ui/mcp_server.py`, `bootstrap`, root shims, any module an MCP tool reaches
- **Prevents:** a stray print corrupting JSON-RPC replies
- **Rule:**
  - The `tool()` wrapper (stdout redirected to stderr) moves with `mcp_server` and stays the only way tools are registered.
  - `bootstrap` and the shims print nothing.
  - `tests/test_mcp_stdout.py` points at the new module path, and it must pass after each step.

### AD-7: Personal config as one TOML file [ADOPTED]

- **Binds:** `config`, `scoring` (triage, evaluator), `actions/apply_job`, `ingest/gmail_retrieve`, tests
- **Prevents:** personal data back in tracked files; each module parsing config its own way; tests depending on Alfredo's personal file
- **Rule:**
  - `config/profile.toml` (gitignored) holds what `profile.py` holds today. `config/profile.example.toml` (committed) has the same keys with invented content.
  - The summary is a `"""` multiline string. CV paths are `'…'` literal strings.
  - `config/company_blocklist.txt` (gitignored) and `config/company_blocklist.example.txt` (committed) replace the root blocklist.
  - Only `jobsearch/config.py` reads these files (stdlib `tomllib`). It exposes today's names (`PROFILE_SUMMARY`, `CV_VERSIONS`, `recommendable_cv_versions()`, …).
  - A missing personal file is a loud error naming the example to copy. It never silently falls back to the example.
  - Tests load the example file explicitly.
  - The AGENTS.md rule on substance changes to `profile.py` carries over to `config/profile.toml`.

### AD-8: Two steps, each passing tests [ADOPTED]

- **Binds:** the build order
- **Prevents:** moving files and switching the CLI in one pass
- **Rule:**
  - **Step 1:** move the files and do AD-3 to AD-7. Every command used today (`python <script>.py …`, `.mcp.json`, the hot-jobs mod's `python hot_jobs.py`) keeps working through root shims.
  - **Step 2:** add `jobs <verb> <index>` via `pyproject.toml`. The dashboard emits the new commands, `.mcp.json` and the mod switch to the module path, and the shims are deleted.
  - `python -m unittest discover -s tests` passes at the end of each step.

### AD-9: Root shims are empty forwarders

- **Binds:** step-1 root files
- **Prevents:** logic forking between a shim and its module
- **Rule:**
  - Shims exist only for scripts run as commands, never for library modules such as `store` or `email_parser`.
  - A shim calls `enter_repo_root()`, then `runpy.run_module("jobsearch.<stage>.<name>", run_name="__main__")`, and nothing else.
  - `run.py`'s child processes use `[sys.executable, "-m", "jobsearch.<stage>.<name>"]` rather than shim filenames.
  - Tests import from `jobsearch.*` directly.

## Consistency Conventions

| Concern | Convention |
| --- | --- |
| Naming | Module file names are kept as they are today (`skip_job.py`, `evaluator.py`). The move changes their location, not their names. |
| Data location | `data/`, `backups/`, `credentials/`, `.env` and `config/` stay at the repo root. Code never lives in them. |
| Docs | The README module map (Gmail → ingest → triage → evaluate → store → review/act → dashboard/MCP) comes first. AGENTS.md paths are updated in the same change as each step. |
| Tests | New and moved tests still point `store.DB_PATH` at a temp dir and stub `backup.maybe_backup`. They never open `data/jobs.db` or `config/profile.toml`. |

## Stack

| Name | Version |
| --- | --- |
| Python | 3.12.8 (local; `tomllib` needs ≥ 3.11) |
| mcp | ≥ 2.0.0 (as pinned in requirements.txt) |
| python-dotenv | ≥ 1.0.0 (as pinned in requirements.txt) |

## Structural Seed

```text
job-search-automation/
  README.md               # module map first
  AGENTS.md
  config/                 # profile.toml + company_blocklist.txt (gitignored); *.example.* (committed)
  data/                   # jobs.db and runtime files (gitignored)
  mods/hot-jobs/
  tests/
  jobsearch/
    bootstrap.py          # enter_repo_root()
    config.py             # the only reader of config/
    model.py              # Job, _JOB_ID_RE, _normalize_for_dedup
    run.py                # orchestrator
    ingest/               # gmail_auth, gmail_retrieve, email_parser, email_router, parsers/
    scoring/              # triage, evaluator, scorer, calibration, dedup, compare_models
    store/                # store, backup, migrate_to_sqlite
    actions/              # add_description, describe, apply_job, skip_job, review, outcome, followup, unlink_duplicate
    ui/                   # list_jobs, hot_jobs, mcp_server
  *.py                    # step 1 only: shims for command scripts (AD-9); removed in step 2
```

**Operating envelope:** one user on one Windows machine. Code runs from the repo root. Claude Code launches the MCP server through `.mcp.json` (gitignored, absolute path) and the hot-jobs mod spawns `hot_jobs`. Backups go to the Drive folder set in `.env`. Nothing is deployed.

### AD-10: The showable repo is a filtered copy [ADOPTED]

- **Binds:** the final build step, after step 2
- **Prevents:** personal data surviving in the history of the repo that gets shown, and the original repo being rewritten
- **Rule:**
  - A new repo is built from a copy of the existing history, with `profile.py`, `company_blocklist.txt` and the Eurobits mention in `ARCHITECTURE_V2.md` stripped from every commit. The original repo is never rewritten.
  - Before anything is pushed, a search of the full history must confirm none of that data remains.
  - Agreed with the collaborator: Alfredo does the whole restructure and builds the new repo first, and the collaborator catches up afterwards. Step 1 does not wait.

## Deferred
- **Name of the store module inside `store/`** (`jobsearch.store.store` reads awkwardly). Step 1 can choose freely, as long as `DB_PATH` stays defined in that one module (AD-4, conventions).
- **`jobs` CLI verb names and packaging backend.** Settled in step 2. The dashboard's command strings come from one place in `list_jobs` (today L193–203, 325, 484, 489).
- **Moving `detect_portal_from_url` out of `ingest`.** `scoring → ingest` is allowed by AD-2, so this can wait.

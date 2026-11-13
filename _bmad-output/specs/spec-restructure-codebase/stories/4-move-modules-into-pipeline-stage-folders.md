---
title: 'Move modules into pipeline-stage folders'
type: 'refactor'
created: '2026-11-10'
status: 'done'
baseline_commit: '0f09fc5423124f422dcf3c3c5cb2fece0325493b'
route: 'dispatch'
review_loop_iteration: 0
context:
  - '{project-root}/_bmad-output/specs/spec-restructure-codebase/SPEC.md'
  - '{project-root}/_bmad-output/planning-artifacts/architecture/architecture-job-search-automation-2026-11-09/ARCHITECTURE-SPINE.md'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** 22 modules plus `parsers/` still sit flat at the repo root, so the code does not match the pipeline the README explains (CAP-2), and every command is tied to that layout.

**Approach:** `git mv` each root module into its AD-1 stage folder under `jobsearch/`, rewrite imports to `jobsearch.*`, and leave an empty root shim (AD-9) for each command script so every command used today still works (CAP-5). Tests, `run.py`'s child processes, README and AGENTS.md follow the new paths.

## Boundaries & Constraints

**Always:**
- Destinations exactly as the spine's Structural Seed: `ingest/` gmail_auth, gmail_retrieve, email_parser, email_router, `parsers/`; `scoring/` triage, evaluator, scorer, calibration, dedup, compare_models; `store/` store, backup, migrate_to_sqlite; `actions/` add_description, describe, apply_job, skip_job, review, outcome, followup, unlink_duplicate; `ui/` list_jobs, hot_jobs, mcp_server; `jobsearch/run.py`. File names unchanged.
- Store module keeps its name: `jobsearch/store/store.py`, imported as `from jobsearch.store import store` so call sites keep `store.X` and `DB_PATH` stays there. Likewise `from jobsearch.store import backup`; calls stay `backup.maybe_backup()` (AD-5).
- Imports follow AD-2 (no ingest→store, no import of `run` or `ui` except tests). No cycles.
- Shims: one per module that is run as a command (has `__main__`), except `email_parser` (library, spine AD-9). Body: `enter_repo_root()` then `runpy.run_module("jobsearch.<stage>.<name>", run_name="__main__")` under an `if __name__ == "__main__":` guard, nothing else; no prints.
- `jobsearch/run.py` spawns `[sys.executable, "-m", "jobsearch.<stage>.<name>", …]`.
- Remove the `load_dotenv()` calls in `backup.py`, `triage.py`, `evaluator.py` (AD-4: shims and `mcp_server`/`hot_jobs` bootstrap; `run.py` children inherit cwd and env). Update `bootstrap.py`'s docstring accordingly.
- `mcp_server` and `hot_jobs` keep their own `enter_repo_root()` call before importing store (they are entry points under `-m` too).
- Tests import `jobsearch.*` only; `test_mcp_stdout.py` passes; tests still never open `data/jobs.db` or `config/profile.toml`.
- README map and AGENTS.md paths updated in the same change.

**Never:**
- Change behaviour, scoring, `SCORE_DIMENSIONS`, `job_id`, or the dashboard's command strings (`describe.py 3` etc. stay; story 5 changes them).
- Touch `.mcp.json` or `mods/hot-jobs/` (they reach `mcp_server.py` / `hot_jobs.py` shims unchanged).
- Shims for library modules (`store`, `email_parser`, `email_router`, `parsers`), or any logic in a shim.
- Edit `config/` data or `ARCHITECTURE_V2.md`.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Dashboard command | `python skip_job.py 3` from repo root | same behaviour as before | same exit codes |
| MCP via `.mcp.json` | `python <repo>/mcp_server.py` from another cwd | server runs at repo root, stdout only JSON-RPC | N/A |
| Mod | `python hot_jobs.py --json` with `cwd: PROJECT` | same JSON as before | same |
| Daily flow | `python run.py` | children run via `-m`, inherit cwd/env | non-zero child exit aborts as today |
| Shim imported by accident | `import skip_job` with root on `sys.path` | nothing runs | N/A |

</frozen-after-approval>

## Code Map

- Command modules (shim needed): add_description, apply_job, backup, calibration, compare_models, dedup, describe, evaluator, followup, gmail_auth, gmail_retrieve, hot_jobs, list_jobs, mcp_server, migrate_to_sqlite, outcome, review, run, scorer, skip_job, triage, unlink_duplicate. Library: store, email_parser, email_router, `parsers/`.
- Imports to rewrite (top-level only; no lazy imports besides stdlib): `import store|backup|calibration|evaluator|dedup|email_router|email_parser|followup|review`; `from add_description import …` (describe, review), `from evaluator import …` (review, scorer), `from gmail_auth import …` (gmail_retrieve), `from email_parser import _clean, _detect_work_type` (5 parsers), `from parsers import …` (email_router), `import add_description as add_description_module` / `skip_job as skip_job_module` (mcp_server).
- `run.py:33,56,74` -- subprocess targets; messages at `:36,59,76` may keep the short names.
- `jobsearch/bootstrap.py:9-13` -- docstring about remaining `load_dotenv` calls. `REPO_ROOT` unchanged (parent of `jobsearch/`).
- `backup.py:39,43`, `triage.py:45,59`, `evaluator.py:38,72` -- `load_dotenv` to drop; `os.getenv` reads stay.
- `hot_jobs.py:32-39`, `mcp_server.py:44-64` -- bootstrap call then repointed imports.
- `parsers/__init__.py:1-8` -- docstring paths (LinkedIn parser is `jobsearch/ingest/email_parser.py`).
- Tests: `test_cv_versions, test_follow_up, test_hot_jobs, test_ordering, test_skip_job, test_work_type` bare imports; `test_mcp_stdout.py:36-48` BOOTSTRAP script imports `store`, `calibration`, `mcp_server`; `test_config.py:136,147` imports `evaluator, triage, apply_job, scorer, gmail_retrieve, mcp_server`; `test_bootstrap.py:101-106` imports `hot_jobs`/`mcp_server` from a temp cwd -> `jobsearch.ui.*`. `mock.patch.object(skip_job.backup, …)` keeps working.
- `README.md:13-48` -- drop the "until the move" sentence; "Files today" column becomes the real paths (merge Destination/Files columns if cleaner). Orchestrator row -> `jobsearch/run.py`. Note root shims keep `python <script>.py` working.
- `AGENTS.md` -- `mcp_server.py`, `evaluator.py`, `store.DB_PATH`, `list_jobs.py` references -> new paths; say root `*.py` files are shims until the `jobs` CLI.
- Untouched: `list_jobs.py:193-203,325,484,489` command strings, `.mcp.json`, `mods/hot-jobs/`, `jobsearch/{config,model}.py`.

## Tasks & Acceptance

**Execution:**
- [x] `jobsearch/{ingest,scoring,store,actions,ui}/__init__.py` -- empty with one-line docstring naming the stage.
- [x] all 22 modules + `parsers/` -- `git mv` to destinations; rewrite imports; drop `load_dotenv` (3 files).
- [x] `jobsearch/run.py` -- `-m` child processes.
- [x] `jobsearch/bootstrap.py`, `parsers/__init__.py` -- docstrings.
- [x] root `<name>.py` x22 -- shims per Always.
- [x] `tests/*.py` -- repoint imports; add `tests/test_shims.py`: every root shim is the exact template and names an existing `jobsearch` module; importing one runs nothing; `python <repo>/hot_jobs.py --help` from a temp cwd exits 0 with usage (argparse exits before any DB access, so the real `data/jobs.db` is never opened).
- [x] `README.md`, `AGENTS.md` -- paths.

**Acceptance Criteria:**
- Given the change, when listing root `*.py`, then only the 22 shims remain and each is under 10 lines with no logic beyond the template.
- Given the change, when grepping `jobsearch/` and `tests/` for `^(import|from) (store|backup|evaluator|…any moved name)\b`, then nothing matches.
- Given the change, when grepping `jobsearch/ingest/` for `store|backup`, then there are no imports.
- Given `python -m unittest discover -s tests`, then all pass.

## Implementation Notes

- `tests/test_config.py`: two tests had been getting `ANTHROPIC_API_KEY` from the personal `.env` through the removed `load_dotenv`. They now set a placeholder key (`FAKE_API_ENV`); no test calls the API.
- `tests/test_shims.py` also covers the matrix rows: `skip_job.py --help` and the `mcp_server.py` shim answering `initialize` from a temp cwd, plus `jobsearch.run` child argv (`-m`) and abort on a failing child (subprocess and backup stubbed).
- AGENTS.md edits sit in the `bmad:context` managed block (the file is untracked).

## Spec Change Log

## Review Triage Log

| # | Source | Finding | Verdict | Evidence / route |
|---|---|---|---|---|
| 1 | blind, edge | `python -m jobsearch.<x>` run by hand skips bootstrap: no `.env` (backup falls back to `backups/`, triage exits on missing key) | low | Real, but not a step-1 command; spec Always removes `load_dotenv` per AD-4 and story 5's `jobs` CLI bootstraps. rejected |
| 2 | edge | `run.main()` children fail if cwd isn't repo root | false | Only reached via the `run.py` shim, which chdirs first; tests stub subprocess. |
| 3 | blind | triage exits at import without `ANTHROPIC_API_KEY`; client built at module level | low | Pre-existing (module-level exit unchanged); was masked by `load_dotenv`. defer |
| 4 | blind | `run.py` docstring step list names old scripts, contradicting the `-m` paragraph | low | Direct correction. patch |
| 5 | blind | hot-jobs mod regex doesn't match `python -m …evaluator` | low | Spec Never touches the mod; `-m` form isn't a daily command until story 5. rejected |
| 6 | blind, verification-gap | No run test proves a shim calls `enter_repo_root()` before `run_module` | low | Pre-verified; exact-template test pins it, a call-order test is cheap. patch |
| 7 | blind | No real-subprocess test of `-m` children | low | `find_spec` + mocked argv cover the contract; adds a slow real-env test. rejected |
| 8 | blind | AGENTS.md stamp stale; CLAUDE.md untracked; `scorer.py` missing from API list | low | Agent-context files. defer |
| 9 | blind | Docs call shims "empty"; running a module by file path fails | low | "Empty forwarders" is the spine's term; by-path run isn't a supported form. rejected |
| 10 | verification-gap, blind | `email_parser` debug usage says `python email_parser.py`, which no longer exists | low | No shim by design (AD-9); usage string fix is direct. patch |
| 11 | blind | `email_parser.py:16` says "parsers/" | low | Still resolves (sibling folder). rejected |
| 12 | edge | MCP shim test: bare IndexError, stderr discarded | low | Direct. patch |
| 13 | edge | MCP shim test closes stdin right after request; reply can be dropped at EOF | medium | Same race `test_mcp_stdout.py` documents; flaky test. patch |
| 14 | edge | evaluator `_get_client` no longer loads `.env` for REPL/library callers | low | Same as #1. rejected |

## Design Notes

- The `__main__` guard is deliberate: with the root on `sys.path`, a stale `import backup` would otherwise run a backup. Importing a shim is a no-op.
- Git rename tracking: a shim recreated at the old path in the same commit hides the rename (git sees modify + add). When committing, use two commits: (1) `git mv` + import fixes + tests, (2) shims, `run.py` targets, docs. Tests need not pass between them for commands, but unit tests should.

## Verification

**Commands:**
- `python -m unittest discover -s tests` -- expected: all pass.
- `python -c "import jobsearch.ui.mcp_server, jobsearch.scoring.triage, jobsearch.ingest.gmail_retrieve, jobsearch.actions.review, jobsearch.scoring.scorer, jobsearch.scoring.compare_models, jobsearch.store.migrate_to_sqlite, jobsearch.actions.describe"` -- expected: no error, no stdout.
- `python list_jobs.py --status triaged` and `python hot_jobs.py --json` from repo root and from `$TEMP` via absolute path -- expected: same output as before the change (read-only).
- `python skip_job.py` with no args -- expected: usage message, as before.

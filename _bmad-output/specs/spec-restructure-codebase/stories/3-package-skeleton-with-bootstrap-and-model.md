---
title: 'Package skeleton with bootstrap and model'
type: 'refactor'
created: '2026-11-10'
status: 'done'
baseline_commit: '7ef7e00bf8e1d5758e0108b6acb5ca9120999468'
route: 'dispatch'
review_loop_iteration: 0
context:
  - '{project-root}/_bmad-output/specs/spec-restructure-codebase/SPEC.md'
  - '{project-root}/_bmad-output/planning-artifacts/architecture/architecture-job-search-automation-2026-11-09/ARCHITECTURE-SPINE.md'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** Job identity (`Job`, `_JOB_ID_RE`, `_normalize_for_dedup`) lives in the LinkedIn parser, so `store.py` depends on parsing (CAP-3). The two entry points launched from outside the repo (`mcp_server.py`, `hot_jobs.py`) each pin the cwd with their own `os.chdir` (AD-4).

**Approach:** Add `jobsearch/model.py` holding the three identity names, moved verbatim, and `jobsearch/bootstrap.py` with `enter_repo_root()`. Every importer switches to `jobsearch.model`. `mcp_server.py` and `hot_jobs.py` call `enter_repo_root()` instead of their own `os.chdir` / `load_dotenv`.

## Boundaries & Constraints

**Always:**
- Move the three names with their docstrings and comments unchanged; `Job.key()` / `title_signature()` give identical results.
- `model.py` and `bootstrap.py` import no `jobsearch` module (AD-2 leaves). `bootstrap.py` prints nothing (AD-6).
- `enter_repo_root()` does `os.chdir(<repo root>)` then `load_dotenv(<repo root>/.env)` with that explicit path. Repo root = parent of the `jobsearch/` folder. It is idempotent.
- `mcp_server.py` and `hot_jobs.py` call it before importing `store`, `backup`, `config` or any module that imports them.
- `_clean`, `_detect_work_type` and `JOB_URL_RE` stay in `email_parser.py`.
- Tests import `Job` from `jobsearch.model`; `tests/test_mcp_stdout.py` passes.
- Update the README map rows and the AGENTS.md `job_id` line in the same change.

**Never:**
- Move any other module, add root shims, or touch `run.py`'s subprocess calls (story 4).
- Remove the `load_dotenv()` calls in `backup.py`, `triage.py`, `evaluator.py`: `python triage.py` etc. still rely on them until story 4's shims call the bootstrap.
- Keep a copy or alias of the identity names in `email_parser.py` (it may import `Job` from `model` for its own use only).
- Change behaviour, scoring or `job_id` values.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| MCP launched elsewhere | cwd = another folder, `python <repo>/mcp_server.py` | cwd becomes repo root; `.env` loaded; uses `data/jobs.db` of the repo | N/A |
| hot_jobs from elsewhere | cwd = mod folder | same; `HOT_JOB_THRESHOLD` from `.env` still read | N/A |
| No `.env` | fresh clone | `enter_repo_root()` still chdirs; no error | `load_dotenv` returns False silently |
| Same job, old vs new import | identical `Job` fields | same `key()` and `title_signature()` | N/A |

</frozen-after-approval>

## Code Map

- `email_parser.py:44-104` -- `Job` dataclass; `:118` `_JOB_ID_RE` (with its comment `:114-117`); `:126-138` `_normalize_for_dedup`. Move to `jobsearch/model.py` (needs `re`, `unicodedata`, `dataclass`). Module docstring `:15-18` says it hosts `Job`: point it at `jobsearch/model.py`. `email_parser` still builds `Job`s, so it imports `Job` from `jobsearch.model`; drop `unicodedata` if unused.
- `store.py:48` -- `from email_parser import Job` → `from jobsearch.model import Job`; docstring `:34-35` names `email_parser.py`.
- `gmail_retrieve.py:43` -- imports all three; split: identity from `jobsearch.model`. Docstring `:17` mentions `email_parser.py`.
- `triage.py:49` -- `Job`.
- `parsers/{indeed,infojobs,tecdata,tecnoempleo,wellfound}.py` -- `from email_parser import Job, _clean, _detect_work_type`: `Job` from `jobsearch.model`, helpers stay.
- `email_router.py` -- uses only `email_parser.parse_email_html`; no change.
- `tests/test_{follow_up,hot_jobs,ordering,skip_job,work_type}.py` -- `from email_parser import Job` → `jobsearch.model`.
- `mcp_server.py:44-51` -- comment + `os.chdir(Path(__file__).resolve().parent)` before imports. Replace with `from jobsearch.bootstrap import enter_repo_root; enter_repo_root()`; keep a short comment on why. Drop `os` / `Path` imports only if unused.
- `hot_jobs.py:32-42` -- `os.chdir`, `from dotenv import load_dotenv`, `load_dotenv()`. Replace with the bootstrap call before `import store`.
- Entry scripts run as `python <repo>/x.py` have the repo root on `sys.path[0]`, so `import jobsearch` resolves from any cwd.
- `README.md:21` and the map -- `email_parser.py` row says it "also defines the shared job record"; add rows for `jobsearch/model.py` (shared job record and identity) and `jobsearch/bootstrap.py` (anchors cwd and `.env`) in the second table.
- `AGENTS.md:30` -- says `Job.key()` is in `store.py`; change to `jobsearch/model.py`. AGENTS.md is untracked; edit it anyway.
- `jobsearch/__init__.py`, `jobsearch/config.py` -- exist from story 2; don't change.

## Tasks & Acceptance

**Execution:**
- [x] `jobsearch/model.py` -- the three names moved verbatim, short module docstring -- single identity home (AD-3).
- [x] `email_parser.py` -- delete them, import `Job` from model, fix docstring -- no second definition.
- [x] `store.py`, `gmail_retrieve.py`, `triage.py`, `parsers/*.py` -- repoint imports and docstring mentions -- store no longer imports ingest.
- [x] `jobsearch/bootstrap.py` -- `REPO_ROOT` constant and `enter_repo_root()` -- one anchor (AD-4).
- [x] `mcp_server.py`, `hot_jobs.py` -- replace `os.chdir` / `load_dotenv` with the bootstrap call -- AD-4.
- [x] `tests/test_*.py` (5 files) -- import `Job` from `jobsearch.model`.
- [x] `tests/test_bootstrap.py` -- from a temp cwd, `enter_repo_root()` lands on the repo root and is idempotent (restore cwd in tearDown; don't assert on `.env` contents) -- covers the matrix.
- [x] `tests/test_model.py` -- `key()` id / title_company / title branches and `title_signature()` accent and remoto folding -- pins identity.
- [x] `README.md`, `AGENTS.md` -- rows and paths above.

**Acceptance Criteria:**
- Given the change, when grepping for `class Job`, `_JOB_ID_RE =` and `def _normalize_for_dedup`, then each appears only in `jobsearch/model.py`.
- Given the change, when grepping `store.py` for `email_parser`, `parsers` or `gmail`, then there are no imports.
- Given the change, when grepping `mcp_server.py` and `hot_jobs.py` for `os.chdir` and `load_dotenv`, then nothing matches.
- Given a fresh shell in another folder, when running `python <repo>/hot_jobs.py`, then it prints the same JSON as from the repo root.

## Implementation Notes

## Spec Change Log

## Review Triage Log

| # | Source | Finding | Verdict | Evidence / route |
|---|---|---|---|---|
| 1 | verification-gap, blind | No test imports `hot_jobs`/`mcp_server` from another cwd; removing or reordering `enter_repo_root()` goes unnoticed | medium | Pre-verified: test_mcp_stdout and test_config spawn with `cwd=ROOT`. patch |
| 2 | edge, blind | `test_bootstrap` calls real `enter_repo_root()`, loading personal `.env` into the test process | low | Real; other tests already import `backup` (bare `load_dotenv()`), but the fix is a direct patch of `load_dotenv`. patch |
| 3 | blind | `hot_jobs.py` comment says the mod launches it from its own folder | low | `register.tsx:152` uses `cwd: PROJECT` (repo root). patch |
| 4 | blind | Comments/docstrings cite AD-3/AD-4 from untracked `_bmad-output/` | low | Same as story 2 finding 10. patch |
| 5 | blind | `bootstrap.py` docstring says libraries never load `.env`; backup/triage/evaluator still do | low | Kept on purpose (spec Never); docstring should say so. patch |
| 6 | blind | README Bootstrap row overclaims: only two entry points use it | low | Grep: only `mcp_server.py`, `hot_jobs.py` call it. patch |
| 7 | blind | `mcp_server.py` now loads `.env` at startup, undocumented | false | Required by the spec intent (AD-4); comment at `mcp_server.py:45` says it. |
| 8 | blind | No test of `load_dotenv` `override=False` precedence | low | Library default, unchanged from before. rejected |
| 9 | blind | `gmail_retrieve._load_seen_keys` rebuilds key tuples by hand | low | Pre-existing (unchanged lines 205-238); fits AD-3 cleanup. defer |
| 10 | blind | `_JOB_ID_RE` / `_normalize_for_dedup` private but cross-module | low | Names kept by spine AD-3; renaming adds churn. rejected |
| 11 | blind | Moved comments say "see module docstring" | false | `model.py` docstring carries the LinkedIn note, so the reference resolves. |
| 12 | blind | `Job.__str__` unpinned though parsed back by gmail_retrieve | low | Moved verbatim (checked old vs new); a test is cheap. patch |
| 13 | blind | test_model misses `/comm/` URL, short IDs, accents in `key()` | low | Behaviour unchanged and compared on 72 combos; extra tests optional. rejected |
| 14 | blind | `test_tecdata_url_gives_id_key` uses example.com | low | Name mismatch; direct correction. patch |
| 15 | blind | ARCHITECTURE_V2 §3.2 etc. still name `email_parser.py` for `Job.key()` | low | Agent-context doc. defer |
| 16 | blind | `parsers/__init__.py` docstring line break | low | Cosmetic, direct. patch |

## Verification

**Commands:**
- `python -m unittest discover -s tests` -- expected: all pass.
- `cd $TEMP; python <repo>/hot_jobs.py` vs the same from the repo root -- expected: identical output (read-only).
- `python -c "import email_parser, store, gmail_retrieve, triage, email_router, mcp_server"` from the repo root -- expected: no error, no stdout.

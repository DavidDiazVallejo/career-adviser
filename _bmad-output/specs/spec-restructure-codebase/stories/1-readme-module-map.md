---
title: 'README module map'
type: 'chore'
created: '2026-11-10'
status: 'done'
baseline_commit: 'de042c66438e9d82a5ef6d5f55c9cf67979d0010'
route: 'dispatch'
review_loop_iteration: 0
context:
  - '{project-root}/_bmad-output/specs/spec-restructure-codebase/SPEC.md'
  - '{project-root}/_bmad-output/planning-artifacts/architecture/architecture-job-search-automation-2026-11-09/ARCHITECTURE-SPINE.md'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** The README is stale (it describes only `triage.py`, calls `scorer.py` "coming next", and lists 3 of 26 modules). A non-engineer can't find which file does which pipeline stage.

**Approach:** Open the README with a pipeline module map (Gmail → ingest → triage → evaluate → store → review/act → dashboard/MCP) that names each stage, its future `jobsearch/` folder, and today's root files. Later stories (3, 4) update the paths as modules move.

## Boundaries & Constraints

**Always:**
- The map is the first content after the title and a one-line purpose.
- Every root module and `parsers/` appears in exactly one stage, using the spine's Structural Seed assignment (AD-1).
- Each listed file is a relative Markdown link to a file that exists today.
- Written for ops/support/product managers: plain words, one short line per file.
- Stage order and names match CAP-1 exactly.

**Never:**
- Move, rename or edit any code file.
- Link to `jobsearch/` folders as if they exist (they don't until story 3/4); name them as the destination only, unlinked.
- Include personal data (name of home town, CV content, blocklisted companies, employers).

**Decision (human):** Replace the stale sections below the map (Setup / Layer 1 / Layer 2 / Files) with a short, current "Setup" and "Daily use" section (`python run.py`, the dashboard, the MCP tools). No stale text remains.

</frozen-after-approval>

## Code Map

- `README.md` -- only file changed. 49 lines, all stale except the `pip install -r requirements.txt` / `.env` setup.
- Stage → today's files (from spine Structural Seed; one-line roles from module docstrings):
  - **Gmail / ingest** (`jobsearch/ingest/`): `gmail_auth.py` (OAuth), `gmail_retrieve.py` (fetch + parse alert emails), `email_router.py` (pick portal parser), `email_parser.py` (LinkedIn parser; also holds `Job` until story 3), `parsers/` (Indeed, Infojobs, Tecdata, Tecnoempleo, Wellfound).
  - **triage + evaluate** (`jobsearch/scoring/`): `triage.py` (Layer 1 OPEN/MAYBE/SKIP), `evaluator.py` (Layer 2 deep score), `scorer.py` (ad-hoc score of pasted text), `calibration.py` (calibration from own verdicts), `dedup.py` (cross-portal duplicates), `compare_models.py` (model comparison).
  - **store** (`jobsearch/store/`): `store.py` (SQLite `data/jobs.db`), `backup.py`, `migrate_to_sqlite.py` (one-off).
  - **review / act** (`jobsearch/actions/`): `add_description.py`, `describe.py`, `review.py`, `skip_job.py`, `apply_job.py`, `outcome.py`, `followup.py`, `unlink_duplicate.py`.
  - **dashboard / MCP** (`jobsearch/ui/`): `list_jobs.py` (builds `data/dashboard.html`), `hot_jobs.py` (+ `mods/hot-jobs/` Claude Code mod), `mcp_server.py`.
  - **Orchestrator** (`jobsearch/run.py`): `run.py` runs retrieve → triage → dashboard.
  - **Config** (`config/`, story 2): `profile.py`, `company_blocklist.txt`.
- `ARCHITECTURE_V2.md` -- has uncommitted user edits; do not touch.

## Tasks & Acceptance

**Execution:**
- [x] `README.md` -- add title, one-line purpose, a Mermaid `flowchart LR` of the stages, then a table or per-stage list: stage · destination folder · today's files (linked) · one-line role -- CAP-1; then replace the stale sections with current "Setup" (requirements, `.env` with `ANTHROPIC_API_KEY`, Gmail credentials in `credentials/`) and "Daily use" (`python run.py`, `data/dashboard.html`, MCP tools via `.mcp.json`).

**Acceptance Criteria:**
- Given the new README, when a reader reads from the top, then the module map is the first section after the title/purpose line.
- Given every `*.py` at the repo root plus `parsers/`, when compared with the map, then each appears exactly once, in the stage the spine assigns.
- Given every relative link in the README, when resolved from the repo root, then the target exists.
- Given the README, when searched for personal data, then none of the profile, home town or blocklist contents appear.

## Implementation Notes

## Spec Change Log

## Review Triage Log

| # | Source | Finding | Verdict | Evidence / route |
|---|---|---|---|---|
| 1 | blind, edge | Blocklist row says "kept local" but file is tracked; only unlinked file | medium | `git ls-files` lists it; misleads on privacy. patch |
| 2 | blind, edge | "`data/` not committed" too broad | low | `data/samples/README.md`, `.gitkeep` tracked. patch |
| 3 | blind, edge | Python 3.12 unsourced | low | Code needs 3.11+ (`store.py:905`). patch |
| 4 | blind, edge | `BACKUP_KEEP_LAST_N` undocumented | low | `backup.py:21`. patch |
| 5 | blind | `EDITOR` undocumented | low | Niche; falls back to notepad. rejected |
| 6 | blind | Gmail setup omits API enable, label filter | low | `gmail_retrieve.py:9` says create label manually. patch |
| 7 | blind, edge | No way to create `.mcp.json` | low | Gitignored, absent in fresh clone. patch |
| 8 | blind | hot-jobs mod has no setup notes | low | Fix needs mod-install research; rare. rejected |
| 9 | blind | No tests line | low | One-line direct addition. patch |
| 10 | blind | Flowchart is a straight chain; store is shared | low | Chain order and names mandated by CAP-1. rejected |
| 11 | blind | Gmail and ingest both map to `ingest/` | false | Stage names mandated by CAP-1; folder per spine AD-1 |
| 12 | blind | Destination column will go stale | false | README states files move; stories 3–4 update it by plan |
| 13 | blind | Daily use stops before evaluate/apply/followup/outcome | low | Core of the opening line. patch |
| 14 | blind | Cost line doesn't name API-calling scripts | low | Direct correction. patch |
| 15 | blind | calibration.py "tunes the scoring" overstates | low | Docstring: builds calibration context. patch |
| 16 | edge | run.py row omits backup | low | `run.py:62` calls `backup.maybe_backup()`. patch |
| 17 | edge | credentials/ must exist before token write | false | User must save `client_secret.json` there first, so folder exists |
| 18 | verification-gap | No gaps (docs only) | false | No behaviour changed |

## Verification

**Commands:**
- `python -m unittest discover -s tests` -- expected: passes (no code changed).
- A short script that extracts README relative links and checks each path exists, and checks every root `*.py` is mentioned -- expected: no missing files.

**Manual checks:**
- Mermaid block renders on GitHub (valid `flowchart LR` syntax).

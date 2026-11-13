# Forged idea: restructure job-search-automation

**Why:** the repo should be showable to ops/support/product managers (to show how Alfredo works with engineers, not to compete as an engineer), and humans should be able to find code quickly. Today there are 29 flat root modules (~7.6k lines). `tests/` and `parsers/` already exist.

## Locked
- **The README module map comes first:** Gmail → ingest → triage → evaluate → store → review/act → dashboard/MCP.
- **Group by pipeline stage** in one `jobsearch/` package: `ingest/` (gmail_*, email_parser, email_router, parsers/), `scoring/` (triage, evaluator, scorer, calibration, dedup, compare_models), `store/` (store, backup, migrate_to_sqlite), `actions/` (add_description, describe, apply_job, skip_job, review, outcome, followup, unlink_duplicate), `ui/` (list_jobs, hot_jobs, mcp_server). Move `Job` out of `email_parser` so the store stops depending on parsing.
- **Personal config moves out of code:** `profile.py` content and `company_blocklist.txt` become data. The personal copy is gitignored; an example copy is committed. Today both are tracked in git (CV, home town, blocklisted companies). The repo is private, so nothing has leaked yet.
- **Two steps:**
  1. Move the files. Old commands must keep working.
  2. Add a single `jobs <verb> <index>` CLI (via pyproject). The dashboard emits the new commands; they are generated in `list_jobs.py` around L193–203, 325, 484 and 489.

## Rejected
- **A layered split (domain/persistence/presentation):** it reads as jargon to the target audience.
- **Moving the files and adding the CLI in one pass:** it doubles what can break.

## Open (decide downstream)
- How to make it showable: a fresh public repo versus rewriting history. All 21 commits contain the personal files.
- The config file format (TOML/YAML/JSON), and how `profile.py`'s prose summary is stored.
- How to keep `AGENTS.md` rules intact through the move: MCP stdout, `store.DB_PATH` relative to the root, running from the repo root.

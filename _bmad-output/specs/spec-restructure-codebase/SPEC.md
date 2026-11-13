---
id: SPEC-restructure-codebase
companions:
  - ../../planning-artifacts/architecture/architecture-job-search-automation-2026-11-09/ARCHITECTURE-SPINE.md
sources:
  - ../../forge/restructure-codebase/forged-idea.md
---

> **Canonical contract.** This SPEC and the files in `companions:` are the complete, preservation-validated contract for what to build, test, and validate. Source documents listed in frontmatter are for traceability — consult them only if you need narrative rationale or prose color this contract intentionally omits.

# Restructure job-search-automation

## Why

Two things push this work. First, Alfredo wants to show the repo to ops, support and product managers. The point is to show how he works with engineers, not to compete as one. Second, humans lose time finding code: there are 26 flat `.py` modules in the root (about 7.6k lines). Today the personal data (CV, home town, blocklisted companies) is in tracked files, so the repo can't be shown. The structure should match how the system is explained: a pipeline from Gmail to the dashboard.

## Capabilities

- **CAP-1**
  - **intent:** A reader can follow the pipeline (Gmail → ingest → triage → evaluate → store → review/act → dashboard/MCP) from the README and find the folder for each stage.
  - **success:** The README opens with the module map. Every stage it names links to an existing `jobsearch/` folder.
- **CAP-2**
  - **intent:** Each code module has exactly one home, named after a pipeline stage.
  - **success:** Every former root module is in the `jobsearch/` location assigned in spine AD-1, or in the `config/` data files (`profile.py`). Imports follow the AD-2 directions, with no cycles.
- **CAP-3**
  - **intent:** Job identity is defined in one place that does not depend on parsing.
  - **success:** `Job`, `_JOB_ID_RE` and `_normalize_for_dedup` exist only in `jobsearch/model.py`. The store imports nothing from `ingest` (AD-3).
- **CAP-4**
  - **intent:** Personal configuration is data outside the code. The personal copy stays local and an invented example is committed.
  - **success:** `git ls-files` lists `config/*.example.*`, but not `profile.py`, `config/profile.toml` or any personal blocklist. A missing personal file fails loudly and names the example to copy (AD-7).
- **CAP-5**
  - **intent:** After step 1, every command used today still works.
  - **success:** `python <script>.py …`, the MCP server started from `.mcp.json`, and the hot-jobs mod's `python hot_jobs.py` all run unchanged through empty root shims (AD-8, AD-9).
- **CAP-6**
  - **intent:** One `jobs <verb> <index>` command replaces the per-script invocations.
  - **success:** It installs through `pyproject.toml`. The dashboard emits only `jobs …` commands. `.mcp.json` and the mod use module paths, and no root shims remain.
- **CAP-7**
  - **intent:** A fresh repository holds the restructured code and none of the personal data, so it can be shown. The collaborator catches up on it afterwards.
  - **success:** The new repo is a filtered copy of the existing history. Neither its tree nor its history contains the profile content, the personal blocklist or the Eurobits mention in `ARCHITECTURE_V2.md`. The tests pass in a fresh clone of it.

## Constraints

- There are two steps, never one pass. Step 1 is the move plus CAP-2 to CAP-5. Step 2 is CAP-6. `python -m unittest discover -s tests` passes at the end of each step.
- The AGENTS.md invariants survive the move:
  - MCP stdout stays the JSON-RPC channel: the `tool()` redirect stays and `tests/test_mcp_stdout.py` passes.
  - `DB_PATH` stays the relative `data/jobs.db`, anchored by one bootstrap (AD-4).
  - Tests never open `data/jobs.db` or `config/profile.toml`.
- Group modules by pipeline stage, never by technical layer.
- Module file names stay the same; only their location changes. `data/`, `backups/`, `credentials/`, `.env` and `config/` stay at the repo root.
- The content of the profile and the blocklist moves without changes to its substance. `SCORE_DIMENSIONS` stays as it is.
- Config needs no new dependency: it uses the stdlib `tomllib`.

## Non-goals

- Changing behaviour or scoring. This is a move, not a rewrite.
- A layered split (domain/persistence/presentation).
- Publishing or showing the fresh repo. Producing it is in scope (CAP-7).
- Waiting for the collaborator. Alfredo goes ahead with the whole restructure and the collaborator catches up afterwards.
- Renaming modules, or adding a second `job_id` scheme.

## Success signal

- After step 2:
  - A non-engineer can go from the README to a stage's code in one hop.
  - The fresh repo has no personal data in its tree or its history.
  - The tests pass.
  - The daily flow (`run`, commands copied from the dashboard, MCP tools, the hot-jobs mod) behaves exactly as before.

## Assumptions

- The spine is still marked `draft`, but its decisions marked [ADOPTED] are treated as binding.

## Open Questions

- What is the store module called inside `store/` (`jobsearch.store.store` reads awkwardly)? Step 1 decides. `DB_PATH` stays in that one module.
- What are the `jobs` CLI verb names and the packaging backend? Step 2 decides.

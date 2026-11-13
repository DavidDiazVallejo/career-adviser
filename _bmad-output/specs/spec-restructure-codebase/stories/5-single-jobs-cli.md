---
title: 'Single job CLI'
type: 'refactor'
created: '2026-11-10'
status: 'done'
baseline_commit: '553c27793faa7e35090054bc02f1744ce5209c51'
route: 'dispatch'
review_loop_iteration: 1
context:
  - '{project-root}/_bmad-output/specs/spec-restructure-codebase/SPEC.md'
  - '{project-root}/_bmad-output/planning-artifacts/architecture/architecture-job-search-automation-2026-11-09/ARCHITECTURE-SPINE.md'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** Every action is a separate `python <script>.py` call through 22 root shims (step 1 scaffolding), so the root stays cluttered and the dashboard, `.mcp.json` and the hot-jobs mod are tied to shim filenames (CAP-6, AD-8 step 2).

**Approach:** Add a `job <verb> …` console script (`pyproject.toml`) that bootstraps once and forwards to the stage module unchanged; make the dashboard, user-facing hints, `.mcp.json` and the mod use it or module paths; delete all root shims.

## Boundaries & Constraints

**Decisions:**
- Verbs → modules: `run` (run), `list` (list_jobs), `hot` (hot_jobs), `fetch` (gmail_retrieve), `auth` (gmail_auth), `triage`, `dedup`, `describe`, `add-description` (add_description), `evaluate` (evaluator), `score` (scorer), `review`, `apply` (apply_job), `skip` (skip_job), `follow-up` (followup), `outcome`, `unlink` (unlink_duplicate), `calibration`, `compare-models` (compare_models), `backup`, `migrate` (migrate_to_sqlite), `mcp` (mcp_server).
- Install: `pip install -e .` into the global Python 3.12 (`job.exe` in its `Scripts/`, on PATH; `.mcp.json`'s `python` finds the package). No venv.
- Command name is `job`, not `jobs` (human, review loop 1): `jobs` is a bash/zsh/Git Bash builtin that shadows the console script. No `jobs` console script remains installed.

**Always:**
- `jobsearch/cli.py` `main()`: one verb→module table; `enter_repo_root()` before anything else; set `sys.argv = ["job <verb>", *rest]`; `runpy.run_module(module, run_name="__main__")`. Each module keeps its own argument parsing and exit codes. No business logic in `cli.py`.
- `job`, `job -h|--help` print the verb list (verb + one-line purpose) and exit 0; unknown verb → error naming the verb + the list on stderr, exit 2. The CLI prints nothing else.
- `jobsearch/__main__.py` calls `cli.main()`, so `python -m jobsearch <verb>` works without installing.
- `pyproject.toml`: setuptools backend, `requires-python >=3.11`, dependencies from `requirements.txt` (keep the file), `[project.scripts] job = "jobsearch.cli:main"`, package discovery limited to `jobsearch*`.
- Dashboard copies `job <verb> <index>` (no `python ` prefix), incl. batch buttons (`job skip --all-waiting`, `job evaluate --all-pending`) and unlink.
- User-facing `.py` command strings in `jobsearch/` (usage lines, "→ next" hints, "run X first" errors, `gmail_retrieve`'s "python triage.py <file>" hint, docstring usage blocks) use the `job` form.
- `.mcp.json`: `python -m jobsearch.ui.mcp_server` (needs the editable install). Mod spawns `['python', '-m', 'jobsearch.ui.hot_jobs', '--json', …]` with `cwd: PROJECT`; its evaluator detector also fires on `job evaluate …` and `python -m jobsearch.scoring.evaluator …`, and still ignores mere mentions (`cat evaluator.py`, `git diff …`).
- `jobsearch/run.py` keeps `-m` children. `test_mcp_stdout.py` passes. Tests never open `data/jobs.db` or `config/profile.toml`.
- README (Use section, map intro, Bootstrap row, install step `pip install -e .`) and AGENTS.md drop shim wording and use `job <verb>`.

**Never:**
- Change behaviour, scoring, `SCORE_DIMENSIONS`, `job_id`, or module argument syntax.
- Rename module files, or add a second dispatcher (no per-verb argparse in `cli.py`).
- Keep any root `*.py`. Touch `config/` data or `ARCHITECTURE_V2.md`.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Dashboard command | `job skip 3` from any cwd | same as old `python skip_job.py 3` | same exit codes |
| Module usage | `job describe` (no index) | module's usage message, now naming `job describe` | exit as today |
| Help | `job` / `job --help` | verb list | exit 0 |
| Unknown verb | `job frobnicate 3` | stderr: unknown verb + list | exit 2 |
| Uninstalled | `python -m jobsearch list --status triaged` from repo root | same as `job list …` | N/A |
| MCP | `.mcp.json` starts `python -m jobsearch.ui.mcp_server` from another cwd | server at repo root, stdout JSON-RPC only | N/A |

</frozen-after-approval>

## Code Map

- `jobsearch/ui/list_jobs.py:180-205,325,484,489` -- `_copy_button_html` prefixes `python `; `_actions_for_status`, unlink and batch commands are the only command strings. Docstring `:5-9,30,49` and footer `:567-570`.
- Hint/usage strings: `actions/{add_description:60,127, apply_job:155,200, describe:42, followup:112, outcome:52,65, review:108,126,163, unlink_duplicate:25}`, `scoring/{triage:96,105,108, evaluator:568}`, `ingest/gmail_retrieve:256,459`, `store/store.py:804,846`, `ingest/email_parser:241`; module docstring `Usage:` blocks. `hot_jobs.py:64` stderr prefix and `run.py:40,63,80` labels may keep module names. Source-file references (`email_router.py`, `parsers/{portal}.py`) stay.
- Shims to delete (22): every root `*.py`. Template in `skip_job.py`.
- `jobsearch/bootstrap.py` docstring -- entry points become `cli`, `mcp_server`, `hot_jobs`.
- `tests/test_shims.py` -- replace with `tests/test_cli.py`: table covers every `__main__` module except `email_parser` and each target `find_spec`s; help/unknown-verb exit codes; argv forwarding + `enter_repo_root` before `run_module` (mocked); `python -m jobsearch skip --help` from temp cwd exits 0 (argparse, no DB); `python -m jobsearch.ui.mcp_server` answers `initialize` from temp cwd (port the existing shim test, keep its stdin-race fix); no root `*.py` remain; keep the `run` child-argv and abort tests.
- `tests/test_follow_up.py:82` -- expects `followup.py 3`.
- `mods/hot-jobs/hooks/register.tsx:28-43,152` and `tests/register.test.tsx:75-111,224` -- regex, argv, expectations.
- `.mcp.json` (gitignored, local edit only).
- `.gitignore` -- add `*.egg-info/`, `build/`.
- `README.md:14,51,80-93`, `AGENTS.md:6,11,17,21`.

## Tasks & Acceptance

**Execution:**
- [x] `pyproject.toml`, `jobsearch/cli.py`, `jobsearch/__main__.py` -- the CLI.
- [x] `jobsearch/ui/list_jobs.py` + hint/usage strings listed above -- `job` form.
- [x] root `*.py` -- `git rm` all 22; `jobsearch/bootstrap.py` docstring.
- [x] `tests/test_cli.py` (replaces `test_shims.py`), `tests/test_follow_up.py`.
- [x] `mods/hot-jobs/hooks/register.tsx`, its test -- module path + new evaluator forms.
- [x] `.mcp.json`, `.gitignore`, `README.md`, `AGENTS.md`.
- [x] `pip install -e .` (global Python 3.12) and smoke-test; the old `jobs.exe` is gone from `Scripts/`.
- [x] Review-loop-1 patches (Triage Log #2–#8): test batch/unlink buttons via `_section_html`/`_duplicate_row_html` (temp DB); tomllib test that `project.scripts.job` resolves to `cli.main` and `dependencies` equal `requirements.txt` lines; name `job <verb>` in `run.py:40,63,80`, mod "hot_jobs failed" text and `mods/hot-jobs/types/index.d.ts`; `mcp_server.py:115`, `add_description.py:16`, `evaluator.py:12` say `job list`; mod regex: `job` alternative anchored to command start or a separator (`^`, `|`, `;`, `&`, `(`, `&&` + optional whitespace/env assignments), module path only after `-m\s+`, with tests for `echo "run job evaluate 3"` and `python -c "…jobsearch.scoring.evaluator…"` not firing; `__main__.py` under `if __name__ == "__main__":`; realign dedup/backup/mcp_server usage comments.

**Acceptance Criteria:**
- Given the change, when listing root `*.py`, then none exist.
- Given a rebuilt dashboard, when grepping `data/dashboard.html` for `python ` or `\.py ` in copy buttons, then nothing matches and every button reads `job <verb> …`.
- Given `grep -rnE "python [a-z_]+\.py" jobsearch README.md AGENTS.md`, then nothing matches.
- Given `python -m unittest discover -s tests`, then all pass.

## Implementation Notes

- Loop 0 (commits d3ceac4, 473be65) built everything with the name `jobs`; loop 1 renames on top of it rather than reverting (human-approved).

## Spec Change Log

- **Loop 1 (intent_gap, Triage #1):** `jobs` is a POSIX shell builtin, so `jobs evaluate 3` in bash/Git Bash hits the builtin. Human chose the name `job`; recorded in Decisions, command name replaced throughout the spec, Triage #2–#8 patches added as a task. Avoids: dashboard commands and the mod's detector silently failing in POSIX shells. KEEP: runpy forwarding in `cli.py`, verb table and descriptions, `test_cli.py` structure (incl. the MCP stdin-race handling and the describe-usage test), `.mcp.json`/mod module paths, `.gitignore` entries.

## Review Triage Log

| # | Source | Finding | Verdict | Evidence / route |
|---|---|---|---|---|
| 1 | edge, blind (mod), edge (claim) | `jobs` is a bash/zsh/Git Bash builtin: dashboard commands, AGENTS.md `jobs list`, and the mod's `jobs evaluate` match all hit the builtin in POSIX shells | high | Verified: `bash -c 'jobs evaluate 3'` → "no such job", exit 1, though `jobs.exe` is on PATH. Command name fixed by intent/CAP-6. intent_gap |
| 2 | verification-gap | Batch and unlink copy-button commands not asserted | low | No test reaches `_section_html`/`_duplicate_row_html`. patch (moot pending #1) |
| 3 | verification-gap, edge, blind | `pyproject.toml` entry point and deps unverified; deps duplicated from requirements.txt by hand | low | No test reads pyproject. patch: tomllib test (moot pending #1) |
| 4 | verification-gap, blind | `run.py:40,63,80`, mod "hot_jobs.py failed", `types/index.d.ts` name old scripts | low | Code Map allowed module names in run.py; still direct. patch (moot pending #1) |
| 5 | blind | `mcp_server.py:115` tool description, `add_description.py:16`, `evaluator.py:12` say `list_jobs.py` | low | Visible to Claude in tool schema. patch (moot pending #1) |
| 6 | edge | Mod regex fires on `echo "run jobs evaluate 3"` and `python -c "…jobsearch.scoring.evaluator…"` | low | Alternative 2 allows a space inside quotes; module path not tied to `-m`. patch (moot pending #1) |
| 7 | blind | `__main__.py` lacks `__name__` guard; test exclusion of it is dead | low | Direct. patch (moot pending #1) |
| 8 | blind | dedup/backup/mcp_server usage comments misaligned | low | Direct. patch (moot pending #1) |
| 9 | edge, blind | Non-editable `pip install .` anchors REPO_ROOT in site-packages | low | README says `-e` only; fix adds a guard; unlikely. rejected |
| 10 | edge | `.claude/settings.local.json` allowlist names deleted scripts | low | Local agent config. defer |
| 11 | verification-gap | Mod tests not in `unittest discover` | low | Pre-existing harness split. rejected |
| 12 | blind | No migration note (old `.mcp.json`, old dashboard, schedulers) | low | `.mcp.json` updated; dashboard regenerates on next `jobs list`; no scheduler exists. rejected |
| 13 | blind | Unknown verb gives no "did you mean" | low | New feature, not a defect. rejected |
| 14 | blind | `email_parser` debug entry point not in CLI/docs | low | Excluded by spec (library, AD-9); usage line names `-m` path. rejected |
| 15 | blind | README `.mcp.json` text omits `jobs mcp`, interpreter caveat | low | Instruction is correct for the chosen global install. rejected |
| 16 | blind | Mod ignores PowerShell-tool runs; fires on `jobs evaluate --help` | low | PowerShell gap pre-existing; `--help` cost ~1 s, rare. rejected |
| 17 | blind, edge, verification-gap (loop 1) | Mod `job` branch misses `job evaluate` on a later line of a multi-line Bash command | medium | Verified with node: `"cd /c/x\njob evaluate 3"` → false. patch (add `\n` to separator class) |
| 18 | edge, blind (loop 1) | Mod misses `time job …`, `env X=1 job …`, two assignments, single-quoted path | low | Real but rare; each fix adds alternation branches. rejected |
| 19 | blind, verification-gap (loop 1) | `_copy_button_html` docstring says `jobs …` | low | Direct. patch |
| 20 | edge, blind (loop 1) | Stale script names: `triage.py:188` (gmail_retrieve.py), `review.py:25` (apply_job.py) | low | Direct. patch. `evaluator.py:282` names the module in a code comment: false |
| 21 | blind (loop 1) | `bootstrap.py` docstring line not reflowed | low | Direct. patch |
| 22 | blind (loop 1) | README says the mod needs `pip install -e .`; says `job run` "from the repo root" | low | Mod runs with `cwd: PROJECT`; `job` anchors itself. patch |
| 23 | blind (loop 1) | AGENTS.md "Verified … against de042c6" stamp stale | low | Agent-context file. defer |
| 24 | blind, edge (loop 1) | Non-editable install; dependency duplication; migration note; did-you-mean; bare `python` interpreter | low | carried #9, #3 (now tested), #12, #13, #15 |
| 25 | blind (loop 1) | `evaluate_job` error names CLI verbs although MCP callers reach it | low | Claude has the `add_description` tool in context; message correct for CLI. rejected |
| 26 | blind (loop 1) | README Gmail setup doesn't name `job auth`; `scorer.py` mentions `data/jobs/` | low | Pre-existing doc gaps. rejected |
| 27 | blind (loop 1) | `job mcp` path has no stdout test | low | Same runpy path as every verb (tested); `.mcp.json` uses the tested `-m` module. rejected |
| 28 | blind (loop 1) | `cli.main` calls `enter_repo_root()` before `--help` | false | Spec Always: bootstrap "before anything else"; chdir + .env load has no visible effect. |
| 29 | blind, edge (loop 1) | `_main_modules()` string match; no-root-`*.py` test trips on scratch files | low | Single-quote form unused in repo; the second is the AC by design. rejected |
| 30 | edge (loop 1) | Python 3.14 argparse derives `prog` from `__main__.__spec__`, so `python -m jobsearch skip --help` would say `python -m jobsearch` | maybe-false | Only the uninstalled path on ≥3.14; machine runs 3.12. Settle by running the subprocess test on 3.14. Would be low. rejected |
| 31 | verification-gap (loop 1) | Reworded "run X first" / usage messages mostly untested | low | Pre-verified; filed disposition defer. defer |

## Design Notes

- Forwarding with `runpy` (as the shims did) keeps each module's CLI the single source of truth; `sys.argv[0] = "job <verb>"` makes argparse `usage:` lines read correctly for free.
- Two commits keep history readable: (1) CLI + pyproject + tests, (2) shim deletion, strings, mod, docs.

## Verification

**Commands:**
- `python -m unittest discover -s tests` -- all pass.
- `job --help`, `job list --status triaged`, `job hot --json`, `job skip` (usage) from repo root and `$TEMP` -- read-only, same output as the old scripts.
- `job list --no-browser`, then inspect `data/dashboard.html` copy buttons.

**Manual checks:**
- Restart Claude Code: the `job-search-automation` MCP tools connect; `/hot-jobs` answers.

---
title: 'Move personal config to TOML'
type: 'refactor'
created: '2026-11-10'
status: 'done'
baseline_commit: 'df15d6b41a23b8729d6cf5a8b9d6d119dfa05cf4'
route: 'dispatch'
review_loop_iteration: 0
context:
  - '{project-root}/_bmad-output/specs/spec-restructure-codebase/SPEC.md'
  - '{project-root}/_bmad-output/planning-artifacts/architecture/architecture-job-search-automation-2026-11-09/ARCHITECTURE-SPINE.md'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** The candidate profile (`profile.py`) and the company blocklist (`company_blocklist.txt`) are tracked files full of personal data, so the repo can't be shown (CAP-4).

**Approach:** Move both into `config/` as data: personal `config/profile.toml` and `config/company_blocklist.txt` (gitignored), invented `*.example.*` copies (committed). They are read only by a new `jobsearch/config.py` that exposes today's names (spine AD-7).

## Boundaries & Constraints

**Always:**
- Carry the profile and the blocklist over without changing their substance: every value Python sees stays equal to what it is today (compare once with a throwaway script; don't commit the script).
- `jobsearch/config.py` is the only code that opens files in `config/`, using stdlib `tomllib`. It exposes `PROFILE_SUMMARY`, `HOME_BASE`, `MAX_COMMUTE`, `LOCAL_AREA_KEYWORDS`, `HIGH_MATCH_SIGNALS`, `AUTO_PASS_SIGNALS`, `KNOWN_GAPS`, `TARGET_ROLES`, `CV_ROOT`, `CV_VERSIONS`, `recommendable_cv_versions()` and a blocklist reader.
- TOML format: the summary is a `"""` string, CV paths and `CV_ROOT` are `'…'` literal strings, and the explanatory comments from `profile.py` carry over as TOML comments.
- A missing personal file (profile or blocklist) raises an error that names the example to copy. It never silently falls back to the example.
- Tests load `config/profile.example.toml` / `config/company_blocklist.example.txt` explicitly and never open the personal files.
- Paths stay relative to the repo root, like `store.DB_PATH`.
- Update the AGENTS.md substance rule and the README Config rows to the new paths in the same change.

**Never:**
- Change `SCORE_DIMENSIONS`, prompt text or scoring behaviour.
- Create `bootstrap.py`, `model.py` or move any other module (stories 3–4).
- Put personal data (name, town, employers, CV paths, blocked companies) in any tracked file, including the examples.
- Add a dependency.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Personal profile present | `config/profile.toml` exists | `config.X` values equal today's `profile.X` | N/A |
| Profile missing | no `config/profile.toml` | first access to a profile value raises | message names `config/profile.example.toml` and says to copy it |
| Blocklist missing | no `config/company_blocklist.txt` | reading the blocklist raises | message names `config/company_blocklist.example.txt` |
| Blocklist parsing | comments, blank lines, mixed case | lowercased names, comments and blanks dropped (today's rules) | N/A |
| CV version without a file | TOML entry omits `human` / `machine` | the dict has that key set to `None`, as today | N/A |
| Fresh clone (no personal files) | `import evaluator`, `import mcp_server` | import succeeds; nothing is read until a value is used | N/A |

</frozen-after-approval>

## Code Map

- `profile.py` -- source of the profile (200 lines). Becomes `config/profile.toml`, then is deleted from the tree. Holds `recommendable_cv_versions()` (moves into `config.py` unchanged, with its docstring).
- `company_blocklist.txt` -- 7 lines (header comments + 3 names). Becomes `config/company_blocklist.txt`, then is deleted.
- `evaluator.py:41-52` -- `from profile import (…)`. Names used at call time in `is_local_location` (:112), `build_evaluation_prompt` (:136-172). Docstring mentions at :107 and :570.
- `triage.py:48-55` -- `from profile import (…)`. Used in the prompt at :260-281.
- `apply_job.py:38` -- `from profile import CV_VERSIONS`. Used at :53, :57, :77-78 (`spec.get(v)`). Docstring mention at :15.
- `scorer.py:19,83` -- takes `CV_VERSIONS` through `evaluator`. Point it at `config`.
- `gmail_retrieve.py:54,151-160,332` -- `BLOCKLIST_FILE` and `load_company_blocklist()` (missing file → `[]` today). Replace with the `config` reader. Keep `is_blocked` as is.
- `tests/test_cv_versions.py:19` -- imports from `profile`. `tests/test_work_type.py` calls `build_evaluation_prompt`. Test modules that import config consumers: `test_cv_versions`, `test_follow_up`, `test_mcp_stdout`, `test_ordering`, `test_work_type`.
- `.gitignore` -- add `config/profile.toml` and `config/company_blocklist.txt`.
- `README.md:50-51` -- Config rows. Link the example files; say the personal copies are local-only.
- `AGENTS.md:13` -- substance rule. Rename to `config/profile.toml` and `config/company_blocklist.txt`. AGENTS.md is untracked; edit it anyway.
- `ARCHITECTURE_V2.md` -- historical; leave its `profile.py` mentions.
- Root `profile.py` shadows the stdlib `profile` module; deleting it removes that.

## Tasks & Acceptance

**Execution:**
- [x] `config/profile.toml` -- write from `profile.py`, same values -- personal copy, local only.
- [x] `config/company_blocklist.txt` -- copy the root file -- personal copy, local only.
- [x] `.gitignore` -- ignore both personal files -- CAP-4.
- [x] `config/profile.example.toml`, `config/company_blocklist.example.txt` -- same keys and comments, with an invented persona and invented companies -- committed examples.
- [x] `jobsearch/__init__.py`, `jobsearch/config.py` -- loader per Design Notes -- the only reader.
- [x] `evaluator.py`, `triage.py`, `apply_job.py`, `scorer.py`, `gmail_retrieve.py` -- `from jobsearch import config` and read `config.X` at call time. Update the docstring mentions -- lazy access keeps imports working in a fresh clone.
- [x] `profile.py`, `company_blocklist.txt` -- `git rm` -- personal data out of the tree.
- [x] `tests/test_cv_versions.py` and the other consumer-importing tests -- load the example explicitly at module top -- tests never open personal files.
- [x] `tests/test_config.py` -- cover the I/O matrix (temp dirs; missing-file messages; blocklist parsing; `None` defaults; example has every exposed name) -- unit tests.
- [x] `README.md`, `AGENTS.md` -- new paths -- docs follow the move.

**Acceptance Criteria:**
- Given the change, when `git ls-files` runs, then it lists `config/*.example.*` and none of `profile.py`, `company_blocklist.txt`, `config/profile.toml`, `config/company_blocklist.txt`.
- Given the personal TOML, when compared with the deleted `profile.py` (from `HEAD`), then every exposed name has an equal value.
- Given the personal files are temporarily moved away, when `python -m unittest discover -s tests` runs, then it passes.

## Implementation Notes

## Spec Change Log

## Review Triage Log

| # | Source | Finding | Verdict | Evidence / route |
|---|---|---|---|---|
| 1 | blind, edge | Missing profile: run.py lets gmail_retrieve mark mail read, then triage fails | low | Same as before (missing `profile.py` also failed only at triage). Personal file exists in daily use; up-front guard adds complexity. rejected |
| 2 | blind, edge | Blocklist read after Gmail connect + fetch; missing file gives traceback, no summary | low | `gmail_retrieve.py:294-323`; moving the call to the top of `main()` is a direct correction. patch |
| 3 | blind, edge | README Setup has no step to copy `config/*.example.*`; closing "not committed" line omits them | low | Only the module table mentions it. patch |
| 4 | blind | AGENTS.md "never commit personal data" list lacks `config/profile.toml` / blocklist | low | Fix edits agent-context file. defer |
| 5 | blind | ARCHITECTURE_V2 §9 constraint 6 still names `profile.py` | low | AGENTS.md says §9 binds; doc is agent context. defer |
| 6 | blind, edge | Partial/malformed profile gives bare `KeyError`/`TOMLDecodeError` | low | Real, but only after hand-breaking the file; fix adds validation. rejected |
| 7 | blind | `human_long` not defaulted to `None` | false | Old `profile.py` also had `human_long` only on `ops_support`; callers use `.get`. Identical shape. |
| 8 | blind | Missing-file message suggests copying to default path when a custom path was passed | low | Only tests pass custom paths; message still names the missing path. rejected |
| 9 | blind | Personal config no longer versioned/backed up | low | Files live in OneDrive (version history); adding to `backup.py` is new behaviour. rejected — mention to user |
| 10 | blind | `config.py` docstring cites "spine AD-7", untracked doc | low | Reader can't resolve it; direct deletion. patch |
| 11 | verification-gap | No test calls `build_triage_prompt` with the example profile | medium | Pre-verified: a misspelled `config.X` in triage now fails only at runtime. patch |
| 12 | verification-gap | Nothing tests that `gmail_retrieve.main` applies `config.company_blocklist()` | low | Pre-verified; needs Gmail injection refactor. defer |
| 13 | edge | List key written as a string becomes letters | low | Same behaviour as a string in old `profile.py`; guard adds complexity. rejected |
| 14 | edge | `hasattr`/`getattr` default before load raises `FileNotFoundError` | false | No caller or test does this; tests load the example first. |
| 15 | edge | Tests load relative example path; fail when run from another cwd | low | `python tests/test_x.py` from `tests/` now fails at import; anchoring to `ROOT` is a direct correction. patch |

## Design Notes

`config.py` loads lazily through a module-level `__getattr__` (PEP 562), so importing consumers never reads a file. `load(profile_path=None)` reads a profile into module globals (default `PROFILE_PATH = Path("config/profile.toml")`). Tests call `config.load(config.EXAMPLE_PROFILE_PATH)` before using values. Consumers must use `config.X` and never `from jobsearch.config import X`: that would load at import time and freeze the values that tests swap.

```toml
[candidate]
summary = """..."""
[location]   # home_base, max_commute, local_area_keywords
[match]      # high_match_signals, auto_pass_signals, known_gaps, target_roles
[cv]
root = 'C:\...'
[cv.versions.ops_support]
label = "..."
human = 'For humans\...'
```

TOML has no null: a missing `human` / `machine` becomes `None`. `PROFILE_SUMMARY` is `.strip()`ped. `company_blocklist(path=None)` keeps today's parsing rules.

Behaviour change, per AD-7: a missing blocklist used to mean "block nothing". Now it raises.

## Verification

**Commands:**
- `python -m unittest discover -s tests` -- expected: all pass.
- Same command with `config/profile.toml` and `config/company_blocklist.txt` renamed away -- expected: all pass.
- Throwaway script: `git show HEAD:profile.py` executed into a dict and compared with `jobsearch.config` loaded from the personal TOML -- expected: identical values (blocklist too).
- `git ls-files config profile.py company_blocklist.txt` -- expected: only the two example files.

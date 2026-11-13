---
title: 'Build the clean fresh repository'
type: 'chore'
created: '2026-11-11'
status: 'done'
baseline_commit: '5e8a407ad8284bc647a8d003b7b8b0dcf91cface'
route: 'dispatch'
review_loop_iteration: 0
context:
  - '{project-root}/_bmad-output/specs/spec-restructure-codebase/SPEC.md'
  - '{project-root}/_bmad-output/planning-artifacts/architecture/architecture-job-search-automation-2026-11-09/ARCHITECTURE-SPINE.md'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** The restructured code is ready, but the repo's history still holds Alfredo's profile, his blocklist, his career facts and his application stats, so it can't be shown (CAP-7, AD-10).

**Approach:** Make a fresh clone of `galician-branch` in a new folder and run `git filter-repo` on it. Drop `profile.py` and `company_blocklist.txt` from every commit, and rewrite the remaining personal mentions in file contents and commit messages. Prove the result with a full history search and a test run in a fresh clone. Nothing is pushed.

## Boundaries & Constraints

**Decisions:**
- Strip set (the personal data the search must not find):
  1. `profile.py` and `company_blocklist.txt` in every commit.
  2. The career passage in `ARCHITECTURE_V2.md` §6.2/§6.3: the Visa bullet, the Eurobits→Tink migration, the ticket and backlog figures.
  3. Repeats of the same data elsewhere:
     - the README example subjects that name blocklisted companies;
     - the docstring example in the root `gmail_retrieve.py`;
     - the home-region place names in the old `tests/test_work_type.py`;
     - two commit messages (home town and nearby cities; blocklist names).
  4. Application stats (human decision):
     - the body of §5.5: tracker name, row counts, the outcome/Match/CV/portal tables, quoted notes, contact names, companies applied to;
     - its repeats in `ARCHITECTURE_V2.md`: §3.4 aging evidence, the CV_VERSIONS 14/58 note, "58 applications" in the phase prompts, the High-vs-Medium restatement at ~1460, §12 network outcomes and tracker at ~1702-1706, and the same practice-application quote in §5.3-legacy;
     - its repeats in the `calibration.py` docstring: the 58-row count, the "prior GitHub tracker", the High-vs-Medium finding. Edit only the comments.
     All of it is replaced with a short neutral summary.
  5. Triage-note stats (human decision): the counts in §5.3-legacy (102 files, 239 notes, the PASSED/UNCLEAR/CLOSED/APPLIED table) and the §5.4 rejection-reason frequency table, which get a neutral summary. The three handling rules and the list of format variants stay.
  6. Phase 3.5 (human decision): the ITIL statement and the real posting ID (`tecdata_8454547`, also at ~1146-1148 in older versions) become neutral, e.g. "a posting required a certification the profile lacked".
- Kept, and not searched for: the first name `Alfredo`; the commit author identity; `OneDrive` (backup history at `ARCHITECTURE_V2.md:1140`, the old `.gitignore`); the generic `_EXPLORATORY_MARKERS` phrases.
- Content is replaced, not deleted:
  - Use the invented values already in `config/*.example.*` (Initech/Hooli, Exampleton/Sampleville) and neutral wording.
  - §5.5 keeps its five `5.5.x` headings, each with a neutral finding of one or two sentences, because code comments cite `§5.5.2`–`§5.5.5`.
- New repo location (human decision): `C:\Users\allav\dev\job-auto`.
- Order (human decision, option B):
  - The clean repo is built from `galician-branch` only, and David's `gemini` branch is not merged.
  - David ports his work onto the clean repo afterwards, with his profile in his local `config/profile.toml`.
  - Nothing is pushed in this story.
- The new repo's only ref is `refs/heads/master`, which is the filtered `galician-branch`. It has no remote, no tags (not even `v1.0`) and no `refs/replace`. `_bmad*`, AGENTS.md and CLAUDE.md are absent; they were never in history.
- Before the filter, one normal commit on the original `galician-branch` applies the same neutral wording to `ARCHITECTURE_V2.md` and `jobsearch/scoring/calibration.py`. Both repos then end with the same HEAD tree. This adds a commit and rewrites nothing.
- Install `git-filter-repo` with pip into the global Python 3.12. It is a dev tool, not a project dependency.

**Always:**
- Keep the replacement files, callback and search-term file outside both repos, in the scratchpad: they contain the personal strings. Pass their absolute paths. Write them with LF line endings and no blank lines.
- Build the search terms from the strip set: the surname, the home town and cities, employers, CV file names and CV root, the blocklist names, the stats figures, quoted notes and contact names. Leave out everything on the "kept" list.
- Positive control: the same search on the original repo must report hits.
- Run the tests in a fresh clone of the new repo with `PYTHONPATH` set to that clone.

**Never:**
- Rewrite, force-push, fetch into, or gc the original repo. Run filter-repo with `--force`.
- Push the new repo or add a remote to it.
- Change code behaviour, `config/` data, `SCORE_DIMENSIONS` or module names. The only module edit allowed is to the `calibration.py` comments.
- Write the personal strings into any tracked file of either repo.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Filter | fresh `--no-local --no-tags` clone, untouched | rewritten history; author dates kept; emptied commits pruned | fresh-clone check fails: delete and re-clone, never `--force` |
| Search miss | a term still found after the filter | — | add a rule, delete the new repo, rebuild from a new clone |
| HEAD parity | tree hashes differ | — | stop and report the diff |

</frozen-after-approval>

## Code Map

- `profile.py`, `company_blocklist.txt`: in history up to `7ef7e00^`; never at HEAD. Use `git show <rev>:profile.py` for each version when building terms.
- `ARCHITECTURE_V2.md`:
  - `:558-570`: §6.2/§6.3 career passage, identical since `689dfa5`.
  - `:439-539`: §5.5, the five subsections.
  - `:380-432`: §5.3-legacy counts and the §5.4 table. `:1351-1353`: the Phase 3.5 ITIL fact and posting ID (check for other `tecdata_8454547` mentions).
  - Repeats: `:255-256`, `:405-407` (the quote in §5.3-legacy), `:779-783`, `:813`, `:1443-1445`, `:1459-1462`, `:1467`, `:1702-1706`.
  - Leave bare `§5.5.x` references alone (`:261,366,376,1405,1427,1430,1470`).
  - Earlier versions differ in line numbers, so match on text, not lines.
- `jobsearch/scoring/calibration.py:5-8,24-25`: comment repeats. Root `calibration.py` (history) has the same text at `:17-18,24-25`.
- `README.md` in `21c84eb`..`de042c6`: the blocklisted company names.
- `gmail_retrieve.py` (root) in `3953317`..`df15d6b`: the docstring example.
- `tests/test_work_type.py` in `de042c6`..`df15d6b`: the home-region names.
- Commit messages of `de042c6` and `3953317`. No other messages carry personal data.
- Tag `v1.0` points to an ancestor of `galician-branch` (`783ab40`). `--no-tags` keeps it out.

## Tasks & Acceptance

**Execution:**
- [x] `ARCHITECTURE_V2.md`, `jobsearch/scoring/calibration.py` (original repo): apply the neutral wording for strip-set items 2, 4, 5 and 6. Run the tests, then commit on `galician-branch`.
- [x] scratchpad `replacements.txt`, `messages.txt`, `blob_callback.py`, `terms.txt`: the exact neutral text, per historical variant. Use `--blob-callback` for the multi-line passages and `--replace-text` only for single-line literals that cannot match the neutral text.
- [x] `pip install git-filter-repo`.
- [x] `C:\Users\allav\dev\job-auto`: in this order:
  1. `git clone --no-local --no-tags --single-branch --branch galician-branch <orig> C:\Users\allav\dev\job-auto`
  2. `git filter-repo --invert-paths --path profile.py --path company_blocklist.txt --replace-text … --replace-message … --blob-callback … --replace-refs delete-no-add`
  3. `git branch -m galician-branch master`
- [x] Run the checks below and record commit counts and results in Implementation Notes.
- [x] `_bmad-output/implementation-artifacts/deferred-work.md`: add the mod's absolute path.

**Acceptance Criteria:**
- Given `terms.txt`, when it is searched over every reachable blob, every commit message and `git cat-file --batch-all-objects` in the new repo, then nothing matches. The same search on the original repo reports hits.
- Given the new repo, when listing `git log --all --name-only`, then `profile.py` and `company_blocklist.txt` are absent.
- Given the new repo, when running `git for-each-ref`, `git tag -l` and `git remote -v`, then only `refs/heads/master` exists, and there are no tags and no remotes.
- Given both repos, when comparing `git rev-parse galician-branch^{tree}` in the original with `master^{tree}` in the new repo, then the hashes are equal.
- Given a fresh clone of the new repo, when running `PYTHONPATH=<clone> python -m unittest discover -s tests`, then all tests pass.
- Given the original repo, when compared with its state before this story, then the only change is the one new commit; `origin`, the tags and the other refs are untouched.

## Spec Change Log

## Review Triage Log

| # | Source | Finding | Verdict | Evidence / route |
|---|---|---|---|---|
| 1 | edge, blind | Triage-note counts survive outside §5.3-legacy: "102" at `ARCHITECTURE_V2.md:35,789`, "all 52 UNCLEAR" at `:751` | medium | Verified with grep. With them, the removed table can be partly rebuilt (52 was a row of it). patch |
| 2 | edge, blind | `:1268` "a job scored 3 with an ITIL blocker" still names the certification that Phase 3.5 neutralised | low | Verified. Direct rewording. patch |
| 3 | blind | Phase 0 "Add the missing CV version(s)" no longer says which | low | Verified. The prompt already says "ask me for the filename"; make it "ask me which variant is missing". patch |
| 4 | blind, edge | §5.5.1 dropped the 60-day threshold that §3.4 and Phase 4 cite as "Evidence from §5.5.1" | low | Verified. Restore "past 60 days" (not personal). patch |
| 5 | blind | Framing promises data that is gone: §5.5.1 "Outcome distribution", §5.4 "Counting themes…", §5.5.2 "sample too small" | low | Verified. Rename/rephrase as qualitative; code cites only the `5.5.x` numbers. patch |
| 6 | blind | §5.5.4 "low positive rate" has no comparison | low | Verified. Say "far lower than inbound contacts". patch |
| 7 | blind | §5.3-legacy "contain **lines of handwritten notes**" is ungrammatical after the cut | low | Verified. patch |
| 8 | blind | Two edited lines break the ~80-column wrap (§5.5.5; Phase 3.5 quote block) | low | Verified in the diff. patch |
| 9 | blind | "tracker kept by hand" may be untrue (it was a GitHub project) | low | Verified against the old text. "an earlier, separate tracker" is accurate. patch (doc + `calibration.py` docstring) |
| 10 | blind | The new §5.3-legacy rule-2 example reads like the §5.5.5 practice-application case | low | Verified. Use an example that is ambiguous for another reason (a note with no verdict, only a quoted JD line). patch |
| 11 | edge | §5.5.4 lost the rule that `Direct`-portal rows are inbound contacts, not applications | low | Verified that the sentence was removed. It is design guidance and not personal. patch |
| 12 | edge | §5.5.3 lost the list of CV-version spellings to merge | low | The spellings are strip-set terms (personal CV labels) by human decision. rejected |
| 13 | blind | `config/profile.example.toml` has "ITIL 4 Foundation"; §6.2 says "three CVs" | false | The example file is invented content (the real profile said ITIL 5). "three CVs" identifies nothing. |
| 14 | verification-gap | No gaps: prose only | — | No action. |

## Design Notes

- **Use a blob callback.** The §5.5 text varies between commits, so the `--blob-callback` maps every historical variant to the neutral text. `--replace-text` reads its rules file line by line and applies the rules to every blob, so it suits only single-line literals. Never write a rule that also matches the neutral text, or HEAD parity breaks.
- **Make a real copy.** `--no-local` copies the objects instead of hardlinking them. filter-repo then expires the reflogs and prunes, so the stripped blobs don't survive as unreachable objects. The `cat-file --batch-all-objects` check confirms it.

## Verification

**Commands** (`T` = the absolute path of `terms.txt`, `N` = the new repo):
- `git -C N rev-list --all | xargs -n 50 git -C N grep -I -i -F -f T`: expected no output. Running it on the original repo gives hits (the positive control).
- `git -C N log --all --format=%B | grep -i -F -f T`: expected no output.
- `git -C N cat-file --batch-all-objects --batch | grep -a -i -F -f T`: expected no output.
- `git -C N for-each-ref; git -C N tag -l; git -C N remote -v`: expected only `refs/heads/master`.
- Tree hashes: `git -C <orig> rev-parse galician-branch^{tree}` must equal `git -C N rev-parse master^{tree}`.
- Clone N into the scratchpad, then run `PYTHONPATH=<clone> python -m unittest discover -s tests` there: all tests pass.

## Implementation Notes

- Original repo: one new commit `39bd524` on `galician-branch` ("docs: replace application and triage stats with neutral summaries"). It was amended after review from the local-only `48b6b39`. It touches only `ARCHITECTURE_V2.md` and the `calibration.py` docstring. The full suite (90 OK) ran on the first version. After the amend, the tests covering the edited files ran (`test_cv_versions`, `test_mcp_stdout`, `test_work_type`: 23 OK). Apart from `galician-branch`, every ref is unchanged, including `origin` and tag `v1.0` (`for-each-ref` diffed before and after).
- The neutral wording covers strip-set items 2, 4, 5 and 6. It also covers repeats of the same data that the Code Map did not list:
  - the §10 "existing N notes" line;
  - the Phase 0 prompt's note count and frequencies;
  - the original Phase 1 prompt's file and note counts, plus the "all N UNCLEAR notes" count in the revised Phase 1 prompt;
  - the `output/Processed/` file count in the §2 table and in the original Phase 1 prompt;
  - the ITIL example in the bulk-skip prompt;
  - a second quoted application note in Phase 3.5.
- §5.5 keeps its five `5.5.x` headings, with 5.5.1 retitled "Outcome summary". §5.5.1 keeps the 60-day threshold that §3.4 and Phase 4 cite, and §5.5.4 keeps the rule that `Direct` rows are inbound contacts. Bare `§5.5.x` references are untouched.
- Filter inputs (scratchpad, LF, no blank lines):
  - `blob_callback.py`: 32 exact multi-line pairs for `ARCHITECTURE_V2.md` and 2 for `calibration.py`, each guarded by the file's first line. Every pair matches exactly once in each of the 4 historical doc blobs and the 4 historical module blobs. The one exception is the bulk-skip ITIL pair: that passage is absent from the first doc version, so it matches there 0 times, as expected. The callback reproduces the committed HEAD blobs byte for byte, and running it twice changes nothing.
  - `replacements.txt`: 6 single-line literals (README subjects, root `gmail_retrieve.py` docstring, place names in the old `tests/test_work_type.py`).
  - `messages.txt`: 2 commit-message literals.
  - `terms.txt`: 81 terms.
- `git-filter-repo` 2.47.0 is installed with pip into the global Python 3.12. It ran without `--force` on a fresh `--no-local --no-tags --single-branch` clone.
- New repo `C:\Users\allav\dev\job-auto`: rebuilt after review from a fresh clone, with the same commands. HEAD is `9844fbf`, with 30 commits against the original's 31. The neutral-wording commit became empty and was pruned, as expected. Author names, author dates and subjects match the original's 30 earlier commits.
- Checks. grep runs with `LC_ALL=C.UTF-8`: under the default locale, this Git Bash grep 3.0 aborts with exit 134 on the term file, so exit codes were checked too.
  - Blob search over every rev: no output (grep exit 1). Original: 2370 matching lines.
  - Commit messages: no output. Original: 2 lines.
  - `cat-file --batch-all-objects --batch`: no output. Original: 395 lines. A Python casefold search cross-checked it: 0 terms hit in the new repo, and all 81 terms hit in the original.
  - `log --all --name-only`: no `profile.py` or `company_blocklist.txt`.
  - `for-each-ref`: only `refs/heads/master`. No tags, no remotes, no `refs/replace`.
  - Tree parity: both are `243b9922af40e63ea45b7e5a85979aaac9e01308`.
  - Fresh clone into the scratchpad, then `PYTHONPATH=<clone> python -m unittest discover -s tests`: 90 tests OK, with `jobsearch` imported from the clone.
- `deferred-work.md`: added an entry for the mod's absolute path, later removed (see below).
- Follow-up, mod path (after the walkthrough, at the user's request):
  - Original repo: commit `807742b` on `galician-branch` drops `PROJECT` and the `cwd:` option from `mods/hot-jobs/hooks/register.tsx`. `hot_jobs` anchors itself with `enter_repo_root()`, and the editable install makes the package importable from any folder. The test now expects no working folder and uses a neutral example path. The README now says the mod relies on the editable install. `python -m jobsearch.ui.hot_jobs --json` run from the scratchpad works.
  - `replacements.txt` (8 rules): two added that rewrite the historical mod path to `C:\\path\\to\\job-search-automation` and the test's example path to `C:\\x\\evaluator.py`. `terms.txt` (83 terms): `\allav` and `Documentos` added.
  - `job-auto` rebuilt from a fresh clone with the same commands: HEAD `5ba2de4`, 31 commits, only `refs/heads/master`, no remote.
  - Checks on the rebuild: blobs, messages and all objects show 0 hits (grep exit 1), against 1666 / 2 / 407 in the original. The Python casefold check finds 0 of 83 terms in the new repo and 83 of 83 in the original. No `profile.py` or `company_blocklist.txt` in any commit. Both trees are `fbeb0dc099a39d2cd665676f7c0a292d47ff4de0`. In a fresh clone: 90 Python tests pass, and `claude plugin test mods/hot-jobs` gives 15 passes. In the original, only `galician-branch` moved.
- Follow-up, shared docs: commit `2ee0c41` on `galician-branch` adds `AGENTS.md` (with "Alfredo's profile" made neutral), `CLAUDE.md`, a cleaned copy of the architecture spine at `docs/architecture-restructure.md` (status note added; name, Eurobits mention, collaborator note and the Drive mention made neutral), and `_bmad/` plus `_bmad-output/` in `.gitignore`. `job-auto` was rebuilt the same way: HEAD `7de50ab`, 32 commits. Every check above gives the same result, and both trees are `35a9d2e9b08e11603b754f20e0ed6df97a569d69`. 90 Python tests and 15 mod tests pass in a fresh clone.

- source_spec: `_bmad-output/specs/spec-restructure-codebase/stories/2-move-personal-config-to-toml.md`
  summary: Add `config/profile.toml` and `config/company_blocklist.txt` to AGENTS.md's "never commit personal data" list.
  evidence: Story 2 made them gitignored personal files; AGENTS.md policy list still names only data/, samples, backups, credentials/, .env.
- source_spec: `_bmad-output/specs/spec-restructure-codebase/stories/2-move-personal-config-to-toml.md`
  summary: Update ARCHITECTURE_V2.md §9 constraint 6 to name `config/profile.toml` instead of `profile.py`.
  evidence: AGENTS.md says §9 still binds; `profile.py` no longer exists after story 2.
- source_spec: `_bmad-output/specs/spec-restructure-codebase/stories/2-move-personal-config-to-toml.md`
  summary: Test that `gmail_retrieve.main()` filters jobs with `config.company_blocklist()`.
  evidence: No test covers main's blocklist use; needs the Gmail service injectable first (fits story 4/5 refactor).
- source_spec: `_bmad-output/specs/spec-restructure-codebase/stories/3-package-skeleton-with-bootstrap-and-model.md`
  summary: Make `gmail_retrieve._load_seen_keys` build `Job(...)` and call `key()`/`title_signature()` instead of rebuilding the identity tuples by hand.
  evidence: Lines ~205-238 duplicate `Job.key()` logic (split on " · ", lowercase, tuple shapes); pre-existing, but contradicts the one-identity rule now stated in `jobsearch/model.py`.
- source_spec: `_bmad-output/specs/spec-restructure-codebase/stories/3-package-skeleton-with-bootstrap-and-model.md`
  summary: Point ARCHITECTURE_V2.md's `Job.key()`/`title_signature()` references (lines ~33, 82, 107, 835) at `jobsearch/model.py`.
  evidence: §3.2 is referenced by §9, which AGENTS.md says still binds; the code moved in story 3.

- source_spec: `_bmad-output/specs/spec-restructure-codebase/stories/4-move-modules-into-pipeline-stage-folders.md`
  summary: Make triage's Anthropic client lazy (like `evaluator._get_client`) so importing `jobsearch.scoring.triage` without a key doesn't exit the process.
  evidence: `triage.py` checks the key and `sys.exit`s at import; tests now need a placeholder key (`FAKE_API_ENV`) since `load_dotenv` was removed.
- source_spec: `_bmad-output/specs/spec-restructure-codebase/stories/4-move-modules-into-pipeline-stage-folders.md`
  summary: Refresh AGENTS.md: stale "Verified … de042c6" stamp, add `scorer.py` to the API-cost list, and decide whether CLAUDE.md/AGENTS.md get tracked.
  evidence: AGENTS.md now describes the `jobsearch/` layout absent from de042c6; README lists `scorer.py` as costing money, AGENTS.md does not.

- source_spec: `_bmad-output/specs/spec-restructure-codebase/stories/5-single-jobs-cli.md`
  summary: Update `.claude/settings.local.json` allowlist entries that still name deleted root scripts (`python list_jobs.py`, `python compare_models.py`, …) to `job <verb>`.
  evidence: Review Triage #10; entries are orphaned and the `job` forms now prompt for permission.
- source_spec: `_bmad-output/specs/spec-restructure-codebase/stories/5-single-jobs-cli.md`
  summary: Refresh the AGENTS.md bmad:context stamp ("Verified 2026-11-09 against de042c6") and the "~5s" test-time figure.
  evidence: Review Triage #23; the block now describes the `job` CLI and the suite takes ~20 s.
- source_spec: `_bmad-output/specs/spec-restructure-codebase/stories/5-single-jobs-cli.md`
  summary: Add tests asserting the reworded next-step messages (`resolve_ref`, `evaluate_job`, outcome/review/apply hints) name real `job` verbs.
  evidence: Review Triage #31; only `job describe` usage is asserted, so a reverted string would pass.
- source_spec: `_bmad-output/specs/spec-restructure-codebase/stories/5-single-jobs-cli.md`
  summary: `--help` of modules whose docstring has emoji (e.g. `job skip --help` with ⏳) raises UnicodeEncodeError when stdout is piped under cp1252; set `PYTHONIOENCODING`/reconfigure stdout to UTF-8 in the CLI or drop the emoji from help text.
  evidence: Seen during verification: `job skip --help | head` fails; with `PYTHONIOENCODING=utf-8` it prints `usage: job skip …`. Pre-existing (the ⏳ was in the docstring before this story).

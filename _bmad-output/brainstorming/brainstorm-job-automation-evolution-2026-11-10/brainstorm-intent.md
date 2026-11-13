---
source: brainstorm-job-automation-evolution-2026-11-10 (.memlog.md)
date: 2026-11-10
status: confirmed by user
next: bmad-product-brief -> bmad-prd -> stories -> code (new repo)
---

# Intent: Career Path Planner

## Decision
Build a new, pipeline-agnostic **career path planner** in a **new repo**, using the full BMad flow (brief -> PRD -> stories -> code).
- The existing job-search-automation app stays as is and becomes the **first adapter**.
- career-ops (MIT, ~80k stars) becomes the **second adapter**.
- The planner also works **with no job tool** (manual CV + preferences).

## Goals (ranked)
1. Learn AI-assisted software building with BMad. Doing the thinking is part of the learning, so don't reuse things just to save effort.
2. Showcase for job hunting.
3. Make money.

## Rationale
- The most valuable asset is accumulated judgment data (skips, reasons, score feedback, calibration), not code.
- Options weighed: A evolve own app, B adopt career-ops, C planner as a separate layer fed by any pipeline, D greenfield rebuild. **C chosen.** Learning happens on the new part, the tested plumbing is reused, and the planner can interoperate with the career-ops community.
- The path planner is the gap the user finds most exciting to build.

## Product concept
- **Core reframe:** a job is one type of *step*. A step is any actionable thing that moves the user closer to the goal: a bridge job, a course, formal training, meeting someone, a trip, relocating. The planner scores any step by gap closed vs. cost.
- **Pathfinder (GPS model, not an atlas):** keeps the far destination (target profile) but shows only the next 1-3 steps, each doable in weeks. Recalculates after each step or life change. The plan is living, never a static multi-month plan.
- **Explorer:** widens the map with options the user doesn't know about, even when they know their goal. Built on evidence: it mines adapter job data for titles the user never searched that scored high (market data, not LLM guesses).
- **Passion to path:** turns an aspiration with no path into concrete steps.

## Core rules
1. Suggest only doable, near-term steps. Nothing far-fetched (e.g. no PhD from scratch).
2. Steps build on proven experience (no "Python for beginners" for a senior SWE).
3. Respect the user's values and views in every suggestion.
4. Everything is open: location, seniority, industry, employment type (employee, freelance, startup). Nothing is hardcoded. Location is a variable, and "move to X" is itself a step.
5. The only fixed limits are user-declared **non-negotiables**, which the user can toggle on and off.
6. Every step is explainable: the gap it closes, the experience it builds on, how it fits preferences. The user can correct that reasoning, the same way score feedback works.
7. Each recalculation gives **2 steps that fit + 1 wildcard challenge, labelled as a challenge**. This avoids an echo chamber. Reactions are logged to spot "never" turning into "maybe".
8. Drive action: keep steps small and start the next one on the spot (e.g. draft the letter right away).
9. Preferences can always be edited, and they change all the time.

## Inputs and data model hints
- **5 inputs:** knowledge, training, job experience, personal traits, aspiration (who the user wants to become).
- **Target profile next to current profile.** The aspiration becomes data, and the planner measures the gap between the two.
- **Cost weights per user** (time vs. money vs. other), configurable. The planner learns them from behaviour (like calibration) and shows where stated and revealed preferences differ.
- **Non-negotiables:** the user's own constraints, toggleable. The current app's company blocklist and work-mode blockers become one user's non-negotiables, not code.
- **Versioned preference history:** a career journal of how the user's thinking changed. It doubles as showcase material.
- **Single user per install.** Each person runs their own instance: no accounts, no shared hosting. This replaces earlier "multi-user" notes. Personas are examples only; the app is open to any user (e.g. persona 2: a senior SWE on a break studying AI, location open).

## Adapters
| Adapter | Source data |
|---|---|
| job-search-automation (own app) | `jobs.db` (SQLite), calibration/feedback, MCP server |
| career-ops | `reports/*.md`, `applications.md` |
| none | manual CV + preferences |

Learned calibration is the planner's engine for two things: learning cost weights, and reacting to wildcard outcomes.

## Differentiation vs career-ops (be accurate)
- **career-ops already has partial guidance:** upskill (skill gaps across reports), training (evaluates courses against a North Star), titles (adjacent titles), project, patterns.
- **The real gap is narrower:** no forward-looking path planner (target profile -> sequence of steps), no step types beyond jobs and courses (people, trips, relocation), no living re-planning, no labelled challenges.
- **Edge from the own app:** Gmail alert ingestion (LinkedIn, Indeed, InfoJobs, Tecnoempleo, Tecdata, Wellfound, i.e. the Spanish market); calibration fed *into* the scoring prompt (career-ops: advisory only); SQLite + MCP server + Claude Code mod; a harness comparing models against own reviews; follow-up tracking.
- **career-ops is ahead on:** 55+ ATS scanners, tailored CV PDFs with fact-checking, cover letters, interview prep and story bank, support for multiple CLIs, a plugin registry, its community, READMEs in 18 languages. Don't rebuild these; reach them through the adapter.

## Out of scope / open questions
- Details were deliberately deferred (the user converged on start-new vs. improve-existing). Settle them in the brief and PRD.
- Open: tech stack and runtime of the new repo, and whether it reuses the MCP/Claude Code mod pattern.
- Open: adapter interface contract and how much data is shared vs. copied.
- Open: step catalogue and its sources for non-job steps (courses, people, events, relocation).
- Open: cost model and how weights are learned. Scoring formula for gap closed vs. cost.
- Open: a monetisation model (goal 3, lowest priority).
- Open: whether to contribute back to career-ops (e.g. a plugin).

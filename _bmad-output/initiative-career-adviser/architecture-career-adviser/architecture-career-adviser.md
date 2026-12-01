---
name: Career Adviser v1
type: architecture-spine
purpose: build-substrate
altitude: feature
paradigm: layered
scope: Shared contracts across the four Career Adviser v1 epics
status: final
created: 2026-11-27
updated: 2026-12-01
binds: [R1, R2, R3, R4, R5, R6, R7, R8, R9, R10]
sources:
  - _bmad-output/initiative-career-adviser/initiative-career-adviser.md
  - _bmad-output/initiative-career-adviser/ux-career-adviser/EXPERIENCE.md
---

# Architecture Spine — Career Adviser v1

## Design Paradigm

Layered local application. The browser presents the workflow. The local service coordinates use cases and owns mutations. Shared domain rules govern profile revisions, feasibility, plans, and progress. Storage and cloud AI adapters sit behind the service.

```mermaid
flowchart LR
  Browser["Local browser UI"] --> Service["Local application service"]
  Service --> Domain["Profile, schedule, and plan rules"]
  Service --> Files["Human-readable local files"]
  Service --> Cloud["Cloud AI API after approval"]
```

## Invariants & Rules

### AD-1 — Local runtime and state ownership [ADOPTED]

- **Binds:** R1–R3, R6–R10; all epics.
- **Prevents:** Browser-only copies and separate writers diverging from the saved local profile or plan.
- **Rule:** The browser uses the local service for saved state. The service is the sole supported writer of human-readable profile and plan files. Persist submitted intake answers, CV, constraints and assumptions, chosen direction, stage reachability, plan, progress, and history locally. Restore them on reopen and support direct navigation to previously reached stages. Viewing a stage leaves saved decisions intact.

### AD-2 — Cloud generation and credential boundary [ADOPTED]

- **Binds:** R1, R4–R6, R8, R9; all model-backed operations.
- **Prevents:** Credential leaks and unapproved cloud calls.
- **Rule:** V1 generation uses a cloud API called by the local service. Read the user-supplied key from the ignored `config/ai.toml`, created from `config/ai.example.toml`. Keep the key out of browser responses, other profile files, and logs. Users can save and review local work independently of model availability.

### AD-3 — Cloud approval policy [ADOPTED]

- **Binds:** R9 and every outbound model request and retry.
- **Prevents:** New data, changed settings, or a new stage silently inheriting an old approval.
- **Rule:** Require opt-in and disclose the information to be sent. Default to per-request approval. If the user chooses per-stage approval, limit it to the disclosed information in that stage. Requests outside the active approval scope require fresh approval. Enforce the policy in the local service immediately before transmission. Users can change the policy in the app.

### AD-4 — One calendar for feasibility and planning [ADOPTED]

- **Binds:** R4–R8; direction comparison, planning, and progress.
- **Prevents:** A recommendation being called feasible under a different schedule from the one used to create or revise its plan.
- **Rule:** Represent availability as a separate time budget for each day of the week and evaluate it against the user's target date. Use one deterministic evaluator in the local service for feasibility, plan validation, and schedule-risk checks. Treat AI estimates and proposed actions as inputs. The service decides whether they fit.

### AD-5 — Review gate for stale plans [ADOPTED]

- **Binds:** R3–R8; intake, planning, and progress.
- **Prevents:** Edits silently replacing the active plan or letting the user log progress against an incompatible schedule.
- **Rule:** Keep the plan visible when an earlier edit changes its basis, explain the reason, and pause progress writes at the service. A declined revision leaves that state in place. Resume progress when the user accepts a compatible revision or restores inputs that make the active plan compatible. A compatible plan remains active unless the user approves replacing it.

### AD-6 — Action identity and revision history [ADOPTED]

- **Binds:** R6–R8, R10; plan generation, revisions, and follow-up measurement.
- **Prevents:** Replanning erasing completed work or carrying completion over to substantially different work.
- **Rule:** Keep stable action IDs and completion for unchanged actions. Retain removed actions in plan history. Assign a new action ID and fresh progress status to materially changed actions. Record history and update the active plan as one logical change when the user approves a revision.

## Consistency Conventions

| Concern | Convention |
| --- | --- |
| Profile edits | Submit edits through the local service. Use relevant saved inputs when deciding whether a plan needs review. |
| Local deployment | Bind the local service only to loopback addresses so the app is reachable only from the same computer. The local service is the only component that calls the cloud AI provider. |
| First-action measurement | Use the recorded issuance and action completion history so a later revision does not erase the original follow-up evidence. Leave external reporting and observation windows to the measurement decision. |

## Capability → Architecture Map

| Capability | Lives in | Governed by |
| --- | --- | --- |
| Guided intake and session restore (R1–R3) | Browser workflow and profile service | AD-1–AD-3, AD-5 |
| Compare directions and resolve infeasibility (R4–R5) | Direction use case and schedule rules | AD-2–AD-5 |
| Generate and restore full plan (R6) | Planning use case and schedule rules | AD-1–AD-6 |
| Track progress and approve replans (R7–R8) | Progress and revision use cases | AD-1, AD-3–AD-6 |
| Local execution and cloud consent (R9) | Local service and cloud adapter | AD-1–AD-3 |
| Return and first-action completion (R10) | Local progress history | AD-1, AD-6 |

## Deferred

- Epic 1 selects the starter and versions, the human-readable file format and layout, safe local write and recovery mechanics, CV formats, and the first AI provider. Finalize these before implementing their first consumers.
- Epics 2–3 settle calendar details, including date boundaries and one-off availability exceptions, before implementing feasibility and dated scheduling.
- Epic 4 defines material-change matching, schedule-risk signals, check-in delivery, and the follow-up observation window before implementing those behaviors.

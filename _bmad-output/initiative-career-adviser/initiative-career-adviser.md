---
type: initiative
title: Career Adviser v1
sources: [_bmad-output/prd-career-adviser/prd-career-adviser.md]
companions: [_bmad-output/initiative-career-adviser/ux-career-adviser/EXPERIENCE.md, _bmad-output/initiative-career-adviser/architecture-career-adviser/architecture-career-adviser.md]
risk: medium
---

# Career Adviser v1

## Description

Help a person who wants a career change and is unsure which direction to take explore feasible options, choose a direction, and work through a dated plan that can adapt as their circumstances change.

## Outcome

In a first-session usability test, the user can choose a realistic direction, explain why it fits, and leave with a dated plan and a first action that fits their week (SM-1).

## Requirements

- R1 (FR-1): Start with what the user wants to achieve, then gather their CV and relevant professional, academic, and personal context, including interests, target date, and realistic daily availability. Analyze the inputs before asking focused follow-ups.
- R2 (FR-2, RULE-1): Count the opening question and follow-ups toward a maximum of 10. Treat CV upload and option selection as separate actions. At the cap, show remaining assumptions and let the user correct them.
- R3 (FR-3): Throughout the workflow, show the current stage, what the app is doing, and what comes next.
- R4 (FR-4): Show up to three realistic directions with fit, effort, and feasibility within the deadline and daily availability. Explain which direction is recommended and let the user choose.
- R5 (FR-5, RULE-2): Explain the limiting factors for an infeasible goal and offer a nearby modification. If the user declines, keep the original goal and explain which constraints would have to change.
- R6 (FR-6): After the user chooses, show the full plan with all dated milestones and detailed actions, each with a time estimate and completion criterion.
- R7 (FR-7): Let users mark actions in progress, blocked, or done, update availability, and opt into a weekly check-in for unlogged changes.
- R8 (FR-8, RULE-2): When a schedule risk is detected, explain its cause and show a revised timeline. Apply it only if the user accepts. On decline, retain the current plan.
- R9 (FR-9, RULE-3): Run in a browser on the user's computer and keep the CV and plan there. Send information to a cloud AI provider only after opt-in, disclosure of what will be shared, and approval.
- R10 (SM-2): Track whether users return and complete their first action as a follow-up measure.

## Constraints

- Base AI recommendations on the supplied profile and constraints. Verify missing intake information at the cap, infeasible goals, feasible plans, schedule risks from blocked actions, and unapproved cloud requests (AI behavior and evaluation).
- Preserve user control over direction, goal changes, timeline revisions, and cloud processing (RULE-2, RULE-3).

## Done when

- A first-session usability test demonstrates SM-1 from goal entry through the first feasible action.
- A user can correct intake assumptions or decline a proposed goal change and continue with the applicable constraints.
- A progress update that puts the schedule at risk produces an explained revision. Declining it preserves the active plan.
- Verification confirms that the CV and plan are stored on the user's computer and that an unapproved cloud request sends no information.
- The team can measure return and first-action completion within the local data model without using it as a first-release success gate.

## Boundaries

V1 covers the local browser workflow. Hosted use, cross-device access, and automatic adoption of revised goals or timelines are outside scope. The earlier replanning experiment is separate research.

## References

- prd — _bmad-output/prd-career-adviser/prd-career-adviser.md, Features and requirements, Rules, MVP scope, Success metrics, and Open questions

- experience — _bmad-output/initiative-career-adviser/ux-career-adviser/EXPERIENCE.md, first-session interaction rules

- architecture — _bmad-output/initiative-career-adviser/architecture-career-adviser/architecture-career-adviser.md, AD-1 through AD-6

## Notes

- Open question: Engineering chooses supported CV formats, AI providers, and interrupted-analysis recovery before intake and AI implementation (OQ-1).
- Open question: Product and engineering settle risk signals and local weekly check-in behavior before progress implementation (OQ-2).
- Open question: Product defines the follow-up observation window and measurement approach before measurement (OQ-3).
- Decision: 2026-11-27 — The product owner approved the four-epic build order.

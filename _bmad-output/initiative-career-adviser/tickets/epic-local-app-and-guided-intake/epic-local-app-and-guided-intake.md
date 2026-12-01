---
type: epic
title: "Local app and guided intake"
parent: initiative-career-adviser
covers: ["R1", "R2", "R3", "R9"]
after: []
refined: true
risk: medium
---

# Local app and guided intake

## Description

The user opens the local app, enters their goal, provides a CV and context, and reviews or corrects assumptions within the 10-question cap. The app shows its stage, saves intake in the local profile, restores it on reopening, and lets users jump back to earlier stages. Any cloud processing used by intake goes through opt-in and approval.

## Outcome

A user can complete or resume a saved intake and reach direction comparison with a reviewed profile and time constraints.

## Requirements

- R1 (parent R1): Start with a goal, collect the CV and relevant context, then analyze those inputs before generating focused follow-ups. Capture the target date and a separate time budget for each day of the week.
- R2 (parent R2): Count the goal question and follow-ups toward a maximum of ten. At the cap, show remaining assumptions and allow corrections.
- R3 (parent R3): Show the current stage, what the app is doing, and what comes next. Restore submitted intake on reopen and let users revisit reached stages.
- R4 (parent R9): Run the browser app via a loopback-only local service. Save profile information and the CV locally. Cloud analysis uses a private configured key and requires opt-in and approval.

## Constraints

- Apply AD-1 through AD-3 to saved intake, credentials, and every outbound request or retry. Represent daily budgets consistently with AD-4.
- The service owns profile writes. Revisiting a stage preserves submitted answers. Edits invalidate affected analysis and preserve the rest of the intake.

## Done when

- A user completes the intake, reviews assumptions, restarts the service, and can reopen any reached stage with submitted data intact.
- Automated checks verify the total question cap across resumed sessions and exercise denied, approved, and out-of-scope cloud requests.
- The resulting profile includes reviewed context, target date, and day-by-day availability ready for Epic 2.

## Boundaries

This epic ends at a reviewed profile. Direction recommendations, full plan generation, and plan progress belong to later epics.

## References

- parent — _bmad-output/initiative-career-adviser/initiative-career-adviser.md, Requirements
- experience — _bmad-output/initiative-career-adviser/ux-career-adviser/EXPERIENCE.md, first-session interaction rules
- architecture — _bmad-output/initiative-career-adviser/architecture-career-adviser/architecture-career-adviser.md, AD-1 through AD-5

## Notes

- Decision: 2026-12-01 — Start with a goal saved through the browser and restored after a local service restart.

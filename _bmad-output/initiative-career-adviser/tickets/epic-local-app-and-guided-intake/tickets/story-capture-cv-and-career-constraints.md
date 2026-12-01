---
id: 2
type: story
title: "Capture CV and career constraints"
parent: epic-local-app-and-guided-intake
covers: ["R1", "R3", "R4"]
after: [1]
hitl: false
risk: medium
---

# Capture CV and career constraints

## Description

Collect CV, current career context, target date, and seven daily availability budgets. Let users revisit and edit submitted stages.

## Requirements

Verify: Upload a supported CV and enter different daily budgets. Reopen the app and confirm earlier stages display the submitted data.

## Acceptance checks

1. Define supported CV formats before implementation. An unsupported or unreadable CV produces a clear error and preserves the previous saved CV.
2. Save the CV locally. Enter work, education, interests, relevant circumstances, a target date, and a time budget for each day of the week. Reject invalid dates or negative time. After reopening, revisit earlier stages and verify the submitted values survive.

## References

- parent — _bmad-output/initiative-career-adviser/tickets/epic-local-app-and-guided-intake/epic-local-app-and-guided-intake.md, Requirements and Constraints
- architecture — _bmad-output/initiative-career-adviser/architecture-career-adviser/architecture-career-adviser.md, AD-1 through AD-4

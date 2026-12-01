---
id: 5
type: story
title: "Review assumptions and finish intake"
parent: epic-local-app-and-guided-intake
covers: ["R1", "R2", "R3"]
after: [4]
hitl: false
risk: medium
---

# Review assumptions and finish intake

## Description

Show remaining assumptions and let users correct them. Save the reviewed profile and expose it for direction comparison.

## Requirements

Verify: Complete a session with unresolved assumptions at question ten, correct one, reopen, and verify the reviewed profile is restored.

## Acceptance checks

1. When analysis finishes with unresolved information, including at the question cap, show each remaining assumption. Accept corrections without restarting intake or asking an eleventh question.
2. Once the user completes review, save the resulting profile, target date, daily budgets, and reached stages. Reopen and verify that an unchanged visit to an earlier stage leaves the reviewed profile intact and that editing a relevant answer requires rechecking it before handoff.

## References

- parent — _bmad-output/initiative-career-adviser/tickets/epic-local-app-and-guided-intake/epic-local-app-and-guided-intake.md, Requirements and Constraints
- architecture — _bmad-output/initiative-career-adviser/architecture-career-adviser/architecture-career-adviser.md, AD-1 through AD-4

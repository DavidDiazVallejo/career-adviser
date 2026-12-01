---
id: 4
type: story
title: "Analyze intake and ask focused follow-ups"
parent: epic-local-app-and-guided-intake
covers: ["R1", "R2", "R3", "R4"]
after: [2, 3]
hitl: false
risk: medium
---

# Analyze intake and ask focused follow-ups

## Description

Analyze the saved CV and context through the approved cloud path and show focused questions about missing information.

## Requirements

Verify: Drive stubbed analysis with missing context, a timeout, and an overlong question list. Verify recovery and the overall question limit.

## Acceptance checks

1. Analyze submitted information before asking model-generated follow-ups. Count the opening goal question and all follow-ups, including context prompts phrased as questions. CV upload and option selection are separate actions.
2. Persist the count and answered questions across restarts. Stop at ten even if the provider proposes more. On a timeout or malformed response, preserve saved answers and offer a retry through the same approval policy. Changes to source answers prevent reuse of affected analysis.

## References

- parent — _bmad-output/initiative-career-adviser/tickets/epic-local-app-and-guided-intake/epic-local-app-and-guided-intake.md, Requirements and Constraints
- architecture — _bmad-output/initiative-career-adviser/architecture-career-adviser/architecture-career-adviser.md, AD-1 through AD-4

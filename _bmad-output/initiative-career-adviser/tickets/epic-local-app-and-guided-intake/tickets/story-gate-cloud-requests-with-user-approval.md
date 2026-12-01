---
id: 3
type: story
title: "Gate cloud requests with user approval"
parent: epic-local-app-and-guided-intake
covers: ["R3", "R4"]
after: [1]
hitl: false
risk: medium
---

# Gate cloud requests with user approval

## Description

Read the configured API key in the local service and implement the reusable cloud opt-in and approval boundary.

## Requirements

Verify: Use a provider test double to count outbound requests across approved, declined, revoked, and out-of-scope cases.

## Acceptance checks

1. Choose the first provider before implementation. Missing or invalid credentials produce a setup or authentication message without exposing key material.
2. With cloud AI off or approval denied, no provider request is made. Default to approval per request. With stage approval enabled, only requests covered by the disclosed scope may proceed. Switching settings or moving outside the approved scope requires fresh approval. Apply the same gate to retries.

## References

- parent — _bmad-output/initiative-career-adviser/tickets/epic-local-app-and-guided-intake/epic-local-app-and-guided-intake.md, Requirements and Constraints
- architecture — _bmad-output/initiative-career-adviser/architecture-career-adviser/architecture-career-adviser.md, AD-1 through AD-4

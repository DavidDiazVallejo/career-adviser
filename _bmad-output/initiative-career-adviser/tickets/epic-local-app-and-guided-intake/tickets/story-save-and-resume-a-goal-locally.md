---
id: 1
type: story
title: "Save and resume a goal locally"
parent: epic-local-app-and-guided-intake
covers: ["R1", "R3", "R4"]
after: []
hitl: false
risk: medium
---

# Save and resume a goal locally

## Description

Start the loopback-only service, enter a goal in the browser, and persist it in a human-readable profile.

## Requirements

Verify: Restart the service and reopen with browser storage cleared. The goal and current stage return.

## Acceptance checks

1. Choose and document the starter, record its versions, and define the human-readable profile file and safe-write behavior before implementation.
2. Start the app using documented local setup. The service listens only on loopback. A valid goal saves through the service and survives restart. A failed write is reported and leaves the last saved goal intact.

## References

- parent — _bmad-output/initiative-career-adviser/tickets/epic-local-app-and-guided-intake/epic-local-app-and-guided-intake.md, Requirements and Constraints
- architecture — _bmad-output/initiative-career-adviser/architecture-career-adviser/architecture-career-adviser.md, AD-1 through AD-4

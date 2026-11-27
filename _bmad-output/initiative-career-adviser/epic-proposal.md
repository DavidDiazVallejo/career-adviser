# Approved Career Adviser v1 build order

Each epic leaves a usable workflow in the local browser app. The product owner approved this build order. The BMad breakdown is in [tickets.toml](tickets/tickets.toml).

| Order | Epic | What works when it lands | Dependency |
| --- | --- | --- | --- |
| 1 | Local app and guided intake | The user opens the local app, enters their goal, provides a CV and context, and reviews or corrects assumptions within the 10-question cap. The app shows its stage, saves intake in the local profile, restores it on reopening, and lets users jump back to earlier stages. Any cloud processing used by intake goes through opt-in and approval. Owns R1, R2, R9 and establishes R3. | None |
| 2 | Compare and choose a career direction | The user sees up to three options and an explained recommendation, compares the cost and feasibility, and chooses. For an infeasible goal, they can accept a nearby alternative or keep the goal and see what constraints would need to change. Save the chosen direction and recheck feasibility after relevant edits. Owns R4 and R5 and extends R3. | 1, for the reviewed profile, constraints, and AI consent |
| 3 | Generate the full dated plan | The user sees all milestones and detailed actions for the chosen direction, including action estimates and completion criteria. Save the full plan in the local profile and let users return to it directly after reviewing earlier stages. This enables the first-session usability test. Owns R6 and extends R3. | 2, for the chosen direction and constraints |
| 4 | Track progress and approve replans | The user can update action status and availability and opt into check-ins. When a schedule risk is detected, they see the cause and proposed timeline and can accept or decline it. Follow-up measurement captures return and first-action completion. Owns R7, R8, and R10 and extends R3. | 3, for the stored plan and its actions |

## Shared decisions

Agree on local storage for the profile and plan, how deadlines and availability are represented, and the cloud consent boundary before the first epic implements them. Agree on how a selected direction passes into planning and how milestone and action identities survive revisions before their producing epics land.

See the [accepted first-session interaction rules](ux-career-adviser/EXPERIENCE.md) for stage navigation, saved sessions, and edits.

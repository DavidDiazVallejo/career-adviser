---
title: Career Adviser first-session experience
status: accepted-for-now
---

# Career Adviser first-session experience

## Foundation

Career Adviser runs locally in the user's browser. The user starts with a desired career change and may still be deciding which direction to take. The [clickable mockup](mockups/first-session.html) is the visual reference for this flow. It uses a fictional profile and simulated recommendations.

## Information architecture

The sidebar shows six stages in order: Goal, CV, Follow-ups, Assumptions, Direction, and Plan. During initial intake, stages become available as the user reaches them. From any later stage, the user can jump directly to any earlier stage. Once the plan is complete, the user can review earlier stages and return directly to the plan.

## Voice and tone

State where the user is, what the app is doing, and what comes next. Keep follow-up questions short. Explain feasibility in terms of the user's deadline and available time. For a proposed change, state what would change before the user chooses.

## Component and state patterns

- **Stage navigation.** Show the current stage and which stages are available to revisit. Give the stage names meaningful labels and expose the current stage to assistive technology.
- **Saved profile.** Save submitted information for every stage in the user's local profile, including intake answers, CV, constraints, corrected assumptions, chosen direction, and the full plan. Restore progress and previously submitted information when the user reopens the app. A completed user can consult the plan or review earlier stages without repeating the intake.
- **Review and edit.** Reviewing a stage preserves existing answers and the plan. Submitting a change retains the information the user already supplied. Recheck affected comparisons or plans against the edited inputs before presenting them as current.
- **Feasibility explanation.** Show the time or effort shortfall, the suggested goal change, and any deadline or availability change it would require. The original goal remains available if the user declines the suggestion.

## Interaction and accessibility

Use keyboard-accessible controls for stage navigation, option selection, and confirmation. On a stage change, make the new heading available immediately. Show save status and explain if the session cannot be saved.

## Key flows

- **Explore and plan.** Enter a goal, add a CV, answer focused follow-ups, review remaining assumptions, compare up to three realistic directions, and choose one. The opening question and follow-ups share a cap of ten. Choosing an option and uploading a CV are separate actions. The plan shows every dated milestone and detailed action up front, with estimates and completion criteria.
- **Resolve an infeasible goal.** Review the cause and a nearby alternative. Explore the alternative with any required constraint changes disclosed, or keep the original goal, revise the deadline or available time, and check feasibility again.
- **Resume and review.** Reopen a saved session, jump back to review an answer, and return directly to the plan if the answer is unchanged. If an edit changes the basis of the plan, revisit the affected decisions with the saved information available.

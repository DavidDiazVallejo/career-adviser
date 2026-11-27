---
title: Career Adviser product requirements
template: prd
version: 1.1.0
status: final
---

# Career Adviser product requirements

## Table of Contents

- [Document purpose](#document-purpose)
- [Vision](#vision)
- [Users and journeys](#users-and-journeys)
- [Glossary](#glossary)
- [Features and requirements](#features-and-requirements)
- [Rules](#rules)
- [Non-goals](#non-goals)
- [MVP scope](#mvp-scope)
- [Success metrics](#success-metrics)
- [AI behavior and evaluation](#ai-behavior-and-evaluation)
- [Experience and platform](#experience-and-platform)
- [Data and compliance](#data-and-compliance)
- [Open questions](#open-questions)

## Document purpose

Define the first release for product, design, and engineering. The [market study](../research-career-adviser-market/research-career-adviser-market.md) informed discovery. The approved scope from the product discussion governs this release. The [replanning experiment](../experiment-career-replanning-pilot/experiment-career-replanning-pilot.md) covers one behavior within the broader product.

## Vision

Help someone who wants a career change figure out where to go and what it would take to get there. Give them realistic options based on their experience, interests, circumstances, deadline, and available time. Once they choose a direction, help them work through a dated plan they can revise as their situation changes.

## Users and journeys

- **UJ-1 · Explore a career change.** A person wants a change and is unsure which direction to take. They describe what they want to achieve, provide their CV, and answer brief follow-ups. They review any remaining assumptions, compare realistic directions, and choose one. If their goal exceeds their constraints, they can consider a nearby goal or reconsider their constraints. (FR-1–FR-5)
- **UJ-2 · Work through a plan.** The user sees the full plan after choosing a direction. They can record progress, update their availability, and opt into a weekly check-in. If a schedule risk emerges, they see its cause and a proposed timeline and decide whether to adopt it. (FR-6–FR-8)
- **UJ-3 · Choose how AI processes personal information.** The user opens the app in a browser on their own computer. If they opt into cloud AI, they can see and approve the information to be sent before transmission. (FR-9)

## Glossary

- **Career direction** — a potential career outcome the user can choose to pursue.
- **Constraints** — factors that affect feasibility, including the target date and realistic free time per day.
- **Milestone** — a dated result on the way to the chosen goal.
- **Action** — a concrete task that contributes to a milestone and has a time estimate and completion criterion.
- **Replan** — a proposed revision to the current plan and its timeline.

## Features and requirements

### Guided intake

- **FR-1.** Begin by asking what the user wants to achieve. Then request their CV and relevant information about their professional, academic, and personal situation, including interests, target date, and realistic daily availability. Analyze the information before asking focused follow-up questions about gaps and constraints.
- **FR-2.** Enforce the intake question limit in RULE-1. If information is still missing at the cap, display the assumptions and let the user correct them.
- **FR-3.** Throughout the workflow, show the current stage, what the app is doing, and what happens next.

### Direction and feasibility

- **FR-4.** Present up to three realistic career directions. For each, explain why it fits, what it would take, and how feasible it is within the deadline and daily availability. Identify the recommended direction and explain why it is the best fit. Let the user choose.
- **FR-5.** When the goal is infeasible within the stated time or effort, explain the limiting factors and suggest a nearby modification. Let the user accept or decline it. If declined, retain the original goal and explain which constraints would need to change, such as the target date or daily time commitment.

### Plan and progress

- **FR-6.** After the user chooses a direction, show the full plan up front. Include all dated milestones and detailed actions, with a time estimate and a completion criterion for each action.
- **FR-7.** Let users mark actions as in progress, blocked, or done, and update their availability. Offer an optional weekly check-in to capture unlogged changes.
- **FR-8.** Proactively propose a replan when the app detects a schedule risk. Explain the cause and show the revised timeline. Offer accept and decline actions. If declined, retain the current plan.

### Local use and cloud AI

- **FR-9.** Run in a browser on the user's computer and keep the CV and plan there. Offer cloud AI as an opt-in. Before sending information to the provider, show what will be shared and ask the user to approve.

## Rules

- **RULE-1.** Intake allows at most 10 questions, counting the opening question and all follow-ups. CV upload and option selection are separate actions.
- **RULE-2.** The user chooses the direction and decides whether to adopt a proposed goal modification or timeline revision.
- **RULE-3.** Send information to a cloud AI provider only after opt-in and approval of the information to be shared.

## Non-goals

A hosted version, cross-device access, and automatic adoption of revised goals or timelines are outside v1.

## MVP scope

V1 covers guided intake, option comparison, feasibility explanations and alternatives, the full dated plan, progress updates, optional weekly check-ins, and approval of proposed replans. It runs locally in the browser and supports opt-in cloud AI. The earlier replanning experiment is a separate research activity.

## Success metrics

- **SM-1 · First-release outcome.** In a first-session usability test, a person who starts unsure of their direction can choose a realistic option, explain why it fits, and leave with a dated plan and a first action they can fit into their week. (FR-1–FR-6)
- **SM-2 · Follow-up metric.** Track whether users return and complete their first action after receiving a plan. This measures follow-through after the first session. (FR-6–FR-8)

## AI behavior and evaluation

Use the supplied profile and constraints as the basis for recommendations. Check representative cases for missing information at the question cap, an infeasible goal, a feasible plan, a blocked action that puts the schedule at risk, and an unapproved cloud request. Confirm the relevant requirements in each case. Provider selection and failure handling are implementation decisions.

## Experience and platform

The experience runs locally in a browser. It guides the user through intake, comparison, and plan creation, with a return path for progress updates and replanning.

## Data and compliance

Keep the CV and plan on the user's computer. Cloud processing is subject to the disclosure and approval in FR-9. No external collection method is specified for the follow-up metric.

## Open questions

- **OQ-1 · Engineering, before intake and AI implementation.** Choose supported CV formats and AI providers, and define how interrupted analysis can resume. (FR-1, FR-9)
- **OQ-2 · Product and engineering, before progress implementation.** Define the schedule-risk signals and how optional weekly check-ins appear when the app runs locally. (FR-7, FR-8)
- **OQ-3 · Product, before follow-up measurement.** Define the observation window and how to measure return and first-action completion within the local data model. (SM-2)

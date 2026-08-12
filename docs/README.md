# OctoAcme Project Management Processes

Welcome to the OctoAcme Project Management Documentation Hub. This folder contains comprehensive guides for running projects at OctoAcme, covering everything from initial concept through retrospectives and continuous improvement. Use this README as your entry point to find the right process guidance for each phase of work.

## Project management summary

OctoAcme runs projects with a structured, iterative lifecycle that moves work from initiation through planning, execution, release, and retrospective. Initiation focuses on validating the business need, aligning stakeholders, and defining measurable success criteria; planning breaks approved work into shippable increments with clear acceptance criteria, estimates, and a release plan. This approach ensures teams commit to outcomes rather than lengthy upfront designs.

Day-to-day execution follows a consistent team rhythm: short daily standups to surface progress and blockers, weekly delivery syncs for cross-team coordination and risk review, and sprint demos to validate increments. Work is tracked on a project board (Backlog → Ready → In Progress → In Review → QA → Done) and small, CI-verified pull requests with acceptance criteria are required to keep velocity predictable and reviewable.

Roles are explicit: Project Managers coordinate delivery, risks, and communications; Product Managers prioritize outcomes and measure success; developers implement and test; QA validates acceptance criteria. Clear role definitions and an updated risk register reduce single-person dependencies and improve handoffs across the lifecycle.

Quality and release practices combine automated and manual safeguards — unit, integration, and smoke tests; CI security scans; manual QA where needed; and a deployment checklist with rollback plans and post-deploy verification. Regular retrospectives turn learnings into prioritized action items tracked in the backlog so the process continually improves.

## Overview

OctoAcme follows a structured, iterative project management approach centered on:

- **Customer-first delivery**: Prioritizing customer value and usability
- **Clear ownership**: Named Project Manager and Product Lead for each project
- **Data-informed decisions**: Measuring impact and iterating based on evidence
- **Psychological safety**: Encouraging feedback and learning
- **Iterative delivery**: Delivering small, testable increments

## Project lifecycle

Our projects typically move through five phases:

1. **Initiation** — Validate business need, align stakeholders, define success criteria
2. **Planning** — Break work into shippable increments, identify dependencies and risks
3. **Execution** — Build, test, review, and iterate toward milestones
4. **Release** — Deploy to production and verify success
5. **Retrospective** — Capture learnings and drive continuous improvement

## Core roles

- **Project Manager (PM)**: Coordinates delivery, schedules, risks, and communications
- **Product Manager (PdM)**: Defines outcomes, prioritizes the backlog, and measures success
- **Developers**: Implement features, collaborate on design and testability
- **QA/Testing**: Validate quality and acceptance criteria
- **Stakeholders**: Provide inputs and approvals

## Documentation index

Select the process doc that's relevant to your current phase or task:

| Document | Purpose | When to use |
|----------|---------|-------------|
| [Project Management Overview](octoacme-project-management-overview.md) | Introduction to OctoAcme's project approach, roles, and key artifacts | First read for new team members |
| [Project Initiation Guide](octoacme-project-initiation.md) | How to validate and authorize new work, align stakeholders | Starting a new project or feature |
| [Project Planning](octoacme-project-planning.md) | Breaking work into actionable plans and backlogs | After project approval, before execution |
| [Execution & Tracking](octoacme-execution-and-tracking.md) | Day-to-day execution, standups, PR workflow, quality standards | During active development |
| [Risk Management & Communication](octoacme-risks-and-communication.md) | Identifying and managing risks, stakeholder updates | Ongoing throughout project |
| [Release & Deployment Guide](octoacme-release-and-deployment.md) | Standardized release process and deployment checklist | Preparing for production release |
| [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md) | Running retrospectives and tracking improvement action items | After sprint, release, or milestone |
| [Roles & Personas](octoacme-roles-and-personas.md) | Detailed descriptions of team roles and responsibilities | Understanding team structure and accountability |

## Getting started

1. **New to OctoAcme?** Start with the [Project Management Overview](octoacme-project-management-overview.md)
2. **Starting a new project?** Follow the [Project Initiation Guide](octoacme-project-initiation.md)
3. **In execution?** Reference [Execution & Tracking](octoacme-execution-and-tracking.md) and [Risk Management & Communication](octoacme-risks-and-communication.md)
4. **Ready to ship?** Review the [Release & Deployment Guide](octoacme-release-and-deployment.md)
5. **Wrapping up?** See [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md)

## Key artifacts

Across all phases, you'll work with:

- Project Charter / One-pager
- Roadmap and Release Plan
- Sprint/Iteration Backlog
- Acceptance Criteria & Definition of Done
- Risk Register
- Retrospective notes and action items

## Communication cadence

- Weekly sync between PM + PdM
- Twice-weekly standups for delivery team (or as agreed)
- Monthly stakeholder updates
- Ad-hoc escalations as needed

## Contributing to these docs

To propose updates, improvements, or new sections to the OctoAcme process documentation, use the [Add Content to Project Management Process Docs](../.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml) issue template.

### Acceptance criteria

- [ ] Content aligns with existing process docs
- [ ] Update improves clarity or closes a documented gap
- [ ] Proposed content has been reviewed with stakeholders (if needed)

# OctoAcme Project Management Process Docs

This repository contains the OctoAcme project management process library. This README indexes the process documents and provides an overview of the project management processes used by OctoAcme.

## Overview of OctoAcme Project Management Processes

OctoAcme operates a structured yet agile project management framework built on five core principles: customer-first delivery, iterative development, clear ownership, data-informed decisions, and psychological safety. The organization follows a well-defined lifecycle spanning initiation, planning, execution, release, and retrospective phases.

At the heart of this framework are four primary roles—Project Managers who coordinate delivery and manage risk, Product Managers who define outcomes and prioritize the backlog, Developers who implement features and ensure quality, and QA/Testing professionals who validate acceptance criteria. This role clarity ensures that each team member has distinct responsibilities while working toward shared project goals. Key artifacts—including Project Charters, roadmaps, sprint backlogs, acceptance criteria, and risk registers—serve as the connective tissue that keeps projects aligned and transparent throughout their lifecycle.

OctoAcme emphasizes structured communication and visibility across all levels of the organization. Teams operate on a consistent cadence: daily standups focused on blockers and progress, weekly syncs between Project Managers and Product Managers, and monthly stakeholder updates. During execution, the team uses project boards with standardized columns (Backlog, Ready, In Progress, In Review, QA, Done) to track work in real-time. Pull requests are kept small (≤400 lines) and require automated testing, linting, and at least one approval before merging. Risk management is proactive, with a simple Risk Register tracking ID, description, impact, likelihood, owner, mitigation plan, and status.

Quality assurance is embedded throughout OctoAcme's execution process rather than treated as a final gate. The team maintains a Definition of Done that encompasses unit tests for new logic, integration tests where applicable, end-to-end smoke tests for critical flows before release, and security scanning in the CI pipeline. Planning is thorough and participatory: kickoff meetings align stakeholders and the delivery team, the backlog is prioritized with estimates, and dependencies are captured and escalated during weekly syncs. Finally, OctoAcme completes its lifecycle with systematic retrospectives and continuous improvement, capturing learnings and tracking improvements to ensure sustainable, transparent delivery that scales across cross-functional projects.

## Quick Summary of OctoAcme Project Management Processes

- **Initiation**: Validate ideas with a Project One-pager, identify stakeholders, define success metrics, and decide go/no-go for planning.
- **Planning**: Break approved initiatives into shippable backlog items, estimate, map milestones, define Definition of Done, and record risks and dependencies.
- **Execution & Tracking**: Use project boards, small PRs, CI checks, daily standups, and weekly delivery syncs to track progress and resolve blockers.
- **Release & Deployment**: Follow pre-release checks (tests, security scans, release notes), deploy via automated pipelines when possible, and run post-deploy verifications.
- **Retrospective & Continuous Improvement**: Run retros after sprints/releases/incidents, capture action items, and track improvements in the backlog.

## Links to Process Documents

- [Project Management Overview](./octoacme-project-management-overview.md) — High-level overview of core principles, roles, artifacts, and communication cadence
- [Project Initiation Guide](./octoacme-project-initiation.md) — How to validate and approve new project initiatives
- [Project Planning](./octoacme-project-planning.md) — Breaking down initiatives into actionable backlogs and release plans
- [Execution & Tracking](./octoacme-execution-and-tracking.md) — Day-to-day workflows, PR practices, quality standards, and blocker escalation
- [Risk Management & Communication](./octoacme-risks-and-communication.md) — Managing risks, dependencies, and stakeholder communication
- [Release & Deployment Guide](./octoacme-release-and-deployment.md) — Pre-release checks, deployment practices, and post-deploy verification
- [Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md) — Capturing learnings and driving process improvements
- [Roles & Personas](./octoacme-roles-and-personas.md) — Detailed definitions of Developer, Product Manager, and Project Manager roles

## How to Propose Changes

Use the repository's "Add Content to Project Management Process Docs" issue template to propose additions or updates. Select "&lt;new document&gt;" if you are proposing a brand new process document.

### Acceptance Criteria for Updates

- Content aligns with existing process docs
- Update improves clarity or closes a documented gap
- Proposed content has been reviewed with stakeholders (if needed)

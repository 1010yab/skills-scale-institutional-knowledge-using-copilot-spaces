# OctoAcme — Project Management Docs

Welcome to the OctoAcme Project Management Docs! This README serves as your entry point to understand and navigate OctoAcme's project management processes. Here you'll find a summary of our core approach and links to detailed guidance for every stage of the project lifecycle.

## Project Management Process Summary

OctoAcme follows a structured five-phase project lifecycle designed to ensure customer-first delivery with clear ownership and data-driven decisions. The process begins with **Initiation**, where new project ideas are validated through a lightweight Project One-pager that captures the business need, success metrics, and stakeholder alignment. Once approved, the project moves into **Planning**, where the team breaks work into shippable increments, creates a prioritized backlog with acceptance criteria, and identifies dependencies and risks. Throughout **Execution**, the team maintains daily standups (15 min), weekly delivery syncs, and regular demos while tracking progress using GitHub Projects and a standardized PR workflow. The **Release** phase applies rigorous pre-deployment checks including passing CI/security scans and smoke tests, followed by **Retrospectives** to capture learnings and drive continuous improvement.

### Core Organizational Structure

The organizational structure centers on three core personas with distinct responsibilities:

- **Project Managers** coordinate delivery, manage schedules, risks, and communications to ensure on-time, in-scope delivery
- **Product Managers** define what should be built by owning the vision, prioritizing the backlog, and measuring outcomes
- **Developers** design, build, and test features while collaborating on design reviews and estimating work

This clear ownership model is supported by a regular communication cadence including weekly PM-to-PdM syncs, twice-weekly standups, and monthly stakeholder updates, with formal escalation paths for blockers moving from team-level to PM to Product Lead to Sponsor as needed.

### Quality & Risk Management

Quality assurance and risk management are embedded throughout the lifecycle. The Execution phase requires unit tests for new logic, integration tests where applicable, end-to-end smoke tests for critical flows, and security scanning in CI, with manual QA for feature acceptance when needed. The team maintains a Risk Register throughout the project, identifying and assessing risks by impact and likelihood, and implements a three-level blocker escalation protocol during daily standups. Stakeholder communication follows a template-based approach with weekly status updates that surface progress, next steps, risks, and decisions needed, while incident communication includes triage summaries and blameless retrospectives to support organizational learning.

---

## Documentation Index

For detailed guidance on each phase and topic, refer to the following documents:

| Document | Purpose |
|----------|---------|
| [Project Management Overview](./octoacme-project-management-overview.md) | High-level introduction to OctoAcme's approach, principles, roles, and lifecycle |
| [Project Initiation Guide](./octoacme-project-initiation.md) | Validation, stakeholder alignment, and go/no-go decisions for new projects |
| [Project Planning](./octoacme-project-planning.md) | Breaking work into shippable increments, backlog creation, and dependency management |
| [Execution & Tracking](./octoacme-execution-and-tracking.md) | Day-to-day execution, team rhythm, PR workflows, quality standards, and blocker escalation |
| [Risk Management & Communication](./octoacme-risks-and-communication.md) | Risk identification, lifecycle management, and stakeholder communication strategies |
| [Release & Deployment Guide](./octoacme-release-and-deployment.md) | Pre-release requirements, deployment checklists, and rollback procedures |
| [Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md) | Capturing learnings and converting them into actionable improvements |
| [Roles & Personas](./octoacme-roles-and-personas.md) | Detailed role definitions, responsibilities, and communication patterns for each persona |

---

## Quick Start

**New to OctoAcme?** Start here:
1. Read the [Project Management Overview](./octoacme-project-management-overview.md) to understand our principles and lifecycle
2. Review the [Roles & Personas](./octoacme-roles-and-personas.md) document to understand team structure
3. Navigate to the relevant phase documentation as your project progresses

**Seasoned team member?** Use the Documentation Index above to jump directly to the guidance you need.

---

## Key Principles

- **Customer-first**: Prioritize customer value and usability
- **Iterative delivery**: Deliver small, testable increments
- **Clear ownership**: Each project has named PM and Product Lead
- **Data-informed decisions**: Measure impact and iterate based on evidence
- **Psychological safety**: Encourage feedback and learning

---

## Feedback & Updates

These documents are living artifacts. If you identify gaps, ambiguities, or improvements, please create an issue using the [Add Content to Project Management Process Docs](../.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml) template.
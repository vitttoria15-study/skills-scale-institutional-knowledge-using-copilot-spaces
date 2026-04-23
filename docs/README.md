# OctoAcme Project Management Docs

Welcome! This README provides a high-level introduction to OctoAcme's project management processes and links to all detailed workflow documents. These docs are designed to support onboarding, drive discoverability, and ensure all team members use standardized, up-to-date processes.

## Project Management Processes Overview

OctoAcme follows a **lifecycle-based approach** to project management spanning five phases: **Initiation, Planning, Execution, Release, and Close & Retrospective**. The framework is grounded in customer-first principles, iterative delivery, and clear ownership. 

### Key Phases

**Initiation & Planning:** Teams validate business needs and create a lightweight Project One-pager defining the problem statement, success metrics, stakeholders, and timeline. Once approved, the Planning phase breaks work into shippable increments, establishes acceptance criteria, estimates scope, and identifies dependencies.

**Execution & Tracking:** Work is tracked via a GitHub Projects board (Backlog → Ready → In Progress → In Review → QA → Done), with progress monitored through daily standups and weekly delivery syncs. Small pull requests (≤400 lines) with linked issues and clear acceptance criteria are the standard, requiring at least one approval and passing CI/security scans before merge.

**Roles & Communication:** OctoAcme defines three core roles—**Project Managers** (coordinate schedules, risks, communications), **Product Managers** (define outcomes, prioritize backlog, measure success), and **Developers** (implement features, collaborate on design, maintain code quality). Communication follows a regular cadence: daily standups for the delivery team, weekly syncs between PM and Product Manager, and monthly stakeholder updates, with ad-hoc escalation paths for blockers.

**Quality & Risk Management:** Quality assurance and risk management are embedded throughout execution via unit tests, integration tests, end-to-end smoke tests, and security scanning in CI. A Risk Register tracks identified risks with impact, likelihood, ownership, and mitigation plans, reviewed weekly. After each sprint or milestone, teams conduct retrospectives to capture learnings and convert them into actionable improvements with assigned owners and due dates.

## Docs Index

- **[Project Management Overview](./octoacme-project-management-overview.md)** — Concise introduction to OctoAcme's approach, principles, roles, and key artifacts
- **[Project Initiation Guide](./octoacme-project-initiation.md)** — Steps to validate business needs, align stakeholders, and authorize work
- **[Project Planning](./octoacme-project-planning.md)** — Turn approved initiatives into actionable plans and backlogs
- **[Execution & Tracking](./octoacme-execution-and-tracking.md)** — Manage day-to-day execution, team rhythm, and progress tracking
- **[Risk Management & Communication](./octoacme-risks-and-communication.md)** — Identify, manage, and communicate risks and dependencies
- **[Risk Register Template](./octoacme-risk-register-template.md)** — Template for tracking project risks
- **[Stakeholder Communication Plan Template](./octoacme-stakeholder-communication-plan-template.md)** — Template for planning stakeholder communications
- **[Project Board Setup Guide](./octoacme-project-board-setup-guide.md)** — Guide for setting up project tracking boards
- **[Release & Deployment Guide](./octoacme-release-and-deployment.md)** — Standardize feature releases and reduce deployment risk
- **[Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md)** — Capture learnings and drive iterative improvements
- **[Roles and Personas](./octoacme-roles-and-personas.md)** — Detailed descriptions of key roles and responsibilities
- **[Master Project Lifecycle Checklist](./octoacme-master-project-lifecycle-checklist.md)** — Comprehensive checklist for all project phases

## Quick Start for New Team Members

1. **Read this README** to understand OctoAcme's overall approach
2. **Review [Project Management Overview](./octoacme-project-management-overview.md)** for principles and roles
3. **Dive into phase-specific docs** as you join a project (Initiation → Planning → Execution → Release → Retrospective)
4. **Bookmark the [Roles and Personas](./octoacme-roles-and-personas.md)** document to understand your responsibilities and those of collaborators

## Key Principles

- **Customer-first:** Prioritize customer value and usability
- **Iterative delivery:** Deliver small, testable increments
- **Clear ownership:** Each project has named Project Manager and Product Lead
- **Data-informed decisions:** Measure impact and iterate based on evidence
- **Psychological safety:** Encourage feedback and learning
- **Continuous improvement:** Capture learnings and drive actionable change

## Contributing to These Docs

Found a gap or have an improvement? Use the **[Add Content to Project Management Process Docs](../.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml)** issue template to request updates.

---

*Last updated: 2026-04-23*
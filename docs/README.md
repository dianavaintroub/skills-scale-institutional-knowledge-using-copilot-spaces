# OctoAcme Project Management Docs

## Overview
This repository centralizes OctoAcme's project management knowledge and processes, serving as a living reference for how we deliver cross-functional projects. These documents provide guidance for Project Managers, Product Managers, Developers, QA teams, and Stakeholders on how to initiate, plan, execute, and release projects effectively.

OctoAcme's project management approach is grounded in customer-first principles and iterative delivery. Projects follow a structured lifecycle: **Initiation** (validating business need and aligning stakeholders), **Planning** (defining scope, resources, and milestones), **Execution and Tracking** (building, testing, and iterating on features), **Release and Deployment** (safely shipping to production with rollback plans), and **Retrospective** (capturing learnings to improve future work). Each phase emphasizes clear ownership, data-informed decisions, and psychological safety to encourage feedback and continuous improvement.

Communication is central to OctoAcme's process. Teams maintain regular cadences including weekly PM-PdM syncs, twice-weekly standups, and monthly stakeholder updates. Status updates follow consistent templates to ensure transparency, and we rely on a single source of truth—such as project READMEs or release docs—to keep everyone aligned. Risk management is continuous, with teams identifying, assessing, and mitigating risks throughout the lifecycle, and escalating issues through clear paths when needed.

Quality assurance is embedded at every stage. Developers follow PR best practices including code reviews and comprehensive testing. All projects use CI pipelines with automated builds, tests, and security scans before merging. Release processes include pre-release checklists, staging validations, smoke tests, and documented rollback plans. These practices ensure that features meet acceptance criteria, maintain high test coverage, and ship reliably to customers while minimizing production incidents.

## Process Documentation

- [OctoAcme Project Management Overview](octoacme-project-management-overview.md) — High-level introduction to our approach, roles, and key artifacts
- [Project Initiation Guide](octoacme-project-initiation.md) — Steps to validate project ideas and create a lightweight plan
- [Project Planning Guide](octoacme-project-planning.md) — How to define scope, resources, milestones, and dependencies
- [Execution and Tracking](octoacme-execution-and-tracking.md) — Managing day-to-day delivery, standup cadences, and progress monitoring
- [Risk Management & Communication](octoacme-risks-and-communication.md) — Identifying risks, maintaining a risk register, and stakeholder communication templates
- [Release & Deployment Guide](octoacme-release-and-deployment.md) — Release types, pre-release checklists, deployment steps, and rollback procedures
- [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md) — Capturing learnings and action items after project completion
- [Roles and Personas](octoacme-roles-and-personas.md) — Definitions of key roles including PM, PdM, Developers, and QA

## How to Use These Docs

- Start with the [Project Management Overview](octoacme-project-management-overview.md) for context on our principles and lifecycle
- Reference specific guides as needed during your project phases
- Keep these docs updated as processes evolve—they are living artifacts
- Add project-specific documentation to your project repo's `.copilot/` directory so Copilot Spaces can use it as context

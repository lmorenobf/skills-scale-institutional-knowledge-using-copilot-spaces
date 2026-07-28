# OctoAcme Project Management Docs

This README provides a single entry point to OctoAcme's project management process documentation. It summarizes the core workflows, roles, communication cadence, and quality practices used across projects and links to the full process documents in this folder.

## Overview

OctoAcme follows a lightweight, iterative lifecycle that moves work from initiation through planning, execution, release, and retrospective. Projects begin with a Project One-pager to validate the business need, define measurable success criteria, and identify stakeholders. Approved initiatives move into planning where the team breaks work into prioritized backlog items, estimates scope, defines the Definition of Done, and captures dependencies and risks.

During execution, teams use a project board with clear columns (Backlog, Ready, In Progress, In Review, QA, Done), small, focused pull requests, and CI checks before requesting reviews. Daily standups surface blockers and dependencies while weekly delivery syncs provide progress updates and escalate risks. Pull requests should include linked issues and acceptance criteria, and at least one approval is required before merging as per repository policy.

Releases follow a checklist—passing CI and security scans, release notes, rollback plans, and smoke tests—along with post-deploy verification. After milestones and releases, retrospectives are used to capture actionable improvements and feed them back into the backlog. A simple Risk Register is maintained and reviewed regularly to track impact, likelihood, owners, and mitigation actions.

## Links to process documents

- [Project Management Overview](./octoacme-project-management-overview.md)
- [Project Initiation Guide](./octoacme-project-initiation.md)
- [Project Planning](./octoacme-project-planning.md)
- [Execution & Tracking](./octoacme-execution-and-tracking.md)
- [Risk Management & Communication](./octoacme-risks-and-communication.md)
- [Release & Deployment Guide](./octoacme-release-and-deployment.md)
- [Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md)
- [Roles & Personas](./octoacme-roles-and-personas.md)

## How to use this README

- Use this file as the single entry point for onboarding and sharing process guidance.
- Update or add process docs in this folder and maintain these links.
- To link a PR to an issue, reference the issue in the PR description (e.g., "Closes #2") so GitHub links them automatically.

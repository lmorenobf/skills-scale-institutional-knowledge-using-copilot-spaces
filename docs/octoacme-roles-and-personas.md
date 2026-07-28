# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Additional Personas (new)

The following personas are recommended additions to clarify responsibilities, improve handoffs, and reduce ambiguity across the delivery lifecycle.

### Release Manager
- Role Summary: Coordinates release planning and execution to ensure safe, timely deployments.
- Responsibilities:
  - Maintain the release calendar and scheduling policies
  - Approve deployment readiness (checks, smoke tests, runbooks)
  - Maintain rollback and mitigation plans
  - Coordinate cross-team release tasks (QA, Ops, Support)
- Decision Authority: Can approve or delay a release when readiness criteria are not met.
- Key Interactions: PM (schedules releases), Technical Lead (deployment readiness), QA (verification), Support/SRE (post-deploy monitoring).
- Typical Handoff: Technical Lead signals freeze -> Release Manager performs production readiness checks -> Release Manager schedules deployment window.

### Technical Lead
- Role Summary: Owns technical direction, architecture decisions, and technical risk management for the project.
- Responsibilities:
  - Define architecture and key technical decisions
  - Review designs and critical PRs
  - Mentor and unblock developers
  - Identify technical risks and mitigation plans
- Decision Authority: Makes final technical trade-off decisions within scope agreed with Product/PM.
- Key Interactions: Developers (implementation and code reviews), PM (estimates and risks), Release Manager (deployment readiness).
- Typical Handoff: Completes design and hands over deployment checklist to Release Manager.

### Support Liaison (Customer / Support Advocate)
- Role Summary: Represents support and customer-facing concerns throughout delivery and after release.
- Responsibilities:
  - Maintain operational runbooks and known-issue lists
  - Coordinate triage and escalation paths
  - Communicate customer-impacting issues to the project team
- Decision Authority: Authorizes customer communications for incidents (in coordination with PM/comms).
- Key Interactions: Support/Helpdesk, PM, SRE/ops, Product for customer messaging.
- Typical Handoff: During release, confirm monitoring and alerting thresholds with SRE and Release Manager.

### Security / Compliance Owner
- Role Summary: Ensures that security, privacy, and compliance requirements are captured, implemented, and validated.
- Responsibilities:
  - Review designs for security implications
  - Define required scans and acceptance criteria
  - Approve remediation plans and sign off on compliance checkpoints
- Decision Authority: Can block a release for unresolved security compliance issues.
- Key Interactions: Technical Lead, Developers (fixes), QA (security tests), PM (risk escalation).
- Typical Handoff: Security sign-off required before Release Manager marks release as ready.

### Data Analyst / Measurement Owner
- Role Summary: Defines and validates success metrics, instrumentation, and dashboards used to evaluate project outcomes.
- Responsibilities:
  - Define key metrics and instrumentation requirements
  - Validate telemetry and dashboards pre- and post-release
  - Produce analysis to support product decisions
- Decision Authority: Confirms that tracking meets success criteria for release analytics.
- Key Interactions: PdM (success criteria), Developers (instrumentation), PM (reporting).
- Typical Handoff: Confirms instrumentation and dashboards are in place before launch; provides early signals after release.

### UX / Design Lead
- Role Summary: Owns user-facing design quality, accessibility, and usability validation.
- Responsibilities:
  - Create and review UI/UX designs and prototypes
  - Ensure accessibility and usability standards are met
  - Run or coordinate usability testing
- Decision Authority: Approves final UI changes; can require additional UX work before release.
- Key Interactions: PdM (requirements), Developers (implementation), QA (acceptance).
- Typical Handoff: Delivers final assets and acceptance criteria to Developers; participates in release reviews.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

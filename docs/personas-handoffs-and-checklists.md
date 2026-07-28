# Personas: Handoffs & Checklists

This companion document provides practical checklists and example handoffs for the personas defined in octoacme-roles-and-personas.md. Add to the docs/ folder and reference from the main personas file.

## Release Manager — Pre-release checklist
- [ ] Confirm all PRs merged for this release (linked to milestone)
- [ ] CI all-green and security scans passed
- [ ] Smoke tests defined and automated where possible
- [ ] Rollback plan documented and tested (if applicable)
- [ ] Stakeholders notified (support, SRE, product)
- [ ] Post-release verification plan (metrics & owners) ready

## Technical Lead — Cut / Freeze checklist
- [ ] Architecture/design reviewed and documented
- [ ] Major technical risks identified and mitigations in place
- [ ] Performance and load testing plan (if required)
- [ ] Handoff notes for Release Manager (deploy steps, migration notes)

## Support Liaison — Post-release monitoring checklist
- [ ] Monitoring dashboards and alerts verified
- [ ] Runbooks and escalation paths available to on-call
- [ ] Support-facing release notes ready (known issues, mitigations)
- [ ] Channel for direct reporting of customer issues established

## Security/Compliance Owner — Compliance checklist
- [ ] Security review completed and notes captured
- [ ] Vulnerabilities triaged and remedied or risk-accepted
- [ ] Required audits/scans completed and passed
- [ ] Compliance documentation updated

## Data / Measurement — Launch validation checklist
- [ ] Instrumentation for key metrics implemented
- [ ] Dashboards and alerts created
- [ ] Baseline metrics captured pre-launch
- [ ] Post-launch analysis plan assigned

## Example handoff: Technical Lead -> Release Manager
1. Technical Lead marks feature branch as release-candidate and updates a release readiness note.
2. Technical Lead attaches migration/runbook steps in the release ticket.
3. Release Manager executes readiness checklist and confirms with QA and Support Liaison.
4. Release Manager schedules deployment and notifies stakeholders.

## How to use these checklists
- Copy checklists into your project README or release ticket template.
- Automate where possible (CI checks for scans, smoke tests).
- Assign owners explicitly in the release ticket for each checklist item.

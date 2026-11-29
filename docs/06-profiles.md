---
id: SDF-DOC-profiles
type: doc
title: Profiles
status: experimental
version: 0.1.0
---

# Profiles

The workflow is the same for everyone. A **profile** sets how much documentation and ceremony surrounds it. Start with the closest profile and adjust; record skipped items as *not applicable* with a reason.

| | Solo | Team |
|---|---|---|
| People | One or two developers | Three or more, or several roles |
| Intake | Intake Manifest with the readiness result as its last section | Intake Manifest and a separate Engineering Readiness Review |
| Planning | Implementation Plan, short | Implementation Plan |
| Queries | Engineering Query Log only when a query exists | Engineering Query Log |
| Baseline | Baseline Setup Record, sections 1, 3, 5, 6, 7 | Full Baseline Setup Record |
| Change description | Pull request or commit body in the template shape | Pull request in the template shape |
| Review | Self-review: delay, diff review, [merge-ready checklist](../checklists/merge-ready.md) | Second reviewer; two for high-risk areas |
| Build and handoff | Build Record doubles as the QE Handoff Package, with the scope table added | Build Record and QE Handoff Package |
| Standards | Adopt as is; deviations only when needed | Adopt and adapt in the Baseline Setup Record |

The table covers solo and team; the [enterprise profile](#enterprise-experimental) is described below.

## Rules that do not change

Work items cite DPP IDs. Changes are reviewed before merge. The main line stays buildable. Builds are reproducible and recorded. Unclear requirements become `EQ-` items rather than silent decisions. Handoff criteria are met or the exceptions are recorded.

## Enterprise (experimental)

For organisations with several teams, formal approvals or audit needs. **Not yet used on a real project**; treat it as a starting point to be corrected by use.

Everything in the team profile, plus:

- The Engineering Readiness Review is a meeting with named approvers, and the decision is signed off by the engineering and product owners.
- Every change has a second reviewer; high-risk areas (authentication, authorisation, personal data, money, data deletion) have two, one of whom is named in the DPP risk register or security documents.
- The Implementation Plan coverage is cross-checked against the DPP Requirements Traceability Matrix at each handoff.
- The QE Handoff Package is formally accepted and the acceptance is retained as audit evidence.
- Engineering queries that change an approved DPP document are recorded with the DPP decision (`DEC-`) before work continues on the affected items.
- Exceptions to any Core standard rule are recorded with an approver and an expiry date.

Added when a real project needs more than this: separation of duties, release candidates signed by role, retention periods for evidence. Those require input from the people who will be audited, so they are not guessed here.

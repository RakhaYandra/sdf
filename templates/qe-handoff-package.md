---
id: SDF-TPL-qe-handoff-package
title: QE Handoff Package
type: template
status: experimental
version: 0.1.0
owner: engineering-lead
profiles: [solo, team]
dpp_inputs: [test-strategy]
feeds: []
---

# QE Handoff Package: [Project Name]

<details>
<summary><strong>About this template</strong> (delete this block in your copy)</summary>

| | |
|---|---|
| **Purpose** | Gives quality engineering the scope, evidence, known issues and support information to test a build. |
| **When to use** | With each build handed to QE. |
| **Owner** | Engineering Lead |
| **Required inputs** | Build Record; Implementation Plan; Engineering Query Log; Intake Manifest |
| **Expected outputs** | Handoff accepted or exceptions recorded |
| **Related documents** | Quality Engineering Framework · [Workflow](../docs/02-workflow.md) |

</details>

## 1. Identity

Build: BLD-NNN · Source revision: [id] · DPP pin: [reference from Intake Manifest]

## 2. Scope and Status

| AC | Implemented by (WI) | Status (integrated / not done / deferred) | Notes |
|---|---|---|---|
| AC-001.1 | WI-001 | integrated | |

## 3. Verification Evidence

[Developer-level check results required by the DPP Test Strategy; integration results. Link to the Build Record.]

## 4. Known Issues and Deviations

| Item | Type (defect / deviation / unfinished) | Reference (EQ-, DEC-) | Impact |
|---|---|---|---|

## 5. Test Support

[Configuration, test data needs, environment notes, accounts, switches, anything QE must know to run the build.]

## 6. Instrumentation

| ID | Implemented by | Notes |
|---|---|---|
| EVT-001 | WI-020 | |
| MON-001 | | |

## 7. Open Queries

[Open `EQ-` items and impact.]

## 8. Handoff Decision

| | |
|---|---|
| Criteria met | [list per [handoff criteria](../docs/04-dpp-integration.md#8-sdf-to-qe-handoff-criteria)] |
| Exceptions, accepted by, risk | |
| Accepted by (QE Lead) / date | |

## Completion Criteria

- [ ] All eight handoff criteria are met or exceptions are recorded with an accepter.
- [ ] Every in-scope Must AC shows an implementing work item and status.

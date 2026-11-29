---
id: SDF-TPL-implementation-plan
title: Implementation Plan
type: template
status: experimental
version: 0.1.0
owner: engineering-lead
profiles: [solo, team]
dpp_inputs: [user-stories, architecture-overview]
feeds: [change-description, build-record]
---

# Implementation Plan: [Project Name]

<details>
<summary><strong>About this template</strong> (delete this block in your copy)</summary>

| | |
|---|---|
| **Purpose** | Breaks the release scope into work items (`WI-`), each mapped to the DPP items it implements. The home of the `WI-` identifier. |
| **When to use** | After the readiness decision; keep it current during implementation. |
| **Owner** | Engineering Lead |
| **Required inputs** | Intake Manifest; User Stories; API Specification; Data Model; UI Design; Event Tracking Plan; Observability Strategy |
| **Expected outputs** | Work items with DPP mapping; sequencing; coverage check |
| **Related documents** | Change Description · Build Record · QE Handoff Package · [Workflow](../docs/02-workflow.md) |

</details>

## 1. Work Items

| ID | Title | Type | Implements (DPP IDs) | Depends on | Status |
|---|---|---|---|---|---|
| WI-001 | Slot availability query | Feature | FR-001, US-001, AC-001.1, API-002, BR-002 | WI-010 | planned |
| WI-002 | Booking creation with double-booking guard | Feature | FR-001, US-001, AC-001.2, AC-001.3, NFR-003, ADR-0001 | WI-001 | planned |
| WI-010 | Database schema baseline | Enabling | Data Model | | planned |
| WI-020 | Booking funnel events | Instrumentation | EVT-001, EVT-002 | WI-002 | planned |

> *Example (SlotWise).* IDs are illustrative.

> **Guidance:** *Type* is one of **Feature** (implements stories), **Enabling** (baseline, tooling, refactoring), **Instrumentation** (`EVT-`, `MON-`), **Defect** (finding from QE), **Security** (`SR-`) or **Quality** (work driven by an `NFR-` with no story of its own). A Feature item must cite at least one `FR-` or `US-` and the `AC-` IDs it satisfies; Quality and Security items cite the `NFR-` or `SR-` they satisfy. Items implementing nothing in DPP must be Enabling, with a one-line reason. Size items so a change can be reviewed in one sitting. *Status:* planned, in-progress, in-review, integrated, deferred, dropped. Never renumber; mark dropped items.

## 2. Coverage Check

Every in-scope *Must* acceptance criterion needs an implementing work item.

| AC | Implemented by | Status |
|---|---|---|
| AC-001.1 | WI-001 | planned |

## 3. Sequencing

[Order of work and why: dependencies, risk first, contract before consumer. A short Mermaid diagram is optional.]

## 4. Out of Plan

[Deferred DPP items and the decision that deferred them (`DEC-`).]

## Completion Criteria

- [ ] Every in-scope Must AC appears in the coverage check with a work item.
- [ ] Every work item cites DPP IDs or is labelled Enabling with a reason.
- [ ] Instrumentation and security requirements in scope have work items.
- [ ] Dependencies and sequencing are recorded.

---
id: SDFEX-implementation-plan
title: Implementation Plan: SlotWise R1
type: example
status: experimental
version: 1.0.0
dpp_inputs: [user-stories, architecture-overview]
---

# Implementation Plan: SlotWise R1

## 1. Work Items

| ID | Title | Type | Implements (DPP IDs) | Depends on | Status |
|---|---|---|---|---|---|
| WI-001 | Repository, build and automated checks baseline | Enabling | SR-008, DoD checks (Working Agreements) | | integrated |
| WI-002 | Database schema baseline | Enabling | Data Model, BR-002, ADR-0001 | | integrated |
| WI-003 | Slot availability lookup | Feature | FR-001, US-001, AC-001.1, API-001, BR-001, BR-003, NFR-001 | WI-002 | integrated |
| WI-004 | Booking creation with uniqueness guard | Feature | FR-001, US-001, AC-001.2, AC-001.3, API-002, BR-002, NFR-003, ADR-0001, ADR-0003 | WI-002, WI-003 | integrated |
| WI-005 | Confirmation and reminder through queue | Feature | FR-002, US-002, AC-002.1, AC-002.2, AC-002.3, BR-006, ADR-0002 | WI-004 | integrated |
| WI-006 | Cancel and reschedule from manage link | Feature | FR-003, US-003, AC-003.1, AC-003.2, API-003, API-004, BR-004, ADR-0003, ADR-0004 | WI-004 | integrated |
| WI-007 | Owner availability management | Feature | FR-004, US-004, AC-004.1, AC-004.2, API-005, BR-005, SR-001, SR-002, ADR-0005, UF-03 | WI-002 | integrated |
| WI-008 | Mark completed or no-show | Feature | FR-005, US-005, AC-005.1, API-006, BR-005, UF-03 | WI-007 | integrated |
| WI-009 | Funnel and status events | Instrumentation | EVT-001, EVT-002, EVT-003 | WI-004, WI-008 | integrated |
| WI-010 | Monitoring rules | Instrumentation | MON-001, MON-002, MON-003, MON-005 | WI-004, WI-005 | integrated |
| WI-011 | Input validation, encryption and audit log | Security | SR-003, SR-005, SR-007, SR-004 | WI-004 | integrated |
| WI-012 | Customer data deletion | Quality | NFR-004, SR-003 | WI-004 | integrated |
| WI-013 | Customer booking pages | Feature | FR-001, FR-002, FR-003, UF-01, UF-02, S-01, S-02, S-03, S-04, NFR-005 | WI-003, WI-004, WI-006 | integrated |

> *Example.* Status shown is as of the build handed over in [BLD-001](07-build-record.md).
> **Platform-level items not in this plan:** MON-004 (backup failure alert) and SR-006 (edge rate limiting) depend on the hosting platform; see EQ-005.

## 2. Coverage Check

Every in-scope Must acceptance criterion has an implementing work item.

| AC | Implemented by | Status |
|---|---|---|
| AC-001.1 | WI-003, WI-013 | integrated |
| AC-001.2 | WI-004 | integrated |
| AC-001.3 | WI-004, WI-013 | integrated |
| AC-002.1 | WI-005 | integrated |
| AC-002.2 | WI-005 | integrated |
| AC-002.3 | WI-005 | integrated |
| AC-003.1 | WI-006, WI-013 | integrated |
| AC-003.2 | WI-006, WI-013 | integrated |
| AC-004.1 | WI-007 | integrated |
| AC-004.2 | WI-007 | integrated |
| AC-005.1 (Should) | WI-008 | integrated |

## 3. Sequencing

```mermaid
flowchart LR
  WI-002 --> WI-003 --> WI-004
  WI-004 --> WI-005
  WI-004 --> WI-006 --> WI-013
  WI-002 --> WI-007 --> WI-008
  WI-004 --> WI-009
  WI-004 --> WI-011
```

Risk first: WI-004 (the uniqueness guard behind NFR-003 and RISK-03) is built before reminders and the interface.

## 4. Out of Plan

FR-006 waiting list (DEC-003), deferred to R2.

## Completion Criteria

- [x] Every in-scope Must AC appears in the coverage check with a work item.
- [x] Every work item cites DPP IDs or is labelled Enabling with a reason.
- [x] Instrumentation and security requirements in scope have work items.
- [x] Dependencies and sequencing are recorded.

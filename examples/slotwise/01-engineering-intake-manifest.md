---
id: SDFEX-intake
title: Engineering Intake Manifest: SlotWise R1
type: example
status: experimental
version: 1.0.0
dpp_inputs: [prd, planning-readiness-review]
---

# Engineering Intake Manifest: SlotWise R1

## 1. DPP Source

| Field | Value |
|---|---|
| DPP repository | slotwise-planning (project documents) |
| Tag pinned | `planning-r1-2026-11-27` |
| Date pinned | 2026-12-01 |
| Project manifest used | `00-foundation/project-manifest.yaml` |
| Profile (DPP) | team |

## 2. Release Scope

| Release | In-scope FR | In-scope NFR | Out of scope (deferred) |
|---|---|---|---|
| R1 | FR-001, FR-002, FR-003, FR-004, FR-005 | NFR-001, NFR-002, NFR-003, NFR-004, NFR-005 | FR-006 waiting list (DEC-003) |

## 3. Document Register

| DPP document | DPP status | Version | Needed? | Present? | Notes |
|---|---|---|---|---|---|
| PRD | approved | 1.0.0 | Required | Yes | |
| User Stories | approved | 1.0.0 | Required | Yes | US-001 to US-005 |
| Non-Functional Requirements | approved | 1.0.0 | Required | Yes | |
| Architecture Overview, ADRs | approved; ADR-0005 proposed | 1.0.0 | Required | Yes | ADR-0005 not yet accepted (EQ-002) |
| Technology Stack | approved with open items | 1.0.0 | Required | Partly | Hosting, CI and queue providers open (EQ-003) |
| Working Agreements | approved | 1.0.0 | Required | Yes | Definition of Done used by the checks |
| Test Strategy | approved | 1.0.0 | Required | Yes | Unit and integration levels owned by developers |
| Planning Readiness Review | approved | 1.0.0 | Required | Yes | "Proceed with conditions" |
| Business Rules | approved | 1.0.0 | Required | Yes | BR-001 to BR-006 |
| Data Model | approved | 1.0.0 | Required | Yes | |
| API Specification | approved | 1.0.0 | Required | Yes | API-001 to API-006 |
| UI Design, Design System, Accessibility | approved | 1.0.0 | Required (UI) | Yes | S-01 to S-04, UF-01 to UF-03 |
| Security Requirements | proposed items | 1.0.0 | Required | Yes | SR-001 to SR-008; SR-001 and SR-002 depend on ADR-0005 (EQ-002) |
| Event Tracking Plan, Observability Strategy | approved | 1.0.0 | Required | Yes | EVT-001 to EVT-003; MON-001 to MON-005 |
| Component Design | not-applicable | | Optional | No | Architecture overview is sufficient (DPP manifest) |

## 4. Gaps

| Gap | Document | Blocking? | EQ | Owner | Due |
|---|---|---|---|---|---|
| Default cancellation cutoff and time-zone rule undefined | ADR-0004 follow-up | No (workaround available) | EQ-001 | Product Manager | 2026-12-15 |
| ADR-0005 only proposed; SR-001 and SR-002 depend on it | ADR-0005 | Yes for WI-007 | EQ-002 | Architect | 2026-12-04 |
| Hosting, CI and queue providers open | Technology Stack | Yes for WI-001 | EQ-003 | Engineering Lead | 2026-12-15 |

## Completion Criteria

- [x] The DPP source is pinned to an immutable reference.
- [x] Scope is listed as DPP IDs, with deferred items named.
- [x] Every needed document is registered with its status and version.
- [x] Every gap has an `EQ-`, an owner and a due date.
- [x] Every consumed document that is not `approved` has an `EQ-` or a recorded condition.

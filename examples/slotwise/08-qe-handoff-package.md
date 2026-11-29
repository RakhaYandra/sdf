---
id: SDFEX-handoff
title: QE Handoff Package: BLD-001
type: example
status: experimental
version: 1.0.0
dpp_inputs: [test-strategy]
---

# QE Handoff Package: BLD-001

## 1. Identity

Build: [BLD-001](07-build-record.md) · Source revision: `a41c9e07d2b6` · DPP pin: `planning-r1-2026-11-27` (see the [Intake Manifest](01-engineering-intake-manifest.md))

## 2. Scope and Status

| AC | Implemented by | Status | Notes |
|---|---|---|---|
| AC-001.1 | WI-003, WI-013 | integrated | |
| AC-001.2 | WI-004 | integrated | "Nearest alternatives" = up to three same-day slots (EQ-004) |
| AC-001.3 | WI-004, WI-013 | integrated | |
| AC-002.1 | WI-005 | integrated | |
| AC-002.2 | WI-005 | integrated | |
| AC-002.3 | WI-005 | integrated | |
| AC-003.1 | WI-006, WI-013 | integrated | |
| AC-003.2 | WI-006, WI-013 | integrated | Default cutoff 24 h, salon time zone (EQ-001) |
| AC-004.1 | WI-007 | integrated | |
| AC-004.2 | WI-007 | integrated | |
| AC-005.1 | WI-008 | integrated | |

NFR-001 to NFR-005 are addressed by WI-003, WI-004, WI-005, WI-012 and WI-013; verification is QE's (TS-005, TS-010, TS-002, TS-006, TS-007).

## 3. Verification Evidence

Developer-level checks required by the DPP Test Strategy (unit and integration) pass; see the [Build Record](07-build-record.md). The integration run includes the 1,000-attempt concurrency check that supports NFR-003.

## 4. Known Issues and Deviations

| Item | Type | Reference | Impact |
|---|---|---|---|
| MON-004 backup alert not in the build | Unfinished (platform-level) | EQ-005 | QE cannot verify MON-004; not a release blocker for functional testing |
| SR-006 edge rate limiting not in the build | Unfinished (platform-level) | EQ-005 | Public endpoints are not rate limited in this build; QE should not expect SR-006 behaviour |
| FR-006 waiting list | Deferred | DEC-003 | None for R1 |

## 5. Test Support

Use the `staging` configuration set. Seed data: two salons with different time zones, three services, two staff members. The queue uses the managed provider in staging; message delivery uses the provider's test mode. A salon-time-zone cutoff test needs salons in different zones.

## 6. Instrumentation

| ID | Implemented by | Notes |
|---|---|---|
| EVT-001 | WI-009 | Emitted by the client |
| EVT-002 | WI-009 | Emitted by the booking service after the uniqueness guard |
| EVT-003 | WI-009 | Emitted when the owner saves status |
| MON-001, MON-002, MON-003, MON-005 | WI-010 | Alert thresholds as specified in the DPP Observability Strategy |

## 7. Open Queries

EQ-005 (platform-level items) is open; owner Product Manager, due 2027-02-05.

## 8. Handoff Decision

| | |
|---|---|
| Criteria met | All eight [handoff criteria](../../docs/04-dpp-integration.md#8-sdf-to-qe-handoff-criteria), with the exceptions above |
| Exceptions, accepted by, risk | MON-004 and SR-006 not testable in this build. Accepted by QE Lead 2027-01-29. Risk: low until the platform is set up by operations |
| Accepted by (QE Lead) / date | QE Lead · 2027-01-29 |

## Completion Criteria

- [x] All eight handoff criteria are met or exceptions are recorded with an accepter.
- [x] Every in-scope Must AC shows an implementing work item and status.

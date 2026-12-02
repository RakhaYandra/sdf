---
id: SDFEX-readiness
title: Engineering Readiness Review: SlotWise R1
type: example
status: experimental
version: 1.0.0
dpp_inputs: [planning-readiness-review]
---

# Engineering Readiness Review: SlotWise R1

## 1. Entry Criteria

| # | Criterion | Result | Evidence |
|---|---|---|---|
| 1 | DPP Planning Readiness Review concluded | Met | "Proceed with conditions", 2026-11-27 |
| 2 | Every Must FR has stories; every story has AC | Met | FR-001 to FR-004 → US-001 to US-004; AC-001.1 to AC-004.2 |
| 3 | In-scope NFRs have measurable targets | Met | NFR-001 to NFR-005 |
| 4 | Architecture decisions recorded; stack covers first work items | Not met (partly) | ADR-0001 to ADR-0004 accepted; ADR-0005 proposed; hosting and CI open (EQ-002, EQ-003) |
| 5 | Contracts exist where used | Met | API-001 to API-006; Data Model |
| 6 | Design exists for in-scope UI work | Met | UF-01 to UF-03, S-01 to S-04, prototype |
| 7 | Security and privacy requirements exist | Met | SR-001 to SR-008; NFR-004 |
| 8 | Working Agreements define Ready and Done | Met | DPP Working Agreements 1.0.0 |
| 9 | DPP version pinned | Met | Intake Manifest |

## 2. Engineering Risks

| Risk | Related DPP risk | Likelihood / Impact | Response | Owner |
|---|---|---|---|---|
| Concurrent booking guard harder than planned | RISK-03 | Low / High | Build WI-004 first; concurrency check in integration | Engineering Lead |
| Two engineers cannot finish R1 in 14 weeks | RISK-04 | Medium / High | Sequence by risk; FR-005 (Should) goes last | Engineering Lead |
| Provider choice delays reminder work | RISK-02 | Medium / Medium | EQ-003 due before WI-005 starts | Engineering Lead |

## 3. Unresolved Decisions

| Decision needed | EQ | Blocks which work | Owner | Due |
|---|---|---|---|---|
| Default cutoff and time-zone rule | EQ-001 | WI-006 | Product Manager | 2026-12-15 |
| Accept ADR-0005 | EQ-002 | WI-007 | Architect | 2026-12-04 |
| Choose hosting, CI and queue providers | EQ-003 | WI-001, WI-005 | Engineering Lead | 2026-12-15 |

## 4. Decision

| | |
|---|---|
| **Outcome** | Go with conditions |
| **Work that may start** | WI-001 to WI-004 (WI-001 cannot complete until EQ-003 is answered) |
| **Work that waits, and for what** | WI-005 until EQ-003 (providers); WI-006 until EQ-001 (cutoff rule); WI-007 until EQ-002 (ADR-0005); the remaining items follow their dependencies |
| **Conditions** | EQ-002 answered before WI-007 starts; EQ-003 answered before WI-001 completes; EQ-001 before WI-006 starts. Work on WI-002 to WI-004 starts now because none depends on a gap. |
| **Decided by / date** | Engineering Lead · 2026-12-01 |

## Completion Criteria

- [x] Every criterion has a result and evidence.
- [x] Each "Partial" or "Not met" has an `EQ-` or is a recorded condition.
- [x] The decision is not wider than the DPP Planning Readiness Review decision ("proceed with conditions", gaps closed by 2026-12-15).
- [x] The decision and decider are recorded.

---
id: SDFEX-query-log
title: Engineering Query Log: SlotWise
type: example
status: experimental
version: 1.0.0
dpp_inputs: [prd]
---

# Engineering Query Log: SlotWise

| ID | Date | Class | Raised by | DPP items | Question and impact | Working assumption (owner, date) | Status | Resolution |
|---|---|---|---|---|---|---|---|---|
| EQ-001 | 2026-12-01 | Gap | Engineering Lead | ADR-0004, AC-003.2, BR-004 | ADR-0004 leaves the default cutoff and time-zone rule open. Blocks WI-006. | Cutoff hours are a per-salon setting; default 24 h; evaluated in the salon's time zone (Product Manager, 2026-12-10) | closed | 2026-12-03: confirmed as assumed. ADR-0004 updated; DEC-004 |
| EQ-002 | 2026-12-01 | Gap | Engineering Lead | ADR-0005, SR-001, SR-002, BR-005 | ADR-0005 is only proposed; WI-007 needs the authorisation approach. | None; WI-007 not started | closed | 2026-12-04: ADR-0005 accepted unchanged. DEC-005 |
| EQ-003 | 2026-12-01 | Gap | Engineering Lead | Technology Stack, DEP-01, ADR-0002 | Hosting, CI, queue and message providers are open. Blocks completing WI-001 and starting WI-005. | None | closed | 2026-12-02: providers chosen; Technology Stack updated. DEC-006 |
| EQ-004 | 2026-12-08 | Clarification | Developer | AC-001.2 | "Nearest alternatives" is undefined. Blocks WI-004 tests. | Up to three open slots for the same service on the same day, nearest in time (Product Manager, 2026-12-10) | closed | 2026-12-09: confirmed. AC-001.2 clarified in User Stories 1.0.1; DEC-007 |
| EQ-005 | 2027-01-20 | Clarification | Engineering Lead | MON-004, SR-006 | MON-004 (backup alert) and SR-006 (edge rate limiting) rely on the hosting platform. Who implements them? Not in the build. | Both are set up by operations with the platform (Product Manager, 2027-02-05) | open | |

> *Example.* DEC numbers continue the DPP decision log, which ends at DEC-003 in the pinned version; DPP owners record each `DEC-` there.

## Completion Criteria

- [x] Every query cites DPP IDs and states its impact.
- [x] Answered queries link to the DPP change or decision that resolved them.
- [x] No query remains open without an owner and a date.

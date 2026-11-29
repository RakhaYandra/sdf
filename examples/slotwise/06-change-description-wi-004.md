---
id: SDFEX-change
title: Change Description: WI-004
type: example
status: experimental
version: 1.0.0
dpp_inputs: [user-stories]
---

# Change Description: WI-004 Booking creation with uniqueness guard

> *Example of a change description as it would appear in a pull request.*

```
Work item: WI-004
Implements: FR-001, US-001, AC-001.2, AC-001.3, API-002, BR-002, NFR-003, ADR-0001, ADR-0003

What changed
- POST of a booking now reserves the slot inside one transaction that relies on a
  uniqueness rule for staff member and start time (ADR-0001, BR-002).
- If the slot is taken, the response is a conflict (409) with up to three nearest open
  slots for the same service on the same day (AC-001.2, as clarified in EQ-004).
- A booking needs only a name and phone or email; no account is created (AC-001.3, ADR-0003).
- A signed manage link is generated for the booking (used by WI-006).

How it was verified
- Unit tests for the conflict response and alternative-slot selection: pass.
- Integration test with 1,000 concurrent attempts on one slot: exactly one booking, no
  duplicates (supports NFR-003; QE will run TS-002 independently). Output linked in the review.
- Static analysis and dependency scan: clean.

Deviations and queries
- None. EQ-004 (alternatives) answered 2026-12-09.

Reviewer notes
- Migration adds the uniqueness constraint; the migration is reversible.
- No configuration change. Event EVT-002 is emitted by WI-009, not here.
```

## What this shows

- The first two lines make the change traceable from requirement to code and back.
- Verification cites evidence, not assertions.
- The reviewer can check the change against exactly the cited DPP items.

## Completion Criteria

- [x] Work item and DPP IDs are stated.
- [x] Verification evidence is stated.
- [x] Deviations, migrations, configuration and instrumentation changes are stated or marked none.

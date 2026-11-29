# Worked Example: SlotWise from DPP through SDF to QE

SlotWise is the **fictional** appointment-booking SaaS planned in the [DPP worked example](https://github.com/RakhaYandra/dpp/tree/main/examples/slotwise). This folder shows how engineering would consume that planning, build release R1, and hand over to quality engineering. All dates, revisions, names and results are invented for illustration. All DPP identifiers (`FR-`, `US-`, `AC-`, `NFR-`, `API-`, `ADR-`, `BR-`, `SR-`, `EVT-`, `MON-`, `UF-`, `S-`, `DEC-`, `Q-`) are real identifiers from that DPP example.

```mermaid
flowchart LR
  A["DPP planning<br/>approved with conditions<br/>2026-11-27"] --> B["01 Intake Manifest<br/>pins DPP"]
  B --> C["02 Readiness Review<br/>go with conditions"]
  C --> D["03 Implementation Plan<br/>WI-001 … WI-013"]
  C --> E["05 Baseline Setup"]
  D --> F["06 Change Description<br/>one change, WI-004"]
  D -.-> G["04 Engineering Query Log<br/>EQ-001 … EQ-005"]
  F --> H["07 Build Record<br/>BLD-001"]
  H --> I["08 QE Handoff Package"]
  I --> QE([Quality Engineering])
```

| Step | Document | What to notice |
|---|---|---|
| 1 | [Intake Manifest](01-engineering-intake-manifest.md) | The DPP version is pinned; deferred scope is named |
| 2 | [Readiness Review](02-engineering-readiness-review.md) | Real DPP gaps (ADR-0005 proposed, open stack items) become conditions, not silent assumptions |
| 3 | [Implementation Plan](03-implementation-plan.md) | Every work item cites DPP IDs; the coverage table proves every Must criterion is planned |
| 4 | [Engineering Query Log](04-engineering-query-log.md) | Five queries of different classes and how each was resolved |
| 5 | [Baseline Setup Record](05-baseline-setup-record.md) | The only place technology is named in SDF |
| 6 | [Change Description](06-change-description-wi-004.md) | What a traceable change looks like |
| 7 | [Build Record](07-build-record.md) | Reproducibility facts for BLD-001 |
| 8 | [QE Handoff Package](08-qe-handoff-package.md) | Scope, evidence, known issues, accepted by QE |

Follow one thread: **FR-001 → US-001 → AC-001.2 → NFR-003 → ADR-0001 → WI-004 → change description → BLD-001 → handoff → TS-002** (the DPP test scenario QE will run).

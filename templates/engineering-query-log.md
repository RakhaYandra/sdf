---
id: SDF-TPL-engineering-query-log
title: Engineering Query Log
type: template
status: experimental
version: 0.1.0
owner: engineering-lead
profiles: [solo, team]
dpp_inputs: [prd]
feeds: [implementation-plan, engineering-intake-manifest]
---

# Engineering Query Log: [Project Name]

<details>
<summary><strong>About this template</strong> (delete this block in your copy)</summary>

| | |
|---|---|
| **Purpose** | The register of questions, conflicts and change proposals sent to DPP owners (`EQ-`). The home of the `EQ-` identifier. |
| **When to use** | Whenever a DPP item is unclear, missing, contradictory or worth changing. Keep one log per project. |
| **Owner** | Engineering Lead |
| **Required inputs** | The DPP item involved |
| **Expected outputs** | Answers recorded; DPP updated through its own process |
| **Related documents** | Implementation Plan · Intake Manifest · [Workflow](../docs/02-workflow.md) |

</details>

## Log

| ID | Date | Class | Raised by | DPP items | Question and impact | Working assumption (owner, date) | Status | Resolution (DEC-, document change) |
|---|---|---|---|---|---|---|---|---|
| EQ-001 | 2026-12-01 | Clarification | Developer | AC-003.2 | Does the cutoff use the salon's time zone or the customer's? Blocks WI-004. | Salon time zone (Product, by 12-03) | open | |

> **Guidance:** *Class* is Clarification, Conflict, Gap or Change proposal ([definitions](../docs/04-dpp-integration.md#6-ambiguous-or-conflicting-requirements-and-change)). Cite the exact DPP IDs. State what is blocked. A working assumption lets unaffected work continue; it needs an owner and a date and is replaced by the resolution. *Status:* open, answered, closed, withdrawn. Never delete rows.

## Completion Criteria

- [ ] Every query cites DPP IDs and states its impact.
- [ ] Answered queries link to the DPP change or decision that resolved them.
- [ ] No query remains open without an owner and a date.

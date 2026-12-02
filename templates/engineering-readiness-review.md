---
id: SDF-TPL-engineering-readiness-review
title: Engineering Readiness Review
type: template
status: experimental
version: 0.1.0
owner: engineering-lead
profiles: [solo, team]
dpp_inputs: [planning-readiness-review]
feeds: [implementation-plan]
---

# Engineering Readiness Review: [Project Name]

<details>
<summary><strong>About this template</strong> (delete this block in your copy)</summary>

| | |
|---|---|
| **Purpose** | Records whether engineering can start for a release scope, which gaps and risks are carried, and who decided. |
| **When to use** | After the Intake Manifest is complete and before the first work item starts; repeat in light form for each new release scope. |
| **Owner** | Engineering Lead |
| **Required inputs** | Engineering Intake Manifest; DPP Planning Readiness Review |
| **Expected outputs** | Decision: go, go with conditions, or no-go |
| **Related documents** | Implementation Plan · Baseline Setup Record · [Workflow](../docs/02-workflow.md) |

</details>

## 1. Entry Criteria

Assess each of the [DPP entry criteria](../docs/04-dpp-integration.md#4-entry-criteria-dpp--sdf).

| # | Criterion | Result (Met / Partial / Not met / N/A) | Evidence (DPP ID or document) |
|---|---|---|---|
| 1 | DPP Planning Readiness Review concluded for the scope | | |
| 2 | Every Must FR has stories; every story has AC | | |
| 3 | In-scope NFRs have measurable targets | | |
| 4 | Architecture decisions recorded; stack covers first work items | | |
| 5 | Contracts exist for in-scope behaviour that uses them | | |
| 6 | Design exists for in-scope UI work | | |
| 7 | Security and privacy requirements exist where needed | | |
| 8 | Working Agreements define Ready and Done | | |
| 9 | DPP version pinned in the Intake Manifest | | |

## 2. Engineering Risks

| Risk | Related DPP risk (RISK-) | Likelihood / Impact | Response | Owner |
|---|---|---|---|---|

> **Guidance:** Link to existing `RISK-` items rather than restating them. Add only risks engineering sees that the DPP register does not, and send them to DPP owners so the register stays the one home for risks.

## 3. Unresolved Decisions

| Decision needed | EQ | Blocks which work | Owner | Due |
|---|---|---|---|---|

## 4. Decision

| | |
|---|---|
| **Outcome** | Go / Go with conditions / No-go |
| **Work that may start** (work items, or "all") | |
| **Work that waits, and for what** (DPP review, `EQ-` answer) | |
| **Conditions** (each needs an owner and date; only for gaps that are not on the critical path of the first work items) | |
| **Decided by / date** | |

> **Guidance:** *Partial* means a gap exists, has an `EQ-`, and does not block the work named under "Work that may start". The decision may never be wider than the DPP Planning Readiness Review: if DPP decided "conditional go" for part of the scope, or lists blocking items, engineering starts only that part. An engineering assessment that an item "does not really block" is an `EQ-` to the DPP owners, not a local decision.

## Completion Criteria

- [ ] Every criterion has a result and evidence.
- [ ] Each "Partial" or "Not met" has an `EQ-` or is a recorded condition.
- [ ] The decision is not wider than the DPP Planning Readiness Review decision.
- [ ] The decision and decider are recorded.

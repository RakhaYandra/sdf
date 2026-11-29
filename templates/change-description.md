---
id: SDF-TPL-change-description
title: Change Description
type: template
status: experimental
version: 0.1.0
owner: developer
profiles: [solo, team]
dpp_inputs: [user-stories]
feeds: [build-record]
---

# Change Description: [Project Name]

<details>
<summary><strong>About this template</strong> (delete this block in your copy)</summary>

| | |
|---|---|
| **Purpose** | The text that accompanies every change (pull request or equivalent): what it implements, how it was verified, and what a reviewer should know. |
| **When to use** | With every change submitted for review. Solo projects may use the commit or pull request body in this shape. |
| **Owner** | Developer |
| **Required inputs** | The work item and the DPP items it cites |
| **Expected outputs** | A reviewable, traceable change |
| **Related documents** | Review Standard · Build Record · [Workflow](../docs/02-workflow.md) |

</details>

## Template

```
Work item: WI-002
Implements: FR-001, US-001, AC-001.2, AC-001.3, NFR-003, ADR-0001

What changed
- [Behaviour added or changed, in one to five lines]

How it was verified
- [Developer checks run and results; evidence link]

Deviations and queries
- [None, or EQ-/DEC- references]

Reviewer notes
- [Migrations, configuration, instrumentation, risk, rollback]
```

> **Guidance:** The first two lines are mandatory: they are what makes the change traceable. Describe behaviour, not code. A change that touches nothing in DPP must say it is enabling work and why.

## Completion Criteria

- [ ] Work item and DPP IDs are stated.
- [ ] Verification evidence is stated.
- [ ] Deviations, migrations, configuration and instrumentation changes are stated or marked none.

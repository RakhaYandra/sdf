---
id: SDF-TPL-engineering-intake-manifest
title: Engineering Intake Manifest
type: template
status: experimental
version: 0.1.0
owner: engineering-lead
profiles: [solo, team]
dpp_inputs: [prd, planning-readiness-review]
feeds: [engineering-readiness-review, implementation-plan]
---

# Engineering Intake Manifest: [Project Name]

<details>
<summary><strong>About this template</strong> (delete this block in your copy)</summary>

| | |
|---|---|
| **Purpose** | Pins the DPP version and release scope that engineering builds from, and registers every consumed document. |
| **When to use** | At the start of engineering for each release scope, and whenever a controlled DPP change moves the pin. |
| **Owner** | Engineering Lead |
| **Required inputs** | Approved DPP documents; DPP Planning Readiness Review |
| **Expected outputs** | Completed manifest; list of gaps raised as `EQ-` |
| **Related documents** | Engineering Readiness Review · Implementation Plan · [Workflow](../docs/02-workflow.md) |

</details>

## 1. DPP Source

| Field | Value |
|---|---|
| DPP repository | [URL] |
| Tag or commit pinned | [e.g. tag or full commit hash] |
| Date pinned | YYYY-MM-DD |
| Project manifest used | [path to the DPP project-manifest] |
| Profile (DPP) | [solo / team / enterprise] |

> **Guidance:** Pin an immutable reference (tag or commit), never a branch name. If DPP documents live in your own project repository, pin that revision.

## 2. Release Scope

| Release | In-scope FR | In-scope NFR | Out of scope (deferred) |
|---|---|---|---|
| R1 | FR-001 – FR-005 | NFR-001 – NFR-005 | FR-006 (DEC-003) |

> *Example (SlotWise):* R1 covers FR-001 to FR-005. FR-006 (waiting list) is deferred to R2 by DEC-003.

## 3. Document Register

| DPP document | DPP status | Version | Needed? | Present? | Notes |
|---|---|---|---|---|---|
| PRD | approved | 1.0.0 | Required | Yes | |
| User Stories | approved | 1.0.0 | Required | Yes | |
| API Specification | approved | 1.0.0 | Required (API exists) | Yes | |
| Component Design | not-applicable | | Optional | No | Reason in DPP manifest |

> **Guidance:** List every document in the [required and optional inputs table](../docs/04-dpp-integration.md#3-required-and-optional-inputs) that applies to your scope. "Needed" follows that table; "Present" is a fact. A needed document that is not present becomes a gap. A document that is present but not `approved` also needs an `EQ-` or a recorded condition in *Notes*.

## 4. Gaps

| Gap | Document | Blocking? | EQ | Owner | Due |
|---|---|---|---|---|---|
| | | | | | |

## Completion Criteria

- [ ] The DPP source is pinned to an immutable reference.
- [ ] Scope is listed as DPP IDs, with deferred items named.
- [ ] Every needed document is registered with its status and version.
- [ ] Every consumed document that is not `approved` has an `EQ-` or a recorded condition.
- [ ] Every gap has an `EQ-`, an owner and a due date.

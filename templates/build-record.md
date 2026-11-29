---
id: SDF-TPL-build-record
title: Build Record
type: template
status: experimental
version: 0.1.0
owner: build-owner
profiles: [solo, team]
dpp_inputs: [technology-stack]
feeds: [qe-handoff-package]
---

# Build Record: [Project Name]

<details>
<summary><strong>About this template</strong> (delete this block in your copy)</summary>

| | |
|---|---|
| **Purpose** | Records the facts needed to reproduce one release candidate build. The home of the `BLD-` identifier. |
| **When to use** | For every build handed to quality engineering. |
| **Owner** | Build Owner |
| **Required inputs** | Integrated main line; Implementation Plan; Baseline Setup Record |
| **Expected outputs** | Reproducible build facts |
| **Related documents** | QE Handoff Package · [Workflow](../docs/02-workflow.md) |

</details>

## Build Facts

| Field | Value |
|---|---|
| ID | BLD-001 |
| Date and builder | |
| Source revision | [full revision identifier] |
| Scope | [Work items and DPP release] |
| Build environment | [Operating system, tool versions] |
| Dependency state | [Lock file revision or equivalent] |
| Configuration used | [Reference; no secrets] |
| Artefacts | [Name, version, checksum] |

## How to Reproduce

[Exact steps from a clean state, referencing the Baseline Setup Record.]

## Results

| Check | Result | Evidence |
|---|---|---|
| Clean build | | |
| Developer tests | | |
| Integration checks | | |
| Static analysis | | |

## Deviations from the Baseline

[None, or what differed and why.]

## Completion Criteria

- [ ] The source revision is exact and the main line was green at it.
- [ ] Someone other than the builder reproduced or can reproduce the build from this record.
- [ ] Results of every check are recorded.

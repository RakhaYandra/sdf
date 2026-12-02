---
id: SDF-TPL-baseline-setup-record
title: Baseline Setup Record
type: template
status: experimental
version: 0.1.0
owner: engineering-lead
profiles: [solo, team]
dpp_inputs: [technology-stack, architecture-overview, working-agreements]
feeds: [build-record, change-description]
---

# Baseline Setup Record: [Project Name]

<details>
<summary><strong>About this template</strong> (delete this block in your copy)</summary>

| | |
|---|---|
| **Purpose** | Records the engineering baseline: repository, standards, environment, configuration, dependencies, build and automated checks. |
| **When to use** | Once per project during Baseline Setup; update when the baseline changes. |
| **Owner** | Engineering Lead |
| **Required inputs** | Technology Stack; Architecture Overview; Environment Strategy; Working Agreements |
| **Expected outputs** | Reproducible baseline others can build from |
| **Related documents** | Change Description · Build Record · [Workflow](../docs/02-workflow.md) |

</details>

## 1. Repository and Structure

| Decision | Choice | Reason |
|---|---|---|
| Repository layout (single repo / several) | | |
| Top-level structure | | |
| Branching approach (see [Git workflow](../standards/git-workflow.md)) | | |
| Where DPP documents live and how they are referenced | | |

## 2. Standards Adopted

| SDF source | Value |
|---|---|
| SDF repository | [URL] |
| SDF version or commit adopted | [e.g. 0.3.0 or commit hash] |

> **Guidance:** Standards and checklists are copied into the project. Record the version you copied so changes to the framework can be compared with your adaptations.

| Standard | Adopted as is / adapted | Deviations |
|---|---|---|
| [Coding conventions](../standards/coding-conventions.md) | | |
| [Git workflow](../standards/git-workflow.md) | | |
| [Review standard](../standards/review-standard.md) | | |
| [Configuration management](../standards/configuration-management.md) | | |
| [Engineering security](../standards/engineering-security.md) | | |
| [Engineering documentation](../standards/engineering-documentation.md) | | |

## 3. Development Environment

[How to set up a working environment from scratch: prerequisites, versions, steps. Must match the DPP Environment Strategy for the development environment.]

## 4. Configuration and Secrets

[How configuration is supplied per environment; where secrets live; what is never committed.]

## 5. Dependencies

[How dependencies are declared and pinned; how updates are reviewed.]

## 6. Build Definition

[How to build from a clean state; outputs; versioning scheme.]

## 7. Automated Checks

Map each check to the DPP Definition of Done it supports.

| Check | Runs when | Supports Done item |
|---|---|---|
| Build | Every change | |
| Developer tests (levels set by the DPP Test Strategy) | Every change | |
| Static analysis / style | Every change | |

## 8. Verification

- [ ] A person who did not set up the baseline built it and ran every check using only this record.

> **Guidance:** Technology names appear here and only here (and in the DPP Technology Stack). Keep the record short and exact enough to be followed without asking anyone.

## Completion Criteria

- [ ] Every section is filled or marked not applicable with a reason.
- [ ] The SDF version or commit adopted is recorded.
- [ ] The verification in section 8 was done by someone else.
- [ ] Checks are mapped to the Definition of Done.

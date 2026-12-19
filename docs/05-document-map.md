---
id: SDF-DOC-document-map
type: doc
title: Document Map
status: draft
version: 0.1.0
---

# Document Map

Every document in SDF, with its purpose and status. Items marked *planned* do not exist yet and are not linked.

## AI navigation (`AGENTS.md`)

| File | Purpose |
|---|---|
| [Root AGENTS.md](../AGENTS.md) | Repository purpose, responsibilities, structure, workflow, constraints and context loading |
| [docs/AGENTS.md](AGENTS.md) | Framework documentation rules |
| [standards/AGENTS.md](../standards/AGENTS.md) | Standard authoring rules |
| [templates/AGENTS.md](../templates/AGENTS.md) | Template structure and authoring rules |
| [checklists/AGENTS.md](../checklists/AGENTS.md) | Gate checklist rules |
| [prompts/AGENTS.md](../prompts/AGENTS.md) | Prompt catalog, selection and format |
| [skills/AGENTS.md](../skills/AGENTS.md) | Skill catalog, selection and format |
| [scripts/AGENTS.md](../scripts/AGENTS.md) | Script and validation rules |

## Framework documentation (`docs/`)

| Document | Purpose | Status |
|---|---|---|
| [README](../README.md) | Entry point | draft |
| [Principles](01-principles.md) | Rules that govern the framework | draft |
| [Workflow](02-workflow.md) | Levels, activities, entry and exit, roles | draft |
| [Profiles](06-profiles.md) | Solo and team depth | experimental |
| [Boundaries](03-boundaries.md) | Ownership and overlaps with DPP | draft |
| [DPP Integration](04-dpp-integration.md) | Consuming DPP, traceability, change, QE handoff | draft |
| Document Map (this file) | Catalogue | draft |

## Templates (`templates/`)

| Template | Activity | Purpose |
|---|---|---|
| [Engineering Intake Manifest](../templates/engineering-intake-manifest.md) | Intake | Pins the DPP version, scope and consumed documents |
| [Engineering Readiness Review](../templates/engineering-readiness-review.md) | Intake | Go / no-go decision with gaps and risks |
| [Implementation Plan](../templates/implementation-plan.md) | Intake, Implement | Work items (`WI-`) mapped to DPP IDs |
| [Engineering Query Log](../templates/engineering-query-log.md) | All | `EQ-` questions, conflicts and change proposals |
| [Baseline Setup Record](../templates/baseline-setup-record.md) | Baseline | Repository, environment, configuration, build definition |
| [Change Description](../templates/change-description.md) | Implement, Review | What a change implements and how it was verified |
| [Build Record](../templates/build-record.md) | Build | `BLD-` reproducibility facts |
| [QE Handoff Package](../templates/qe-handoff-package.md) | Handoff | Evidence and scope for quality engineering |

## Standards (`standards/`)

| Standard | Covers |
|---|---|
| [Coding Conventions](../standards/coding-conventions.md) | Style, naming, error handling, contracts |
| [Git Workflow](../standards/git-workflow.md) | Branching, commits, main line health |
| [Review Standard](../standards/review-standard.md) | Review gate and reviewer checks |
| [Configuration Management](../standards/configuration-management.md) | Dependencies, configuration, secrets, reproducibility |
| [Engineering Security](../standards/engineering-security.md) | Secure engineering habits |
| [Engineering Documentation](../standards/engineering-documentation.md) | What engineers document and where |

## Guides (`guides/`)

| Guide | Covers |
|---|---|
| [Using SDF on GitHub](../guides/github.md) | Optional mapping of SDF practices onto GitHub features |

## Checklists (`checklists/`)

[Intake](../checklists/intake.md) · [Merge-ready](../checklists/merge-ready.md) · [Build-ready](../checklists/build-ready.md) · [QE handoff](../checklists/qe-handoff.md)

## Prompts (`prompts/`)

[Prompt catalog](../prompts/AGENTS.md)

| Prompt | Activity | Purpose |
|---|---|---|
| [Requirements Analysis and Intake](../prompts/requirements-analysis.md) | Intake | Check DPP inputs, entry criteria and `EQ-` gaps |
| [Implementation Planning](../prompts/planning.md) | Intake, Plan | Create `WI-` items and acceptance-criteria coverage |
| [Work Item Implementation](../prompts/implementation.md) | Implement | Implement one work item with verification and change description |
| [Change Integration](../prompts/integration.md) | Integrate | Integrate approved changes and verify the combined main line |
| [Code Review](../prompts/code-review.md) | Review | Review a change against DPP items and SDF standards |
| [Refactoring](../prompts/refactoring.md) | Implement | Improve structure without changing behaviour |
| [Defect Debugging](../prompts/debugging.md) | Implement | Reproduce, diagnose and fix a defect |
| [Build and Validation](../prompts/build-validation.md) | Build, Handoff | Produce a reproducible build and QE handoff evidence |

## Skills (`skills/`)

[Skill catalog](../skills/AGENTS.md)

| Skill | Activity | Purpose |
|---|---|---|
| [Intake and Readiness](../skills/intake-and-readiness/SKILL.md) | Intake | Pin DPP inputs, verify entry criteria and record readiness |
| [Implement Work Item](../skills/implement-work-item/SKILL.md) | Implement | Implement, verify and document one work item or defect fix |
| [Review and Integrate](../skills/review-and-integrate/SKILL.md) | Review, Integrate | Review a change and integrate it safely |
| [Build and Handoff](../skills/build-and-handoff/SKILL.md) | Build, Handoff | Build a release candidate and assemble QE handoff evidence |

## Examples, scripts, guides

| Area | Plan |
|---|---|
| [`examples/slotwise/`](../examples/slotwise/README.md) | SlotWise from DPP through SDF to QE handoff: eight documents with real DPP identifiers |
| [`scripts/`](../scripts/README.md) | `sdf-check`, `check-ai-docs`, scaffold and PDF export (documented, standard library only) |
| `guides/` | Technology-specific guidance, added only when a real project needs it |

## Decisions in force

Adopted when the structure was agreed.

1. Three-level workflow instead of six linear phases.
2. Separate repository; DPP version pinned in the Intake Manifest; no submodule.
3. Lightweight, separate validation scripts; no copy of DPP's library.
4. Solo and team users both supported through depth ([profiles](06-profiles.md)), not different workflows.
5. No technology assumed; Git workflow stated as principles; technology guides only on request.
6. CI and scripts only validate this repository and its example.
7. `AGENTS.md` is the primary AI navigation convention; prompts and skills are separate reusable layers loaded through progressive disclosure.

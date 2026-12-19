# AGENTS.md — Software Development Framework (SDF)

## Repository purpose

SDF is the engineering execution framework that turns approved DPP outputs into implemented, reviewed, integrated and buildable software, then hands it to quality engineering with evidence.

DPP defines **what to build and why**, including product decisions, architecture, design and quality plans. SDF defines **how software is designed, implemented, integrated, reviewed, built and handed off** within those approved decisions. SDF does not redefine DPP content.

## Architectural responsibilities

| SDF owns | SDF does not own |
|---|---|
| Software implementation workflows | Discovery, strategy and product requirements |
| Technical development standards | Architecture and technology selection decisions |
| Architecture application and coding conventions | UX/UI and product design decisions |
| Integration practices | Quality engineering execution, system testing and UAT |
| Code review processes | Release scheduling, deployment and production operations |
| Build definition and reproducibility | Business case, pricing or vendor decisions |
| AI-assisted development prompts and skill references | Final approval of DPP changes |

When a gap or conflict appears in DPP, raise an `EQ-` instead of deciding locally. Keep one fact in one home: DPP owns planning decisions; SDF owns engineering execution.

## Directory structure

```
.
├── AGENTS.md                 AI entry point and navigation guide (this file)
├── README.md                 framework overview and usage
├── docs/                     principles, workflow, boundaries, DPP integration, document map, profiles
├── standards/                coding, Git, review, configuration, engineering security, documentation
├── templates/                eight project templates, one per workflow output
├── checklists/               intake, merge-ready, build-ready and QE handoff gates
├── guides/                   optional technology-specific guidance
├── prompts/                  reusable structured prompts for engineering activities
├── skills/                   reusable SKILL.md capabilities for engineering activities
├── examples/slotwise/        worked example from DPP intake through QE handoff
├── scripts/                  scaffold, PDF export, sdf-check and AI documentation validation
├── exports/                  generated PDFs (do not edit by hand)
└── .github/                  validation workflow
```

Directory-level instructions:

- [`docs/AGENTS.md`](docs/AGENTS.md) — framework documentation rules.
- [`standards/AGENTS.md`](standards/AGENTS.md) — engineering standard authoring rules.
- [`templates/AGENTS.md`](templates/AGENTS.md) — template structure and authoring rules.
- [`checklists/AGENTS.md`](checklists/AGENTS.md) — gate checklist rules.
- [`prompts/AGENTS.md`](prompts/AGENTS.md) — structured prompt catalog and selection criteria.
- [`skills/AGENTS.md`](skills/AGENTS.md) — skill catalog, format and discoverability.
- [`scripts/AGENTS.md`](scripts/AGENTS.md) — validation and tooling rules.

## Important documentation references

| Need | Read |
|---|---|
| Framework overview | [README.md](README.md) |
| Rules every SDF document follows | [docs/01-principles.md](docs/01-principles.md) |
| Levels, activities, inputs, outputs and roles | [docs/02-workflow.md](docs/02-workflow.md) |
| Ownership and DPP boundaries | [docs/03-boundaries.md](docs/03-boundaries.md) |
| DPP consumption, traceability, `EQ-` and QE handoff | [docs/04-dpp-integration.md](docs/04-dpp-integration.md) |
| Everything in the framework | [docs/05-document-map.md](docs/05-document-map.md) |
| Solo, team and enterprise depth | [docs/06-profiles.md](docs/06-profiles.md) |
| Review checks | [standards/review-standard.md](standards/review-standard.md) |
| Worked example | [examples/slotwise/README.md](examples/slotwise/README.md) |

## Applicable skills and prompts

Load only the prompt or skill the current activity needs.

| Activity | Structured prompt | Skill |
|---|---|---|
| Intake, readiness and requirements analysis | [prompts/requirements-analysis.md](prompts/requirements-analysis.md), [prompts/planning.md](prompts/planning.md) | [skills/intake-and-readiness/SKILL.md](skills/intake-and-readiness/SKILL.md) |
| Implementation and refactoring | [prompts/implementation.md](prompts/implementation.md), [prompts/refactoring.md](prompts/refactoring.md) | [skills/implement-work-item/SKILL.md](skills/implement-work-item/SKILL.md) |
| Review and integration | [prompts/code-review.md](prompts/code-review.md), [prompts/integration.md](prompts/integration.md) | [skills/review-and-integrate/SKILL.md](skills/review-and-integrate/SKILL.md) |
| Debugging and defects | [prompts/debugging.md](prompts/debugging.md) | [skills/implement-work-item/SKILL.md](skills/implement-work-item/SKILL.md) |
| Build, validation and handoff | [prompts/build-validation.md](prompts/build-validation.md) | [skills/build-and-handoff/SKILL.md](skills/build-and-handoff/SKILL.md) |

Catalog and selection: [prompts/AGENTS.md](prompts/AGENTS.md) and [skills/AGENTS.md](skills/AGENTS.md).

## Workflow navigation

1. Pin DPP inputs and check entry criteria: [docs/04-dpp-integration.md](docs/04-dpp-integration.md), [checklists/intake.md](checklists/intake.md).
2. Record the baseline: [templates/baseline-setup-record.md](templates/baseline-setup-record.md).
3. Plan work items against DPP IDs: [templates/implementation-plan.md](templates/implementation-plan.md).
4. Implement, review and integrate each `WI-`: [standards/coding-conventions.md](standards/coding-conventions.md), [standards/review-standard.md](standards/review-standard.md), [checklists/merge-ready.md](checklists/merge-ready.md).
5. Build and hand off: [templates/build-record.md](templates/build-record.md), [templates/qe-handoff-package.md](templates/qe-handoff-package.md), [checklists/build-ready.md](checklists/build-ready.md), [checklists/qe-handoff.md](checklists/qe-handoff.md).
6. Validate the framework or a project with `scripts/sdf-check` and `scripts/check-ai-docs`.

## Engineering constraints

- Preserve SDF's technology-agnostic core. Technology-specific advice belongs in `guides/` and is optional.
- Reference DPP items by identifier and pinned version; never copy requirement or architecture text into SDF.
- SDF owns only `WI-`, `EQ-` and `BLD-` identifiers.
- Every change cites its work item and DPP IDs; unclear DPP items become `EQ-` records.
- Use Core and Recommended levels for standard rules; avoid making one tool or host mandatory.
- Do not invent capabilities that are not implemented.
- Do not edit generated files in `exports/`; regenerate them with `scripts/export-pdf`.
- Update the document map when adding framework documents.
- Do not create a skill or prompt without a real recurring activity and validation criteria.

## Context loading strategy

Use progressive disclosure:

1. Read this root `AGENTS.md`.
2. Identify the target activity and affected directories.
3. Read only relevant directory-level `AGENTS.md` files.
4. Select one applicable skill and prompt, if needed.
5. Load only the referenced standards, templates and DPP identifiers required for the task.
6. Inspect the relevant project files.
7. Execute, then validate.

Do not load every standard, template, prompt, skill or example at once.

## Agent tool compatibility

`AGENTS.md` is the primary shared instruction convention. Tools that read it natively can start here. Tools that require their own repository entry file should point to this file instead of duplicating instructions. `SKILL.md` files use a portable `name` and `description` frontmatter plus Markdown procedures so they can be loaded by agent tools that support skill directories, or read directly by tools that do not. Keep provider-specific behaviour out of framework rules.

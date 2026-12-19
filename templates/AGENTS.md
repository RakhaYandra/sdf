# AGENTS.md — SDF Templates

## Directory purpose

Templates define the eight documents that carry project-level SDF records and work items.

## Responsibilities

- Provide a consistent fill-in structure for project documents.
- Keep the identifier homes explicit: `WI-`, `EQ-`, `BLD-`.
- Link to applicable SDF standards and workflows.

## Contents

| Template | Activity |
|---|---|
| [`engineering-intake-manifest.md`](engineering-intake-manifest.md) | intake and DPP pinning |
| [`engineering-readiness-review.md`](engineering-readiness-review.md) | go / no-go decision |
| [`implementation-plan.md`](implementation-plan.md) | work items and DPP mapping |
| [`engineering-query-log.md`](engineering-query-log.md) | `EQ-` questions and change proposals |
| [`baseline-setup-record.md`](baseline-setup-record.md) | repository, standards, environment and build baseline |
| [`change-description.md`](change-description.md) | change summary and verification evidence |
| [`build-record.md`](build-record.md) | `BLD-` reproducibility facts |
| [`qe-handoff-package.md`](qe-handoff-package.md) | scope, evidence and support for QE |

## Applicable engineering standards

- [docs/02-workflow.md](../docs/02-workflow.md)
- [docs/04-dpp-integration.md](../docs/04-dpp-integration.md)
- [standards/engineering-documentation.md](../standards/engineering-documentation.md)

## Relevant skills

Use [`../skills/`](../skills/AGENTS.md) for execution and [`../prompts/`](../prompts/AGENTS.md) for task-level instructions. Templates do not duplicate skill procedures.

## Required references

Read the template, its linked SDF docs and the worked example before editing. Check `scripts/scaffold` when changing template structure or filenames.

## Rules and constraints

1. Keep frontmatter, the six-row *About this template* table and `## Completion Criteria`.
2. Preserve identifier formats and table layouts used by `scripts/sdf-check --project`.
3. Examples use the fictional SlotWise product and are not normative.
4. Do not add DPP requirements or redefine architecture decisions in templates.
5. Update `examples/slotwise`, `scripts/scaffold` and `docs/05-document-map.md` when template fields change.
6. Run both framework and example checks after changes.

## Expected outputs

Template changes pass `python3 scripts/sdf-check`, `python3 scripts/sdf-check --project examples/slotwise` and scaffold smoke tests.

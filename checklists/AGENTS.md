# AGENTS.md — SDF Checklists

## Directory purpose

Checklists provide short gate checks for intake, merge readiness, build readiness and QE handoff.

## Responsibilities

- Turn workflow exit criteria into observable checks.
- Link to canonical standards and templates instead of restating them.
- Stay usable in solo, team and enterprise profiles.

## Contents

| Checklist | Gate |
|---|---|
| [`intake.md`](intake.md) | Intake and readiness |
| [`merge-ready.md`](merge-ready.md) | Before merging a change |
| [`build-ready.md`](build-ready.md) | Before producing a release candidate build |
| [`qe-handoff.md`](qe-handoff.md) | Before handing a build to quality engineering |

## Applicable engineering standards

- [docs/02-workflow.md](../docs/02-workflow.md)
- [docs/04-dpp-integration.md](../docs/04-dpp-integration.md)

## Relevant skills

Use the matching skill in [`../skills/`](../skills/AGENTS.md): intake-and-readiness, implement-work-item, review-and-integrate or build-and-handoff.

## Required references

Read the matching gate spec in `docs/02-workflow.md` or `docs/04-dpp-integration.md` and the linked template before editing.

## Rules and constraints

1. Checklist items are verifiable and concise.
2. Do not duplicate the completion criteria of a single template.
3. Link to the canonical detailed rule.
4. "Not applicable" or accepted exceptions must name a reason and owner.
5. Keep checklist IDs and frontmatter fields valid.

## Expected outputs

A changed checklist passes `python3 scripts/sdf-check` and `scripts/check-ai-docs`.

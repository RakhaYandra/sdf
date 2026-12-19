# AGENTS.md — SDF Docs

## Directory purpose

This directory contains SDF's framework documentation: principles, workflow, boundaries, DPP integration and profiles.

## Responsibilities

- Define how SDF works and what it owns.
- Keep DPP integration rules and QE handoff criteria in one place.
- Explain profiles without changing the workflow shape.

## Contents

| File | Purpose |
|---|---|
| [`01-principles.md`](01-principles.md) | rules every SDF document follows |
| [`02-workflow.md`](02-workflow.md) | levels, activities, inputs, outputs, roles and feedback loops |
| [`03-boundaries.md`](03-boundaries.md) | ownership and overlaps with DPP |
| [`04-dpp-integration.md`](04-dpp-integration.md) | DPP intake, traceability, queries, change and QE handoff |
| [`05-document-map.md`](05-document-map.md) | catalog of every framework document |
| [`06-profiles.md`](06-profiles.md) | solo, team and enterprise depth |

## Applicable engineering standards

- [docs/01-principles.md](01-principles.md)
- [standards/engineering-documentation.md](../standards/engineering-documentation.md)

## Relevant skills

Prompts and skills live in [`../prompts/`](../prompts/AGENTS.md) and [`../skills/`](../skills/AGENTS.md). Do not duplicate procedures here.

## Required references

Read `README.md`, `docs/01-principles.md` and `docs/05-document-map.md` before changing framework scope or structure.

## Rules and constraints

1. Every non-README document has frontmatter with `id`, `title`, `type`, `status`, `version`.
2. Keep `docs/05-document-map.md` aligned with files in `docs/`, `standards/`, `templates/`, `checklists/`, `guides/`, `prompts/`, `skills/` and `scripts/`.
3. Do not restate DPP ownership or requirements; link to DPP concepts instead.
4. Do not state technology-specific requirements in core docs.
5. Update affected templates, checklists, examples and changelog in the same change.

## Expected outputs

Documentation changes pass `python3 scripts/sdf-check` and include a changelog entry.

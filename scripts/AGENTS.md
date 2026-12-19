# AGENTS.md — SDF Scripts

## Directory purpose

This directory contains optional Python standard-library tooling for scaffolding, exporting, validating and checking AI documentation.

## Responsibilities

- Validate framework and project documents without adding dependencies.
- Produce clear errors and stable exit codes.
- Keep scripts useful independently of one AI provider.

## Contents

| File | Purpose |
|---|---|
| [`scaffold`](scaffold) | create a project documentation set by profile and guides |
| [`export-pdf`](export-pdf) | combine framework documents into one PDF |
| [`sdf-check`](sdf-check) | validate framework or project documents, links, IDs and handoff scope |
| [`check-ai-docs`](check-ai-docs) | validate AGENTS.md hierarchy, links, prompt templates and SKILL.md structure |
| [`README.md`](README.md) | usage documentation |

## Applicable engineering standards

- [docs/01-principles.md](../docs/01-principles.md)
- [standards/configuration-management.md](../standards/configuration-management.md)

## Relevant skills

No local skills. Follow `AGENTS.md` validation steps.

## Required references

Read the target script and `scripts/README.md` before changing CLI arguments, checks or output.

## Rules and constraints

1. Python standard library only; no runtime dependencies.
2. Keep scripts executable and usage text current.
3. Do not weaken checks to make content pass; fix the content instead.
4. Do not hand-edit generated files.
5. Validate after changes:
   ```
   python3 scripts/sdf-check
   python3 scripts/sdf-check --project examples/slotwise
   python3 scripts/check-ai-docs
   python3 scripts/export-pdf --out /tmp/sdf-test.pdf
   ```
6. Preserve project-mode file-name and table-layout compatibility unless the changelog records a breaking change.

## Expected outputs

Script changes pass `scripts/sdf-check`, `scripts/check-ai-docs`, scaffold smoke tests and the example checks in the validation workflow.

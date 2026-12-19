# AGENTS.md — SDF Standards

## Directory purpose

Standards define the engineering practices a project adopts in its Baseline Setup Record: coding, Git, review, configuration, security and documentation.

## Responsibilities

- State expectations at Core or Recommended level.
- Stay language-, host- and tool-agnostic.
- Link DPP identifiers and templates instead of duplicating planning content.

## Contents

| Standard | Covers |
|---|---|
| [`coding-conventions.md`](coding-conventions.md) | style, naming, errors, contracts, business rules |
| [`git-workflow.md`](git-workflow.md) | branching, commits, main-line health, hotfixes |
| [`review-standard.md`](review-standard.md) | review gate, reviewer checks, who reviews |
| [`configuration-management.md`](configuration-management.md) | dependencies, config, secrets, reproducibility |
| [`engineering-security.md`](engineering-security.md) | secure engineering habits and limits |
| [`engineering-documentation.md`](engineering-documentation.md) | what engineers document and where |

## Applicable engineering standards

These documents are the standards. They follow [docs/01-principles.md](../docs/01-principles.md) and [docs/03-boundaries.md](../docs/03-boundaries.md).

## Relevant skills

Use the relevant skill in [`../skills/`](../skills/AGENTS.md) and prompt in [`../prompts/`](../prompts/AGENTS.md) when applying standards to work items.

## Required references

Read the target standard, any linked template, and `templates/baseline-setup-record.md` before changing how projects adopt standards.

## Rules and constraints

1. Every numbered rule has a `Core` or `Recommended` level in the right-hand column.
2. Keep each standard technology-agnostic; concrete tools are examples or belong in `guides/`.
3. Do not create a second Definition of Done or redefine DPP requirements.
4. Do not assert legal or compliance requirements as facts.
5. Update the document map and changelog when adding or renaming standards.

## Expected outputs

A changed standard passes `python3 scripts/sdf-check` and `scripts/check-ai-docs`.

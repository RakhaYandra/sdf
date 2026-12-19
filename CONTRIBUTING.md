# Contributing

Thank you for helping improve SDF. Improvements usually come from real use: a step that was unclear, a template that was missing something, a place where SDF and [DPP](https://github.com/RakhaYandra/dpp) disagree.

## Ways to contribute

- Report unclear or contradictory guidance (open an issue with the document and section).
- Share project feedback: what you skipped, what slowed you down.
- Improve an example or a checklist.
- Propose a standard, template or technology-specific guide (open an issue first).

## How a change is made

1. **Issue.** State the problem, the evidence from real use and the proposed change.
2. **Impact.** List the documents, templates, checklists and example files affected, and whether existing projects break.
3. **Pull request.** Make all affected edits together, update the [document map](docs/05-document-map.md) and the [changelog](CHANGELOG.md), and run `python3 scripts/sdf-check` and `python3 scripts/check-ai-docs`.
4. **Review.** One maintainer approval. Breaking changes (workflow, identifiers, DPP interface) need a major version and migration notes.

## Rules for content

- Stay technology-agnostic in `docs/`, `standards/`, `templates/` and `checklists/`. Technology-specific material belongs in `guides/` and is labelled.
- Do not copy DPP content. Link to it by identifier.
- Label guidance as *Core* (established practice) or *Recommended* (suggestion), and mark new material `experimental` until it meets the [promotion criteria](docs/01-principles.md#promoting-a-document-to-stable).
- Do not state laws, standards or certifications as requirements.
- Keep it short. Every template and rule must earn its place.
- Keep AI instructions navigational: `AGENTS.md` files point to canonical documents instead of repeating them, and prompts/skills follow the formats validated by `scripts/check-ai-docs`.

## Licence

By contributing you agree that your contribution is licensed under the terms in [LICENSE](LICENSE).

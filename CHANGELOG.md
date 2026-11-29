# Changelog

Versioning: **major** = changes to the workflow, identifier scheme or DPP interface that break existing projects; **minor** = new templates, standards or guides; **patch** = corrections and clarifications.

## [Unreleased]

## [0.3.0] - in development

### Added
- `scripts/scaffold` to create a project documentation set by profile, with optional guides and a clean-start mode.
- `scripts/export-pdf` to combine the framework into one PDF with a cover, table of contents and rendered Mermaid diagrams.
- Generated `exports/sdf.pdf`.
- A rulesets note in the GitHub guide.

## [0.2.0] - in development

### Added
- Optional GitHub guide (`guides/github.md`).
- Experimental enterprise profile and criteria for promoting a document to `stable`.
- Hotfix procedure in the Git workflow standard.
- `sdf-check --project` and a handoff-scope consistency check.
- Project-mode validation step in the GitHub Actions workflow.

## [0.1.0] - in development

### Added
- Eight templates, six standards, four checklists, profiles, CONTRIBUTING and licence files.
- Hotfix procedure in the Git workflow standard.
- Promotion criteria from `experimental` to `stable`.
- Experimental enterprise profile.
- Optional GitHub guide (`guides/github.md`).
- `sdf-check --project` for real projects, and a handoff-scope consistency check.
- `scripts/sdf-check` (standard library only), its documentation and a validation workflow.
- `Quality` work-item type in the Implementation Plan template, for NFR-driven work without a story.
- Interface to Software Delivery & Operations stated in the DPP integration guide.
- Worked example: SlotWise from DPP intake to QE handoff (`examples/slotwise/`).
- README and core documentation: principles, workflow specification, boundaries, DPP integration guide, document map.

# Changelog

Versioning: **major** = changes to the workflow, identifier scheme or DPP interface that break existing projects; **minor** = new templates, standards or guides; **patch** = corrections and clarifications.

## [Unreleased]

### Added
- Root `AGENTS.md` and directory-level `AGENTS.md` files for AI navigation and progressive context loading.
- `prompts/` with an AGENTS.md selector and eight structured prompt templates: requirements analysis, planning, implementation, integration, code review, refactoring, debugging, build and validation.
- `skills/` with an AGENTS.md catalog and four portable `SKILL.md` capabilities: intake and readiness, implement work item, review and integrate, build and handoff.
- `scripts/check-ai-docs` to validate AGENTS.md hierarchy and links, prompt structure and SKILL.md format; wired into the validation workflow.

### Changed
- README and document map now include the AI instruction, prompt and skill layers.

## [0.3.0] - in development

### Changed
- Engineering Readiness Review: result values now include *Partial*; the decision names the work that may start and the work that waits; the decision may not be wider than the DPP Planning Readiness Review.
- Engineering Intake Manifest: a consumed DPP document that is not `approved` needs an `EQ-` or a recorded condition.
- Baseline Setup Record: records the SDF version or commit adopted.
- `scaffold` marks copied documents as `type: project-document`, keeps `framework_id`, `framework_type`, and records `sdf_version`.
- `sdf-check --project` now checks all project links and anchors, reads the Intake Manifest, warns about non-approved consumed documents without an `EQ-`, and warns when the SDF version is not recorded.
- `scaffold` fills the SDF source and version rows in the Baseline Setup Record, and the clean-start set no longer leaves an undefined `EQ-` example.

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

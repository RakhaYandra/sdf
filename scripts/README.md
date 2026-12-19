# Scripts

Three Python standard library scripts plus an AI documentation validator: one creates a project documentation set, one exports a PDF, one validates project and framework documents, and one validates the AGENTS.md, prompt and skill structure. All are optional.

## `check-ai-docs`

| | |
|---|---|
| **Purpose** | Validate the AI navigation layer: AGENTS.md hierarchy and links, prompt template sections and `SKILL.md` structure |
| **Run** | `python3 scripts/check-ai-docs` from the repository root |
| **Checks** | Root AGENTS.md required sections and catalog references; parent AGENTS.md for every directory-level file; relative links in AGENTS.md, prompts and skills; prompt frontmatter and required headings; skill frontmatter, directory-name match and required headings; catalog coverage in `prompts/AGENTS.md` and `skills/AGENTS.md` |
| **Dependencies** | Python 3.8 or later, standard library only |
| **Exit code** | 0 when there are no errors; 1 otherwise |

## `scaffold`

| | |
|---|---|
| **Purpose** | Create a project documentation folder from the SDF templates, checklists and standards |
| **Run** | `scripts/scaffold --profile team --out ../my-project/sdf-docs` |
| **Profiles** | `solo` skips the separate readiness review and QE handoff. `team` and `enterprise` include all eight templates, all checklists and all standards |
| **Guides** | `--guides github` adds the optional GitHub guide |
| **Clean start** | `--strip-guidance --strip-examples` removes About blocks and example rows so `sdf-check --project` reports zero errors on the empty set |
| **Links** | Links to framework documents that are not copied are rewritten to the SDF repository |

## `export-pdf`

| | |
|---|---|
| **Purpose** | Combine the framework documents into one PDF with a cover and table of contents |
| **Run** | `scripts/export-pdf --out exports/sdf.pdf` from the repository root |
| **Dependencies** | Pandoc and headless Chromium. Mermaid is loaded from a CDN at generation time |
| **Output** | A4 PDF, one section per document, internal links and rendered diagrams |

## `sdf-check`

| | |
|---|---|
| **Purpose** | Catch broken references and incomplete documents before they reach a user |
| **Run** | `python3 scripts/sdf-check` from the repository root (or any directory) |
| **With DPP** | `python3 scripts/sdf-check --dpp PATH` where `PATH` is a DPP project documents folder (for example the DPP `examples/slotwise`). Adds checks that every cited DPP identifier exists and every acceptance criterion in the DPP user stories has a work item |
| **Project mode** | `python3 scripts/sdf-check --project PATH [--dpp PATH]` checks a real project's Implementation Plan, Engineering Query Log, Build Record and QE Handoff Package (found by file name under `PATH`), and checks every link and heading anchor in the project's Markdown files. It also warns when a consumed DPP document that is not `approved` has no `EQ-`, and when the SDF version or commit is not recorded in the Baseline Setup Record. With `--dpp`, acceptance criteria not covered by any work item are reported as warnings, because a project may scope a release to part of DPP |
| **Strict mode** | `--strict` treats warnings as errors |
| **Dependencies** | Python 3.8 or later, standard library only |
| **Exit code** | 0 when there are no errors; 1 otherwise |

### What it checks

1. Frontmatter fields (`id`, `title`, `type`, `status`, `version`), valid status, unique ids, type matches folder.
2. Internal links and heading anchors.
3. Templates: the six About-table rows and a `## Completion Criteria` section. Examples: the Completion Criteria section.
4. Standards: every numbered rule has a level (Core or Recommended).
5. The document map lists every document in `docs/`, `standards/`, `templates/` and `checklists/`.
6. Example identifiers: every `WI-`, `EQ-` and `BLD-` referenced is defined; Feature items cite an `FR-` or `US-`; every acceptance criterion in the coverage table has a work item.
7. The QE Handoff Package scope lists every acceptance criterion in the Implementation Plan coverage and only existing work items.
8. With `--dpp`: DPP identifiers cited by the example exist in the DPP folder (decisions `DEC-` are skipped because they may be newer than the pinned DPP version).

### Known limitations

- It checks structure, not meaning: it cannot tell whether a document is well written or technology-agnostic.
- Project mode reads documents by file name and the table layout of the templates; renamed files or restructured tables are not recognised. Use the DPP `check-traceability` script for DPP-internal identifiers.
- Project mode has not yet been run on a real project.
- Anchor checks follow GitHub heading rules; other renderers may differ.
- Table parsing assumes the pipe-table layout used in the templates.

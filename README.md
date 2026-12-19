# SDF: Software Development Framework

**Implement · Integrate · Review · Build.** A practical, technology-agnostic framework that turns approved product planning into implemented, reviewed and buildable software, and hands it to quality engineering with evidence.

> **Status:** version 0.3.0 (in development). Documentation, templates, standards and checklists are available; a worked example, a scaffold script, PDF export and a validation script are included. See the [changelog](CHANGELOG.md).

## Where SDF fits

SDF is the second framework in a four-part delivery ecosystem.

```mermaid
flowchart LR
  DPP["DPP<br/>Digital Product Planning<br/><i>Plan</i>"] --> SDF["SDF<br/>Software Development<br/><i>Implement · Integrate · Review · Build</i>"]
  SDF --> QE["Quality Engineering<br/><i>Verify · Validate · Test</i>"]
  QE --> SDO["Software Delivery & Operations<br/><i>Release · Deploy · Monitor · Maintain</i>"]
  SDF -. questions and change requests .-> DPP
  QE -. defects and findings .-> SDF
```

| Framework | Owns | Repository |
|---|---|---|
| DPP | What to build and why; architecture, design and quality *plans* | [RakhaYandra/dpp](https://github.com/RakhaYandra/dpp) |
| **SDF** | **How it is built, integrated, reviewed and packaged** | this repository |
| Quality Engineering | Verification, validation, system testing, UAT | separate |
| Software Delivery & Operations | Release, deployment, monitoring, maintenance | separate |

## Why SDF exists

Planning documents are worthless if engineering cannot tell which requirement a change implements, when work may start, or when it may be handed on. SDF supplies the missing middle: a defined entry from DPP, a repeatable engineering loop, and a defined exit to quality engineering, all connected by the same identifiers DPP already uses.

## Who should use it

- **Solo developers** who want a light, checkable discipline.
- **Small and mid-size teams** who need shared engineering conventions.
- **Engineering leads** who need traceability from requirement to build.
- **Larger organisations** that need auditable handoffs between teams.

SDF scales by *adopting less*, not by changing shape (see [principles](docs/01-principles.md)).

## How it works in one minute

1. **Intake & Readiness.** Confirm the approved DPP outputs are sufficient and pin their version.
2. **Baseline Setup.** Establish repository, environment, conventions and build once.
3. **The change loop.** For each work item (`WI-`): implement, review, integrate. Every item names the DPP IDs it implements.
4. **Build & Handoff.** Produce a reproducible build and a handoff package for quality engineering.

Details: [workflow specification](docs/02-workflow.md).

## Documentation

| Read | To learn |
|---|---|
| [Principles](docs/01-principles.md) | The rules every SDF document follows |
| [Workflow](docs/02-workflow.md) | Levels, activities, inputs, outputs, entry and exit criteria, roles |
| [Boundaries](docs/03-boundaries.md) | What SDF owns and what it must never redefine |
| [DPP integration](docs/04-dpp-integration.md) | How SDF consumes DPP, traceability, change and feedback, handoff to QE |
| [Document map](docs/05-document-map.md) | Everything in the framework, with its status |
| [Profiles](docs/06-profiles.md) | Solo, team and (experimental) enterprise depth |
| [Worked example](examples/slotwise/README.md) | One project from DPP through SDF to QE handoff |

## Using AI coding agents

[`AGENTS.md`](AGENTS.md) is the repository entry point for AI agents: architecture boundaries, directory navigation, constraints and progressive context loading. Directory-level `AGENTS.md` files add instructions only for directories with distinct rules.

For structured execution, [`prompts/AGENTS.md`](prompts/AGENTS.md) selects a prompt template for the current activity, and [`skills/AGENTS.md`](skills/AGENTS.md) selects a reusable `SKILL.md` capability. Load the root instructions, then only the relevant directory instructions, prompt, skill and references. `AGENTS.md` is the shared convention across tools; skill files use portable frontmatter and can be loaded by tools that support skill directories or read directly by tools that do not.

## What is in the repository

```
AGENTS.md     AI navigation entry point
docs/         framework documentation
standards/    coding, Git, review, configuration, engineering security, documentation
templates/    eight templates, one per workflow output
checklists/   intake, merge-ready, build-ready, QE handoff
guides/       technology-specific guides (optional)
prompts/      structured prompt templates for engineering activities
skills/       reusable SKILL.md capabilities
examples/     SlotWise from DPP through SDF to QE handoff
scripts/      scaffold, PDF export, sdf-check and check-ai-docs, standard library only
```

Generate a project set with `scripts/scaffold --profile team --out ../my-project/sdf-docs`. Add `--guides github` for the optional GitHub guide, or `--strip-guidance --strip-examples` for an empty starting set. Run `scripts/export-pdf` for one combined PDF; a generated [SDF PDF](exports/sdf.pdf) is included in this repository.

## Principles in brief

Technology-agnostic core · traceability by identifier · reproducibility · engineering quality · separation of concerns · risk-based adaptation · minimal duplication. Full text: [principles](docs/01-principles.md).

## Contributing and licence

See [CONTRIBUTING.md](CONTRIBUTING.md). Content is licensed under CC BY 4.0 and scripts under MIT; see [LICENSE](LICENSE) and [LICENSE-CONTENT.txt](LICENSE-CONTENT.txt).

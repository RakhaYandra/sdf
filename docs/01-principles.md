---
id: SDF-DOC-principles
type: doc
title: Framework Principles
status: draft
version: 0.1.0
---

# Framework Principles

These principles decide every design choice in SDF. When two documents disagree, the principle wins; when a principle is wrong, change it through the [improvement process](#changing-the-framework).

## 1. Technology-agnostic core

The framework, workflow and standards never assume a language, framework, Git host, CI platform or editor. Technology-specific material lives only in `guides/`, is labelled with the technology it covers, and is written only when a real project needs it. Optional tooling is never made mandatory without a recorded reason.

## 2. Traceability by identifier

Every unit of engineering work states which DPP item it implements, using DPP identifiers (`FR-`, `US-`, `AC-`, `NFR-`, `API-`, `ADR-`, `UF-`, `S-`, `EVT-`, `MON-`, `SR-`). SDF adds only three identifiers of its own:

| Prefix | Item | Defined in |
|---|---|---|
| `WI-` | Work item: a unit of implementation | Implementation Plan |
| `EQ-` | Engineering query: question, conflict or change request sent to DPP | Engineering Query log |
| `BLD-` | Build record for one release candidate | Build Record |

Identifiers are never reused or renumbered, matching DPP.

## 3. Reproducibility

A build can be recreated from the repository, recorded configuration and pinned dependency versions. Anything a build needs that is not in the repository is a defect in the baseline.

## 4. Engineering quality

Quality is built in at the change level: review before merge, developer verification with evidence, and agreed standards. SDF defines *engineering* verification (does the code do what the change says). Whether the *product* meets its requirements is verified by quality engineering against the DPP test strategy.

## 5. Separation of concerns

SDF owns engineering execution only. Product decisions, architecture decisions, technology selection, design decisions, quality strategy, release and operations belong elsewhere ([boundaries](03-boundaries.md)). SDF may say *how to consume* them, never *what they are*.

## 6. Risk-based adaptation

Rigour follows risk and team size. A solo developer on a low-risk product uses the same workflow with fewer artefacts and lighter checks; an organisation with audit needs uses all of them. The workflow never changes shape, only depth. Skipped items are recorded as *not applicable* with a reason.

## 7. Minimal duplication

One fact has one home. SDF documents reference DPP by identifier and version and do not copy requirement, design or architecture text. If SDF needs a fact that DPP lacks, it raises an `EQ-` rather than inventing it locally.

## 8. Evidence over assertion

Review outcomes, verification results and build facts are recorded where someone else can inspect them. "Done" means the Definition of Done in the project's DPP working agreements is met, with evidence.

## 9. Lightweight by default

Every template and script must earn its place. No process step exists "for completeness".

## Stable and experimental guidance

Each SDF document carries a `status`:

| Status | Meaning |
|---|---|
| `experimental` | Proposed practice; not yet proven in real use. May change in any release. |
| `draft` | Being written. |
| `stable` | Used in at least one real project and reviewed; changes follow the improvement process. |
| `deprecated` | Kept for history; replacement named. |

### Promoting a document to `stable`

A document moves from `experimental` or `draft` to `stable` when all are true:

1. It has been used on at least one real project, start to finish for its activity.
2. The project's retrospective recorded what worked and what did not, and resulting changes were made.
3. Its example (if any) matches the current text, and `scripts/sdf-check` passes.
4. A maintainer other than the author has reviewed it.

The promotion is recorded in the changelog. Breaking changes to a `stable` document follow the improvement process and a major version.

## Changing the framework

1. Open an issue stating the problem, evidence from real use and the proposed change.
2. State the impact: which documents, templates and examples change; whether existing projects break.
3. Make all affected updates in one pull request, with a changelog entry.
4. Breaking changes increment the major version and include migration notes.

Governance stays this small until contributors make it insufficient.

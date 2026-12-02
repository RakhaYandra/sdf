---
id: SDF-DOC-dpp-integration
type: doc
title: DPP Integration Guide
status: draft
version: 0.1.0
---

# DPP Integration Guide

How SDF consumes the [Digital Product Planning](https://github.com/RakhaYandra/dpp) framework, and how it hands off to Quality Engineering. Where DPP convention exists (identifiers, frontmatter, status values, document names), SDF follows it.

## 1. Integration model

- **Reference, do not copy.** SDF documents cite DPP items by identifier and DPP version. They never restate requirement, design or architecture text.
- **Pin the version.** The [Engineering Intake Manifest](#2-the-engineering-intake-manifest) records the DPP release tag or commit used. Engineering builds from that pinned version until a controlled change moves it.
- **One interface.** All DPP-to-SDF traffic goes through the Intake Manifest (inbound) and `EQ-` queries (feedback). All SDF-to-QE traffic goes through the Handoff Package.

```mermaid
flowchart LR
  subgraph DPP
    D1[Approved documents]
    D2[Decision Log DEC-]
  end
  subgraph SDF
    M[Intake Manifest<br/>pins DPP version]
    W[Work items WI-]
    Q[Queries EQ-]
    B[Build Record BLD-]
    H[QE Handoff Package]
  end
  D1 --> M --> W --> B --> H --> QE([QE])
  W -.-> Q -.-> D2
  D2 -. outcome .-> M
```

## 2. The Engineering Intake Manifest

One short document per release scope. It records:

| Field | Content |
|---|---|
| DPP source | Repository, tag or commit |
| Release scope | Release (`R1`…) and the in-scope `FR-` and `NFR-` IDs |
| Document register | Each consumed DPP document, its status and version at intake |
| Not applicable | DPP documents the profile skipped, with the reason copied by reference |
| Gaps | Missing or weak inputs, each with an `EQ-` |

Template: [Engineering Intake Manifest](../templates/engineering-intake-manifest.md).

## 3. Required and Optional Inputs

"Required" means SDF cannot responsibly start the related work without it. Requirement depends on the product, so the rule is: *if the work item touches it, the input must exist.*

| DPP document | ID prefixes consumed | Needed for | Level |
|---|---|---|---|
| PRD | `FR-`, `CON-`, `DEP-`, `Q-` | Scope of every work item | Required |
| User Stories | `US-`, `AC-` | Behaviour to implement and verify | Required for Must items |
| Non-Functional Requirements | `NFR-` | Performance, availability, privacy targets | Required |
| Architecture Overview and ADRs | `ADR-` | Structure and constraints | Required |
| Technology Stack | none | Languages, platforms, dependencies | Required for what is needed now |
| Working Agreements | none | Definition of Ready and Done | Required |
| Test Strategy | none | Engineering-owned test levels and bar | Required |
| Planning Readiness Review | none | Entry decision | Required |
| Business Rules | `BR-` | Domain logic | Required if the product has rules |
| Data Model | none | Schema and migrations | Required if data is stored |
| API Specification | `API-` | Contracts to implement and consume | Required if an API exists |
| UI Design, Prototype, Design System, Accessibility | `UF-`, `S-` | Interface implementation | Required for UI work |
| Security Requirements, Access Control Matrix, Authentication & Authorization | `SR-`, `EX-` | Protective behaviour | Required where applicable |
| Privacy Requirements, Data Classification | `PD-` | Data handling | Required where personal data exists |
| Integration Specification | `INT-` | External systems | Required if integrations exist |
| Event Tracking Plan, Observability Strategy | `EVT-`, `MON-` | Instrumentation to implement | Required if specified |
| Environment Strategy, Infrastructure | none | Development environment parity | Recommended |
| Component Design | none | Internals of complex components | Optional |
| Requirements Traceability Matrix | all | Cross-check of coverage | Recommended; required in enterprise profile |
| Risk Register | `RISK-` | Engineering risks | Recommended |
| Release Plan | `R1`… | Scope by release | Recommended |
| Package documents (SaaS, mobile, API platform, enterprise, developer tools) | varies | Product-type constraints | As applicable |

## 4. Entry Criteria (DPP → SDF)

Engineering may begin on a release scope when all are true. The result is recorded in the Engineering Readiness Review.

1. DPP Planning Readiness Review is concluded for the scope, with any carried gaps listed.
2. Every in-scope *Must* `FR-` has at least one `US-`, and every `US-` has `AC-` criteria.
3. In-scope `NFR-` items have measurable targets.
4. Architecture decisions for the in-scope drivers are recorded as `ADR-`; the technology stack covers what the first work items need.
5. Contracts (API, data, integration) exist for in-scope behaviour that uses them.
6. Design exists for in-scope UI work.
7. Security and privacy requirements exist for in-scope behaviour that needs them.
8. Working Agreements define a Definition of Ready and Done.
9. The DPP version is pinned in the Intake Manifest.

The decision may never be wider than the DPP Planning Readiness Review: where DPP decided a conditional go for part of the scope, or lists blocking items, engineering starts only that part until DPP records a new decision. Each consumed DPP document that is not `approved` needs an `EQ-` or a recorded condition.

Outcomes: **go**; **go with conditions** (named gaps, owners, dates; the work allowed to start is named, and the rest waits); **no-go**. Missing items are raised as `EQ-`.

## 5. Traceability Rules

1. Every work item lists the DPP IDs it implements (at minimum one `FR-` or `US-`, and the `AC-`, `NFR-`, `API-`, `ADR-`, `UF-`, `S-`, `EVT-` or `MON-` IDs relevant to it).
2. Every change (pull request, merge request or equivalent) names its `WI-`.
3. Every in-scope *Must* `AC-` is implemented by at least one `WI-`; the Handoff Package shows the mapping.
4. A work item that implements nothing in DPP is either enabling work (baseline, tooling, refactoring), labelled as such, or a sign of scope creep to be questioned.
5. Identifiers are defined once: `WI-` in the Implementation Plan, `EQ-` in the query log, `BLD-` in the Build Record. DPP identifiers are never redefined in SDF.
6. The mapping is kept in the Implementation Plan. SDF does not maintain a second requirements traceability matrix; it complements the DPP RTM.

## 6. Ambiguous or Conflicting Requirements, and Change

### Classifying an engineering query (`EQ-`)

| Class | Example | Who resolves | Recorded in |
|---|---|---|---|
| Clarification | AC wording admits two readings | DPP document owner | DPP document updated, or the `EQ-` answer references the intended reading |
| Conflict | Two DPP items disagree (e.g. an AC and a business rule) | DPP document owners | DPP Decision Log (`DEC-`), affected documents versioned |
| Gap | A needed contract or decision does not exist | DPP document owner | DPP document updated |
| Change proposal | Engineering recommends a different approach | DPP owner (and Architect for `ADR-`) | New or superseding `ADR-`, `DEC-` |

### Rules

- Engineering never resolves a conflict silently. Until answered, work proceeds only on unaffected parts, or on a recorded **working assumption** with an owner and a date.
- Approved DPP documents change by DPP's own process (new version, `DEC-`). SDF then updates the Intake Manifest to the new pin and adjusts work items.
- Engineering-internal decisions (naming, internal structure, tooling inside the approved stack) are SDF decisions, recorded in the Baseline Setup Record or the change description, and are not DPP changes. If an internal decision affects an `ADR-` or an `NFR-`, it is a DPP change.

## 7. Feedback to Product Planning

| Signal | Action |
|---|---|
| Recurrent queries on one document | Raise improvement request on that DPP document or template |
| Estimates or risks learned during implementation | Update `RISK-` entries through DPP's owners |
| Requirements proving infeasible or costly | `EQ-` change proposal with evidence |
| Missing DPP guidance | Issue against DPP, not a local workaround |

## 8. SDF-to-QE Handoff Criteria

QE accepts a build when the Handoff Package shows:

1. **Identity.** A Build Record (`BLD-`) with the source revision, build date and how to reproduce the build.
2. **Scope.** The release scope as DPP IDs, and for each in-scope `AC-` the `WI-` that implements it and its status (integrated / not done / deferred with reason).
3. **Verification evidence.** Results of the developer-level checks required by the DPP Test Strategy, and the integration results for the main line.
4. **Known issues.** Open defects, deviations from DPP items (each with an `EQ-` or `DEC-`), and unfinished or deferred items.
5. **Test support.** Configuration, test data needs, environment notes and anything QE must know to run the build.
6. **Instrumentation.** The `EVT-` and `MON-` items implemented, so QE can verify them.
7. **Open queries.** All open `EQ-` and their impact.
8. **Baseline integrity.** The main line was green at the build revision.

If any criterion is not met, the package lists the exception, who accepted it, and the risk.

Defects and findings from QE return as work items citing the finding and the DPP IDs affected.

## 9. Interface to Software Delivery & Operations

SDF does not hand over directly to Software Delivery & Operations. A build reaches SD&O after quality engineering has verified it. The information SD&O will need from SDF is already captured: the [Build Record](../templates/build-record.md) (how the build was made and its artefacts), the instrumentation list (`EVT-`, `MON-`) in the Handoff Package, and the configuration notes in the Baseline Setup Record. The exact interface will be defined together with that framework; until then, SDF adds nothing beyond these records.

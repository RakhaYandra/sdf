---
id: SDF-DOC-workflow
type: doc
title: Workflow Specification
status: draft
version: 0.1.0
---

# Workflow Specification

## 1. Shape of the workflow

SDF has three levels. A single linear sequence of phases would misdescribe how engineering works, because review and integration happen on every change, not once.

```mermaid
flowchart TD
  subgraph P["Project level (once, revisited per release)"]
    A["1. Intake & Readiness"] --> B["2. Baseline Setup"]
  end
  subgraph L["Change level (repeated for every work item)"]
    C["3. Implement"] --> D["4. Review"] --> E["5. Integrate"]
    E -->|next work item| C
  end
  subgraph R["Release-candidate level"]
    F["6. Build & Handoff"]
  end
  B --> C
  E -->|scope complete| F
  F --> QE([Quality Engineering])
  C -.->|EQ- query| DPP([DPP])
  A -.->|EQ- query| DPP
  QE -.->|findings| C
```

| Level | Activities | Frequency |
|---|---|---|
| Project | Intake & Readiness, Baseline Setup | Once per project; Intake repeated for each release scope |
| Change | Implement → Review → Integrate | Every work item |
| Release candidate | Build & Handoff | Every candidate handed to QE |

Why this shape:

- **Review precedes merge.** Code review gates a change; it is not a phase after integration. Integration is the verification that merged work still works together.
- **Setup is a baseline**, not a recurring phase. Later changes to it are ordinary work items.
- **Numbering (1–6) is for reference.** It does not imply that phases 3–5 happen once.

## 2. Activities

### 2.1 Intake & Readiness

| | |
|---|---|
| **Purpose** | Decide whether engineering can start for a given release scope, and pin exactly which DPP version it will build from. |
| **Inputs** | Approved DPP documents ([required inputs](04-dpp-integration.md#3-required-and-optional-inputs)); DPP Planning Readiness Review result |
| **Activities** | Verify entry criteria; list gaps; record scope as DPP IDs; identify engineering risks and unresolved decisions; raise `EQ-` for gaps |
| **Outputs** | Engineering Intake Manifest; Engineering Readiness Review (go / go with conditions / no-go); initial Implementation Plan |
| **Entry** | DPP Planning Readiness Review concluded for the release scope |
| **Exit** | Readiness decision recorded; every blocking gap has an owner and a due date |

### 2.2 Baseline Setup

| | |
|---|---|
| **Purpose** | Create the engineering baseline once so every later change starts from the same ground. |
| **Inputs** | Technology Stack, Architecture Overview, Environment Strategy, Working Agreements (all DPP) |
| **Activities** | Create repository and structure; adopt standards; set up local environment; define configuration and secrets handling; define build and dependency pinning; define the automated checks the Definition of Done requires |
| **Outputs** | Baseline Setup Record; a repository from which a new contributor can build and run the checks |
| **Exit** | A person who did not set it up can build and run the checks using only the repository and the record |

### 2.3 Implement

| | |
|---|---|
| **Purpose** | Turn one work item into working, self-verified code, data changes and configuration. |
| **Inputs** | The work item (`WI-`) and the DPP items it cites: story and acceptance criteria, business rules, API and data contracts, UI design, security and non-functional requirements |
| **Activities** | Implement; write or update developer tests required by the DPP Test Strategy; update engineering documentation affected; record deviations; raise `EQ-` if a cited item is unclear or contradictory |
| **Outputs** | A change ready for review, with the work item ID and the DPP IDs in its description |
| **Exit** | Developer checks pass; change description states what was implemented and how it was verified |

### 2.4 Review

| | |
|---|---|
| **Purpose** | Have someone other than the author confirm the change is correct, readable, secure and consistent with approved design. |
| **Inputs** | The change; the work item; cited DPP items; review standard |
| **Activities** | Review against the standard; check the change implements the cited items and nothing contradicts an ADR; check security and data handling; static analysis where applicable |
| **Outputs** | Review outcome (approved / changes requested) recorded with the change |
| **Exit** | Required approvals obtained; blocking comments resolved. Solo projects: a structured self-review against the checklist, with a time gap, replaces the second reviewer, and the project records this choice |

### 2.5 Integrate

| | |
|---|---|
| **Purpose** | Bring approved changes together and prove the combined result still works. |
| **Inputs** | Approved changes; integration standard; contracts (API, data, integrations) |
| **Activities** | Merge; run integration checks; reconcile API, schema and dependency changes; resolve conflicts; keep the main line buildable |
| **Outputs** | Updated main line; recorded integration results |
| **Exit** | The main line builds and its automated checks pass; work item marked integrated |

### 2.6 Build & Handoff

| | |
|---|---|
| **Purpose** | Produce a reproducible build of the agreed scope and give quality engineering everything needed to test it. |
| **Inputs** | Integrated main line; Implementation Plan; Intake Manifest |
| **Activities** | Build from a clean state; record versions, configuration and dependencies; compile the traceability from `WI-` to DPP IDs; list known issues, deviations and open `EQ-`; verify the handoff criteria |
| **Outputs** | Build Record (`BLD-`); QE Handoff Package |
| **Exit** | [QE handoff criteria](04-dpp-integration.md#8-sdf-to-qe-handoff-criteria) met, or the exceptions are accepted and recorded |

## 3. Roles

Roles describe responsibilities, not people. One person may hold several; in a solo project one person holds all of them.

| Role | Responsibility in SDF |
|---|---|
| Engineering Lead | Owns intake decision, baseline, standards, and the handoff |
| Developer | Implements work items; verifies own changes; raises queries |
| Reviewer | Reviews changes against the standard |
| Build Owner | Owns reproducibility and the Build Record |
| DPP owners (Product Manager, Architect, Designer) | Answer `EQ-` queries and own changes to approved DPP documents |
| QE Lead | Accepts the handoff |

## 4. Feedback loops

| Loop | From → To | Mechanism |
|---|---|---|
| Clarification, conflict or change | Engineering → DPP | `EQ-` with the DPP IDs involved; outcome recorded as a DPP decision (`DEC-`) |
| Defects and findings | QE → Engineering | New work items citing the finding and the DPP IDs affected |
| Process improvement | Engineering → SDF | Retrospective notes become issues against the framework (see principles) |

## 5. Continuous activities

These run throughout and are not phases: traceability upkeep, engineering documentation, dependency and security hygiene, and risk review (engineering risks are recorded against DPP `RISK-` items or added to the Engineering Readiness Review).

## 6. Profiles

The workflow is identical in every profile; depth differs. See [profiles](06-profiles.md): **solo** (fewer artefacts, self-review), **team** (all artefacts, second reviewer) and an experimental **enterprise** profile (formal approvals and audit evidence).

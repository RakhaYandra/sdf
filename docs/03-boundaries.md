---
id: SDF-DOC-boundaries
type: doc
title: Framework Boundaries
status: draft
version: 0.1.0
---

# Framework Boundaries

SDF owns engineering execution. Everything else is consumed or handed on, and SDF must not redefine it without the owning framework's change process.

## 1. Responsibility map

| Concern | Owner | SDF's relationship |
|---|---|---|
| Discovery, strategy, goals and metrics | DPP | Consume IDs only |
| Requirements, scope, prioritisation | DPP | Implement what is approved; query when unclear |
| Architecture and ADRs | DPP | Implement; may *propose* a change through `EQ-` |
| Technology stack selection | DPP | Use the approved stack; query when it is silent |
| UX/UI and product design decisions | DPP | Implement approved design |
| Security, privacy and compliance *requirements* | DPP | Implement requirements; apply engineering security practices |
| Test strategy and quality bar | DPP | Run developer-level checks the strategy assigns to engineering |
| Test scenarios, test cases, system testing, UAT | Quality Engineering | Provide handoff; fix findings |
| Release planning | DPP / SD&O | Provide a build; no release decisions |
| Deployment, production monitoring, maintenance | SD&O | Provide a build and instrumentation as specified |
| **Repository, environment baseline, conventions** | **SDF** | |
| **Coding, Git, review, configuration, engineering security standards** | **SDF** | |
| **Work breakdown into implementable items** | **SDF** | |
| **Implementation, integration, code review, developer verification** | **SDF** | |
| **Build definition and reproducibility; engineering documentation; QE handoff package** | **SDF** | |

## 2. Overlaps with DPP and how they are resolved

| Overlap | Resolution |
|---|---|
| DPP Working Agreements hold the Definition of Ready and Done and one line on branching and review | DPP keeps the Definition of Ready and Done. SDF supplies the Git and review standards that the line points to, and does not create a second Definition of Done. |
| DPP Test Strategy defines test levels, including developer-level tests | DPP defines the levels and the bar. SDF executes the engineering-owned levels and records the evidence. |
| DPP Environment Strategy defines environments | DPP defines them. SDF sets up the development environment to match and records it in the Baseline Setup Record. |
| DPP Deployment Plan defines how a release is deployed | Out of SDF. SDF delivers a reproducible build and its Build Record; deployment belongs to SD&O. |
| DPP Observability and Event Tracking Plans define instrumentation | DPP defines the monitoring rules (`MON-`) and events (`EVT-`). SDF implements them as work items. |

## 3. What SDF may do about DPP content

| Situation | Allowed action |
|---|---|
| Item is clear | Implement it. |
| Item is ambiguous, missing or contradictory | Raise an `EQ-`. Work may continue on unaffected parts. |
| Engineering finds a better approach | Raise an `EQ-` proposing the change. DPP owners decide and record it. |
| Pressure to "just decide locally" | Do not. A local decision that changes behaviour, architecture or scope is an undocumented change. |

## 4. Out of scope for SDF entirely

Business case, pricing, market analysis; choosing between products or vendors; test case design and execution beyond developer-level checks; release scheduling; production operations; organisational or HR matters.

## 5. Boundary test

When unsure whether something belongs in SDF, ask: *does it describe how engineers turn approved decisions into working software?* If it decides *what* or *why*, it belongs in DPP. If it verifies *the product* against requirements, it belongs in Quality Engineering. If it runs or changes *production*, it belongs in Software Delivery & Operations.

---
id: SDFEX-baseline
title: Baseline Setup Record: SlotWise
type: example
status: experimental
version: 1.0.0
dpp_inputs: [technology-stack, architecture-overview, working-agreements]
---

# Baseline Setup Record: SlotWise

## 1. Repository and Structure

| Decision | Choice | Reason |
|---|---|---|
| Repository layout | One repository for the booking service and web pages | Two engineers; one deployable unit (ADR-0001, ADR-0003) |
| Top-level structure | `src/` application, `db/` migrations, `tests/`, `docs/` engineering notes | Mirrors the building blocks in the Architecture Overview |
| Branching approach | Short-lived branch per work item merged by pull request into the main line | [Git workflow](../../standards/git-workflow.md) |
| DPP documents | Kept in the planning repository; referenced by tag `planning-r1-2026-11-27` and ID | Avoids copies |

## 2. Standards Adopted

| SDF source | Value |
|---|---|
| SDF repository | https://github.com/RakhaYandra/sdf |
| SDF version or commit adopted | 0.3.0 |

| Standard | Adopted as is / adapted | Deviations |
|---|---|---|
| [Coding conventions](../../standards/coding-conventions.md) | Adopted; public style guide and automatic formatter for the chosen language | None |
| [Git workflow](../../standards/git-workflow.md) | Adopted | None |
| [Review standard](../../standards/review-standard.md) | Adapted: the other engineer reviews; self-review after a half-day pause when only the author is available (matches DPP Working Agreements) | Recorded here |
| [Configuration management](../../standards/configuration-management.md) | Adopted | None |
| [Engineering security](../../standards/engineering-security.md) | Adopted; dependency scan on every build (SR-008) | None |
| [Engineering documentation](../../standards/engineering-documentation.md) | Adopted | None |

## 3. Development Environment

Prerequisites and versions come from the DPP Technology Stack: Node.js LTS with TypeScript (version confirmed in EQ-003) and a local PostgreSQL 16 instance. Steps: clone, install dependencies from the lock file, copy the configuration template, create a local database, run migrations, start the service. The local environment matches the DPP Environment Strategy for development; the queue is replaced by an in-process stub.

## 4. Configuration and Secrets

Configuration is supplied through environment variables per environment. The repository holds a template without values. Secrets and link-signing keys live in the managed secret store (SR-004) and are never committed.

## 5. Dependencies

Declared in the package manifest with a lock file. Updates arrive as separate reviewed changes; the build fails on a Critical vulnerability finding (SR-008).

## 6. Build Definition

A clean-state build installs from the lock file, compiles, and produces one deployable artefact versioned with the source revision and `BLD-` number.

## 7. Automated Checks

| Check | Runs when | Supports Done item |
|---|---|---|
| Build | Every change | "Deployable to the test environment" |
| Unit tests (booking and cancellation rules) | Every change | "Automated tests required by the Test Strategy pass" |
| Integration tests (service, data store, queue) | Every change and nightly | Same |
| Formatter and linter | Every change | Review readiness |
| Dependency vulnerability scan | Every build | SR-008 |

## 8. Verification

- [x] A person who did not set up the baseline (the second engineer) built it and ran every check using only this record.

## Completion Criteria

- [x] Every section is filled.
- [x] The verification in section 8 was done by someone else.
- [x] Checks are mapped to the Definition of Done.
- [x] The SDF version or commit adopted is recorded.

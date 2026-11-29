---
id: SDFEX-build
title: Build Record: BLD-001
type: example
status: experimental
version: 1.0.0
dpp_inputs: [technology-stack]
---

# Build Record: BLD-001

## Build Facts

| Field | Value |
|---|---|
| ID | BLD-001 |
| Date and builder | 2027-01-29, Build Owner (engineer 2) |
| Source revision | `a41c9e07d2b6` (invented for the example) |
| Scope | WI-001 to WI-013; DPP pin `planning-r1-2026-11-27` |
| Build environment | Clean runner image; tool versions as in the [Baseline Setup Record](05-baseline-setup-record.md) |
| Dependency state | Lock file at the source revision |
| Configuration used | `staging` configuration set; no secrets in the record |
| Artefacts | `slotwise-service` version 0.9.0+bld001, checksum recorded with the artefact |

## How to Reproduce

Check out the source revision, follow section 6 of the Baseline Setup Record from a clean state, and compare the artefact checksum.

## Results

| Check | Result | Evidence |
|---|---|---|
| Clean build | Pass | Build log |
| Unit tests | Pass | Test report |
| Integration tests | Pass, including the 1,000-attempt concurrency test | Test report |
| Static analysis and style | Pass | Report |
| Dependency vulnerability scan | Pass; no Critical findings (SR-008) | Scan report |

## Deviations from the Baseline

None.

## Completion Criteria

- [x] The source revision is exact and the main line was green at it.
- [x] Someone other than the builder reproduced the build from this record.
- [x] Results of every check are recorded.

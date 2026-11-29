---
id: SDF-GUIDE-github
type: guide
title: Using SDF on GitHub
status: experimental
version: 0.1.0
---

# Guide: Using SDF on GitHub

**Technology-specific and optional.** SDF does not require GitHub. This guide maps SDF practices onto GitHub features for projects that use it. Feature names and settings change; check GitHub's current documentation and treat this as a map, not a specification.

## Mapping

| SDF practice | GitHub feature | Level |
|---|---|---|
| Short-lived branch per work item ([Git workflow](../standards/git-workflow.md)) | Branch named after the work item, for example `wi-004-booking-guard` | Recommended |
| Change description with work item and DPP IDs ([template](../templates/change-description.md)) | Pull request description, pre-filled by a pull request template | Recommended |
| Main line always builds; checks before merge | Required status checks on the protected main branch | Recommended |
| Review before merge ([Review standard](../standards/review-standard.md)) | Required pull request review on the protected branch | Recommended |
| Engineering Query Log (`EQ-`) | Issues labelled `eq`, linked to the DPP item, or a log document; pick one and keep it the single home | Recommended |
| Work items (`WI-`) | Issues or a project board, always carrying the `WI-` identifier and cited DPP IDs; the Implementation Plan stays the source of truth for the mapping | Recommended |
| Build marker (`BLD-`) | A tag or release created from the built revision | Recommended |
| Automated checks | A workflow that runs build, tests, static analysis and dependency scan | Recommended |

## Pull request template

Place the Change Description shape in `.github/PULL_REQUEST_TEMPLATE.md`:

```
Work item: WI-
Implements: (DPP IDs)

What changed
-

How it was verified
-

Deviations and queries
-

Reviewer notes
-
```

## Protecting the main branch

Settings to consider: require pull requests, require the checks from the baseline to pass, require at least one approval (team profile), and do not allow bypassing for administrators unless the project records an exception. GitHub also provides **rulesets** as a more flexible alternative to branch protection rules; both can be used together and their rules are layered. See the [GitHub rulesets documentation](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets). A solo maintainer cannot approve their own pull request under a required-review rule; if that is the case, rely on required checks and the solo self-review in the [merge-ready checklist](../checklists/merge-ready.md), and record that choice in the Baseline Setup Record.

## Keeping the link to DPP

If DPP documents are in another repository, pin the tag or commit in the Intake Manifest and reference documents by ID; do not copy them. A scheduled or manual workflow can run `sdf-check --project` against a checkout of the pinned DPP version (see [scripts](../scripts/README.md)).

## Limits

This guide does not cover access management, organisation policies, secrets handling on the platform or deployment. Those belong to the baseline decisions and to Software Delivery & Operations.

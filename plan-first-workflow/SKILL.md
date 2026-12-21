---
name: plan-first-workflow
description: Plan and deliver features and non-trivial changes in projects that follow the plan-first workflow. Get explicit plan approval before coding and keep the plan and implementation on the same bookmark and PR. Investigate before opening a PR if the need or scope is unclear. Use the lightweight path for small changes.
---

# Plan-First Feature Workflow

For a new request, start with [investigation (0)](references/investigate.md). Skip further investigation when existing evidence already establishes the need and scope of the change.

For ongoing work, choose the current phase below and read only its reference. Load shared references when that
phase needs them.

## Always apply

- Write code in English, including identifiers, comments, and docstrings.
- Every commit message and every PR title must follow Conventional Commits:
  - Use `type: description` for the commit subject or PR title. Choose the type by what changed: `feat` for a new feature (`feat: add CSV export`), `fix` for a bug fix, and `docs` for documentation only.
  - Add an optional scope in parentheses to name the affected component, as in `fix(parser): handle empty input`. A draft plan PR title might be `docs(plan): outline CSV export`.
  - For a breaking change, put `!` immediately before the colon, as in `feat(api)!: require an access token`, or add a `BREAKING CHANGE: <description>` footer to the commit message. Use `!` in the PR title when the PR introduces a breaking change.
  - Write the commit subject and any commit body in English. Separate the optional body from the subject with a blank line.
- At project startup, run `jj root`. Reuse the workspace if it exists. If the project has no jj workspace, run `jj git init --colocate` at the project root (the checkout root for an existing Git repository) so `jj` and `git` share the same working tree. Confirm `jj status` succeeds before continuing.
- **One feature = one feature-record document = one bookmark = one PR.** The draft plan PR
  becomes the implementation PR; never open a second implementation PR or merge/close the
  plan PR to start fresh.
- The first draft commit contains only the plan, including demo code and its expected result. Do not write tests or production code before explicit user approval.

## Architecture check before coding

Before designing a code change and before starting or resuming implementation (including tests and small fixes), read and apply [code-principles](../code-principles/SKILL.md) from the workflow's physical source directory. Trace the affected callers and data flow. Identify who owns each rule and state transition, which public contracts callers use, and the direction of dependencies.

For planned changes spanning modules, record those decisions in the feature record and verify them against the code before editing. If the design requires bypassing an owner or threading feature details through unrelated layers, resolve the boundary first. Return material changes to the approved design for approval. For a small local fix, check the existing boundary in place without creating a plan.

## Choose the current phase

| Current state | Read |
| --- | --- |
| The need for a change or its scope is unclear | [Investigation (0)](references/investigate.md) |
| Evidence supports a trivial or very small change with clear scope | [Small changes](references/small-changes.md) |
| Evidence supports a scoped feature or non-trivial change and no plan PR exists | [Planning (1)](references/plan.md) |
| The draft plan PR is open; explicit approval is pending | [Approval gate (2)](references/approval-gate.md) |
| The plan is approved and implementation is pending or underway | [Implementation (3)](references/implement.md) |
| Implementation and validation are complete | [Deslopify the outgoing change, then review it](references/review-gate.md#deslopify-the-outgoing-change) |
| Implementation is pushed; validation, readiness, or merge remains | [Finishing (4-5)](references/finish.md) |

## Supporting references

- When creating or updating the feature record, read [document rules](references/feature-record.md)
  and use [the template](assets/feature-record-template.md). Revise affected sections in place
  so the document contains only the current plan. Do not maintain a change history.
- Before version-control operations, read [Jujutsu mechanics](references/jj-mechanics.md).
- Before publishing, follow [the workflow review routing](references/review-gate.md). Any documentation-only push skips the automated code review gate; a push containing code or tests uses the standalone [jj-review-gate subskill](../jj-review-gate/SKILL.md).

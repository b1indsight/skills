# [Feature or refactor]: Feature record

**Goal:** [Who encounters the current behavior, what should change for them, and what observable outcome defines success?]
**Non-goals:** [Explicitly name what stays outside this change—such as wire/schema versions, unrelated modules, or deferred follow-ups.]

## 1. Initial plan

<!-- For a single-unit feature, fill the bullets below directly. For a multi-part refactor or staged simplification, optionally group into `### Part 1: ...`, `### Part 2: ...` (each independently reviewable and verifiable) and add a brief sequencing note at the end. -->

- **Current state and problem:** [Briefly describe the real flow, duplication, or boundary friction motivating this change. Link the affected architecture or walkthrough page instead of copying it.]
- **Acceptance demo:** [State the starting conditions and show a short caller example with representative input. Contrast the current result with the expected return value, error, or visible state change. Include a key boundary or failure case if it distinguishes the intended behavior. Link the relevant walkthrough if it exists.]
- **Cross-module interface and behavior:** [If a boundary changes, name the caller and the module that owns the contract. Sketch only the changed signatures, fields, or state transitions and explain what callers must do differently. Describe any change to module responsibilities, dependencies, or data flow and link the affected architecture page.]
- **Compatibility and legacy cleanup:**
  - *Invariants & migration boundary:* [Note protocol, schema, in-flight job, or rolling-upgrade constraints.]
  - *Remove in this change:* [Name obsolete branches, write-only plumbing, re-export shims, or superseded fixtures to delete alongside the new path.]
  - *Retain for history (if any):* [Name persisted historical decoders or compatibility fields that must remain, and why.]
- **Rejected alternatives and reasons:** [Name credible alternatives actually considered, such as keeping the existing behavior or a narrower/broader redesign. State the concrete requirement each misses or the cost that ruled it out, and the trade-off the chosen approach accepts.]
- **Sequencing and verification focus:** *(Optional for single-PR changes)* [Order multi-part units by dependency and PR split. Name the key invariants to test (including guard/ablation checks) and the project docs to update—keep test commands and counts in PR evidence, not here.]

## 2. PR change timeline

<!-- Start empty. For each substantive amendment, append the next numbered entry (distinguishing proposed vs approved). Use the same subjects as the initial plan; include only those affected. -->
<!--
### [001]: [Amendment summary and decision status]
- Reason and superseded scope: [What requirement, constraint, or review finding triggered this change? Link any earlier decision or section it replaces.]
- Acceptance demo: [Which input, call, or expected result changes? Show the revised example and its observable outcome.]
- Cross-module interface and behavior: [Which caller or owner is affected? Describe the contract before and after, linking the architecture page if the boundary moves.]
- Compatibility and legacy cleanup: [Which newly obsolete paths or shims are removed, and what historical compatibility remains?]
- Rejected alternatives and reasons: [What alternative was considered and ruled out for this amendment?]
-->

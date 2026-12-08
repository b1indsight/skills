# [Feature]: Feature record

**Goal:**
- [Who encounters the current behavior and what observable change this delivers.]
- [What stays explicitly outside this change. If the scope spans multiple independent features or refactor units, split into separate plans (one per feature/bookmark/PR) and link them here instead of bundling them.]

## 1. Initial plan

### Acceptance demo
- [Starting conditions and a short caller example with representative input.]
- [Current result vs. expected return value, error, or visible state change.]
- [Key boundary or failure case that distinguishes the intended behavior. Link the relevant walkthrough if it exists.]

### Cross-module interface and behavior
- [Caller, contract owner, and changed signatures, fields, or state transitions (plus what callers must do differently).]
- [Changes to module responsibilities, dependencies, or data flow. Link the affected architecture page.]
- [Migration/compatibility boundary: obsolete paths, shims, or fixtures removed with this change, and any historical compatibility that must remain (with why).]

### Rejected alternatives and reasons
- [Credible alternatives actually considered, including keeping the existing behavior.]
- [The concrete requirement each misses or the cost that ruled it out.]
- [The trade-off accepted by the selected approach.]

## 2. PR change timeline

<!-- Start empty. For each substantive amendment, append the next numbered entry (distinguishing proposed vs. approved). Use the same three subjects as the initial plan; include only those affected. -->
<!--
### [001]: [Amendment, reason, and decision status]
- Acceptance demo: [Which input, call, or expected result changes? Show the revised example and its observable outcome.]
- Cross-module interface and behavior: [Which caller, owner, contract, or legacy/compatibility boundary changes? Link the architecture page if the boundary moves.]
- Rejected alternatives and reasons: [What requirement or evidence changed the choice? Name the rejected option and link any earlier decision this supersedes.]
-->

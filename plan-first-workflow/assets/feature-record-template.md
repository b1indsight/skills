# [Feature]: Feature record

**Goal:**
- [Who encounters the current behavior and what observable change this delivers.]
- [What stays explicitly outside this change. If the scope spans multiple independent features or refactor units, split into separate plans (one per feature/bookmark/PR) and link them here instead of bundling them.]

## Plan

<!-- Revise affected sections in place. Keep only the current plan. -->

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

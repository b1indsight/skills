---
name: code-principles
description: Mandatory code principles for any task that updates code. Use this skill without exception for implementation, fixes, refactoring, test changes, and every other code update.
---

# Code Principles

Apply these principles before writing or modifying code. Review the final diff against them before finishing the task.

## Architecture Before Implementation

Sound layering and cohesive modules take precedence over minimizing the diff. A working feature that breaks module boundaries is incomplete.

1. Before coding, trace the affected flow. Identify which module owns each rule and state change, what callers need from its public API, and which way dependencies must run. If the existing boundaries fit, implement directly within them.
2. If the feature would force callers to reach into another module's internals or duplicate its decisions, fix the affected boundary first. Move the decision to its owner and expose the operation callers need. Keep coordination across modules in the layer responsible for the workflow.
3. Do not bypass boundaries with shared mutable state, callbacks that reverse dependencies, or flags threaded through unrelated layers. If implementation reveals a need for such a shortcut, stop and revisit the design before continuing.

For example, if both an HTTP handler and a background job can cancel an order, put cancellation rules and the state transition in the order module. Both callers invoke the same operation. Neither should inspect storage fields to decide whether cancellation is allowed.

## Testing Principles

1. Keep test scope proportional to the change's risk and complexity: invest more where a failure is costly or the logic is complex, and less where it is trivial.
2. Add tests only when they protect meaningful behavior or a credible regression risk. Omit tests for very small functions whose behavior is deterministic, straightforward, and unlikely to fail.
3. Keep happy-path tests simple. Avoid verifying the same logic repeatedly; prefer one representative test whenever possible.
4. Reduce each regression test to the smallest scenario that proves the regression. Add a comment explaining both the triggering mechanism and the real-world scenario.
5. Keep tests deterministic, fast, and readable. Mock I/O, time and sleeps, network access, synchronization, and similar dependencies when the real one would be slow or unreliable.

## Docstrings and Comments

1. Add a docstring to complex functions, methods, classes, and interfaces, and to a module's public API. Explain how to use it, and include an example when the usage is not obvious.
2. Add a comment to explain *why* something is done, or to supply context or detail the code cannot express on its own. Do not restate what the code already makes clear.

## Abstraction and Duplication

1. Avoid over-abstraction, but don't let duplication spread silently. For a small, local second copy, leave a note linking the two sites instead of abstracting on sight, and extract only once they must change in lockstep, drift, or recur a third time. Keep by-design duplication separate, never merge merely coincidental similarity, and never duplicate large or load-bearing logic. Prefer duplication over the wrong abstraction.
2. Add a layer of indirection only when it hides a real variation or decision behind a stable boundary and thereby reduces overall complexity. Prefer direct, explicit code; thin wrappers, pass-through layers, and generic mechanisms that obscure simple assumptions are not worth it.
3. Add a parameter, flag, mode, or option only when a caller actually varies it; a knob every caller sets to the same value is dead complexity. If special-case conditionals begin to spread, simplify the data or state model so branches disappear instead of moving the same complexity into helpers or dispatchers.
4. Prefer structural changes that remove concepts, branches, or moving parts over refactors that merely rearrange the same complexity.

## Ownership and Boundaries

1. Keep logic in the package, service, or module that owns the concept, and reuse its canonical helpers. Do not leak feature-specific details into shared paths or introduce bespoke near-duplicates without a clear reason.
2. Make type and API boundaries express their invariants explicitly. Do not use unnecessary `any`, `unknown`, casts, optional parameters, or silent fallbacks to hide an unclear contract.
3. Keep modules cohesive. Split a file when a change adds a distinct responsibility or makes the module materially harder to reason about; judge this by cohesion, not a fixed line count.
4. Keep module dependencies and calls one-way, from higher to lower levels of abstraction. Lower-level modules must never depend on or call higher-level modules, directly or indirectly.

## Scope and Consistency

1. Choose the smallest change that meets both the functional and architectural requirements. Include restructuring required to preserve module boundaries. Keep it confined to the affected flow and avoid unrelated cleanup or speculative flexibility (YAGNI).
2. Match the surrounding code's conventions, naming, and idioms instead of introducing your own.

## Error Handling

1. Validate inputs at trust boundaries, and handle each error where you can actually act on it — never swallow errors silently or catch broadly without handling them.
2. Fail fast on programmer errors; degrade gracefully on expected operational failures.

## Completion Check

Trace the changed calls and data flow in the final diff. Check that each rule has one owner, callers use public contracts, and dependencies remain one-way. Fix any new boundary violations before delivery, even if tests pass. Review the remaining principles and confirm that test scope matches the change's risk and complexity.

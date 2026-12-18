# Phase 3: Implementation

Implement the current, explicitly approved plan on the same bookmark and PR.

## Implement the approved behavior

Start implementation with `jj new "$bookmark"` on the published feature tip. The working copy moves to the new child; the bookmark stays on its parent. Move the bookmark onto implementation code only after review, using the exact reviewed commit ID.

Keep only these two kinds of new or changed tests:

- **Behavior tests:** Derive cases only from the approved acceptance demo and its expected outcomes. When an existing module's behavior changes, update its corresponding behavior test in place rather than adding a parallel test. Do not omit or weaken an approved expectation.
- **Regression tests:** For a bug fix, reproduce the reported failure at the affected interface, confirm the test fails for that reason before the fix, and run it unchanged against the fix. If the demo-derived behavior test already reproduces the bug, use that same case rather than duplicating it.

Implement the interface changes with their affected callers, or update the existing algorithm. Keep caller-visible guarantees beside the declarations and comment on non-obvious implementation choices where they are made. Run the behavior and applicable regression tests against the real implementation, along with the project's existing required checks. Temporary validation probes and ablation experiments are not additional committed tests.

Keep the module map and end-to-end walkthrough current under the [document rules](feature-record.md). If the approved scope, expected outcomes, architecture, boundary behavior, or approach must change, revise the affected plan sections in place. Explain the proposed change in the PR and obtain [explicit approval](approval-gate.md) before changing the affected tests or implementation.

Report implementation status and link evidence in the PR. Distinguish completed work from approved work that remains.

## Validate added complexity with ablation experiments

After implementation and before automated code review, test whether added complexity is
necessary and effective. Compare the implementation with simpler variants that remove or
replace each material mechanism, using the same representative inputs and conditions.
Change one mechanism at a time; compare coupled mechanisms together when needed.

Use the plan's acceptance criteria to judge observed behavior, benefits, and costs. Keep a
mechanism only when evidence shows that a simpler variant misses a requirement or makes a
meaningful trade-off that justifies the complexity; otherwise simplify the implementation.
Report the setup, reproducible commands, results, and limitations in the PR evidence. If the comparison calls for a different design, revise the decision and rationale in place and obtain approval as above.
A proposed experiment or plausible explanation is not evidence; if a comparison cannot run
or is inconclusive, record the limitation. Resolve the uncertainty or defer the unsupported
mechanism before review.

Keep experiments proportional to the change. If no material complexity was introduced, note
why ablation does not apply. After simplifying, rerun affected checks before review.

## Run deslopify, then review and publish

Follow the [deslopify step](review-gate.md#deslopify-the-outgoing-change) on the completed implementation. Prepare the resulting implementation, any related documentation updates, and changelog as one described commit on the published feature tip. Follow the [code-bearing push sequence](jj-mechanics.md) to review that exact commit and publish it on the same bookmark and PR. A critical finding or execution failure stops publication; follow the [review and rework rules](review-gate.md).

## Then

Once the implementation is pushed, go to [finish.md](finish.md).

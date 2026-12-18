# Project documents and the feature record

Maintain two long-lived documentation directories in the target project. Use its existing equivalents when present; otherwise use `docs/architecture/` and `docs/feature-walkthroughs/`.

- **Architecture** describes the system down to modules: their responsibilities, dependencies, and the data or control that crosses their boundaries. Stop at the module boundary. Update the affected pages when this map changes.
- **Feature walkthroughs** guide a reviewer through a feature from trigger to observable result. State the starting conditions, who or what triggers the flow, the steps to follow, and what counts as success. Include failure or retry outcomes when they change what the user sees. Link the demo-derived behavior test and update the walkthrough when the flow changes.

During planning, link existing pages and describe proposed changes in the feature record. During implementation, update the affected pages alongside the code. If either directory is missing, start it with just the modules or walkthrough needed for the feature being implemented; leave unrelated parts of the repository undocumented until work touches them.

These directories describe the project across PRs. The feature record describes one proposed change. If a request spans multiple independent features or refactor units, write separate feature records—one per feature, bookmark, and PR—and cross-link them instead of bundling unrelated parts into one plan. Keep an existing plan at its original path. For a new plan, use the project's convention or `docs/feature-record/<slug>.md`. Link the affected project pages rather than copying the module map or maintaining a second signature list.

The [template](../assets/feature-record-template.md) adapts the [Rust RFC outline](https://github.com/rust-lang/rfcs/blob/master/0000-template.md) for proposal review. Include the acceptance demo and expected result, cross-module interface and behavior, and rejected alternatives with reasons. Describe any architecture changes, compatibility boundaries, obsolete paths to remove, and historical compatibility to retain. Keep the demo separate from the interface sketch. Do not invent a contract, cleanup item, or rejected option. Keep private algorithms, helper inventories, and per-file implementation steps out of the plan.

Keep only the current plan. When it changes, replace outdated text directly in every affected section. Leave unrelated sections intact. Do not append revisions or retain earlier versions in the document. When editing a plan with an existing change history, first incorporate any still-relevant decisions and rationale into the appropriate sections, then remove the history.

Keep approvals, commits, tool runs, and routine implementation progress out of the plan. Keep test commands, results, and remaining validation limits with the PR evidence. Do not record volatile project statistics such as test counts or coverage figures in the plan.

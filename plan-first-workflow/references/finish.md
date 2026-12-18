# Phases 4-5: Finishing

You're here because the code is pushed on the PR. What's left is to prove it's ready, promise
that to the reviewer, and merge.

## 4. Validate & mark ready

Read [the document rules](feature-record.md) before updating the feature record.

Compare the behavior tests with the current approved acceptance demo. Verify every expected outcome is exercised. For a bug fix, verify the regression case passes against the fix.

Run the project's required checks (tests, typecheck, lint, or build as specified in `AGENTS.md`) and re-read the final diff against the approved plan. Follow the affected feature walkthrough from its trigger to its observable result. Verify the module map and flow match what ships. Report validation, ablation outcomes, and remaining limitations in the PR.

If validation requires a plan change, revise the affected sections in place and obtain [explicit approval](approval-gate.md) before implementing it. For any further code changes, rerun affected ablation comparisons and use the [shared review gate](review-gate.md) again on the same bookmark.

Push any documentation updates on the same bookmark. Mark the draft PR ready **only** when implementation, docs, changelog, and validation are all complete.

## 5. Merge

Merge only after final review of the **completed implementation**, never at the plan stage.
After merge, re-sync (`jj git fetch --remote origin`) and rebase any remaining work onto the new
base before continuing.

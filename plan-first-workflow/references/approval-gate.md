# Phase 2: STOP until explicit user approval

Do not write tests or implementation code until the user explicitly approves the current plan: the goal and scope, the acceptance demo and its expected outcomes, any cross-module contract or architecture changes, and the chosen approach in light of the rejected alternatives. An open draft PR, passing checks, silence, or a request for revisions is not approval. Keep the draft PR open; do not mark it ready or merge it.

If review changes the proposal, revise the affected sections of the [feature record](feature-record.md) in place. Keep the design, demo, and expected results consistent. Push that documentation-only revision to the same bookmark and draft PR, then stop again for explicit approval of the revised plan.

In every approval request, link the feature record at the commit just published. After a revision, read `plan_commit` from `jj log --no-graph -r "${bookmark}@origin" -T commit_id` and use `$repo_url/blob/$plan_commit/$plan_path`. The original draft link identifies only the first version.

Only after explicit approval, continue to [implementation](implement.md) on the same PR.

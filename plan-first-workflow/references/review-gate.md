# Review within the plan-first workflow

The [first planning commit](plan.md) and other documentation-only revisions go directly to publication.

## Deslopify the outgoing change

After implementation and validation, inspect the outgoing code or test diff in a read-only pass. Trace the changed behavior through its callers and tests. Use the approved design and earlier review decisions to identify complexity that serves a requirement.

- Look for state kept in sync across callers, unclear resource ownership, and helpers that hide side effects. Before proposing a simpler representation, check which guarantees callers rely on during success, failure, and cancellation.
- Combine code when it shares a responsibility and the same constraints. For a public interface change, identify affected callers and assess compatibility.
- For tests and benchmarks, check that fixtures exercise the intended path and that the timed region measures the claimed work.

Report worthwhile findings in the conversation, ordered by maintenance benefit. For each, cite the location and caller, explain the cost and proposed change, and identify how to verify the behavior. Flag suspected defects with their verification status. If nothing warrants a change, proceed directly to review.

Apply any simplifications the user has selected within the agreed scope and rerun affected checks. For a bug fix, reproduce the failure with a regression test. For a performance claim, compare the same workload and configuration before and after the change. Submit the resulting revision to the review gate.

## Review and publish

Use the standalone [jj-review-gate skill](../../jj-review-gate/SKILL.md) for every code-bearing push, including test changes.
Read its entrypoint and [execution procedure](../../jj-review-gate/references/review.md)
before running the gate. It owns the review criteria, result handling, execution permissions,
timeout, and findings-driven rework rules.

See [the routing table](jj-mechanics.md). Keep the same bookmark and PR throughout the feature.
After the gate passes, the workflow sets the bookmark to the returned commit ID and pushes it
to update the existing PR. A critical result or execution failure stops both operations.

For projects linking this workflow from the shared skills repository, the workflow command
path forwards to the sibling `jj-review-gate` implementation:

```bash
.agents/skills/plan-first-workflow/scripts/review.sh [revision]
```

The sibling `jj-review-gate/` directory must be present alongside `plan-first-workflow/` in
the source repository. To discover and invoke the review skill independently in a project,
also link `jj-review-gate` into that project's `.agents/skills/`.

The review script does not change bookmarks. Capture its stdout on a successful run, then use
that exact commit ID for the bookmark update. See [the command sequence](jj-mechanics.md).

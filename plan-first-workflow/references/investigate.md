# Phase 0: Determine whether a change is needed

Start with the request and the evidence already available. If they establish both the need
for a change and its scope, go straight to the appropriate path below. No separate approval is needed to move from
investigation to planning.

## Investigate an open question

1. Identify the expected outcome and what happens today. Separate the observed symptom
   from any suggested cause or fix. For a new feature, identify the capability that is missing.
2. Check the affected entry point, callers, contracts, and existing tests. When useful, run
   an existing command with a representative input. Check whether configuration, usage,
   or an existing feature already explains or satisfies the request.
3. Trace the gap to the smallest behavior or interface that needs to change. Identify affected
   consumers, what must stay unchanged, and an observable result that would demonstrate success.
4. If competing explanations imply different scopes, choose the next check that distinguishes
   them. Continue investigating while useful checks remain. If only the user can resolve a
   question, explain what you found and ask for the specific input or decision that would
   determine the scope. Resume investigation when it arrives.

While the need or scope is unresolved, keep findings in the conversation. Do not create a
feature record, publish a bookmark, open a PR, or write implementation code or new tests.
When reporting progress, distinguish observations from inferences and name the remaining
question and next check.

## Decide whether to open a PR

- **No change needed.** Explain how the current behavior meets the request, with evidence
  or a reproducible example. Finish without a PR.
- **Need or scope still unclear.** Stay in investigation, even if one possible fix looks small.
  Failure to reproduce a symptom alone does not establish that no change is needed.
- **Change needed and scope clear.** Summarize the evidence, the inferred gap, and the
  affected behavior. A specific implementation strategy can wait for planning. For a feature
  or non-trivial change, [prepare the plan and open a draft PR](plan.md). Keep the existing
  approval gate before coding. For a [small change](small-changes.md), use the lightweight
  path. Respect any request to investigate only and report findings without opening a PR.

## Example

A user reports that CSV exports lose leading zeros. Inspect the raw CSV before proposing
a formatter change. If the file contains `0012` and only the spreadsheet displays `12`,
explain the import behavior if the requested guarantee concerns the file alone. If the
guarantee is unclear, clarify whether it covers spreadsheet display too. If the exporter
turns the string `0012` into `12` despite a contract to preserve identifiers, the evidence
supports a scoped fix to identifier serialization. Numeric columns should remain unchanged.

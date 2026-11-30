---
name: deslop
description: "Strip redundant tests, speculative guards, single-caller wrappers, and dead churn before commit; spawns Slop Sicko over the diff, applies accepted structural cuts, and re-verifies."
disable-model-invocation: true
---

# Deslop

Spawn Slop Sicko over the diff. Act on accepted cuts and re-verify behavior.

Defer to Slop Sicko's fresh perspective. Do not protect tests or wrappers merely because an earlier step wrote them.

## Scope

Use the caller's files or diff. Otherwise use the current diff against the base branch, default `main`, including the working tree.

## Steps

1. Spawn a general-purpose subagent (see [`../poteto-mode/references/harness.md`](../poteto-mode/references/harness.md)). The first line of its kickoff is `Read <absolute path of this skill's folder>/references/slop-sicko.md in full and act as Slop Sicko before any work.` Then pass the scope and the task goal in one sentence. Pick each subagent's reasoning level for the job, per the Subagents section of the **poteto-mode** skill. Do not restate its rules. If your harness has no subagent tool, run [`references/slop-sicko.md`](references/slop-sicko.md) yourself in a fresh pass over the scope.
2. Inspect its report and diff. Reject newly invented features or abstractions, scope escapes into untouched pre-existing code, deletions that break intended behavior, deletions protected by an explicit keep-list clause, and misstated `MUST CUT` reasons. Restore a deletion only with an exact keep-list clause and scoped proof. If a cut is ambiguous, do not restore. When a `REVIEW` keep claims an external rule, leave it intact and report it open unless you prove it false. Revert and rerun one rejected report with the failure named. If you reject the rerun too, revert only its rejected findings, report them open, and go on with the accepted ones.
3. Apply accepted `MUST CUT` structural findings in scope (collapse single-caller wrappers, inline pass-through layers, remove dead compatibility paths, shrink mutable scope). Apply **principle-laziness-protocol**, **principle-minimize-reader-load**, **principle-subtract-before-you-add**, and **principle-test-behavior-not-implementation**. Never widen the scope fence or add new abstractions while collapsing old ones.
4. Re-verify the touched paths on the real test suite, typecheck, and build (**principle-prove-it-works**). If a cut broke compilation or a real required behavior, restore only the minimal behavior-proving check or update the broken caller, then re-run until green.
5. Report the deleted test count, deleted code hunks, applied `MUST CUT` collapses, restored items (with their keep-list clause), `REVIEW` keeps, reruns, and the passing verification command output.

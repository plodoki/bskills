# Stack coordination

## Hand off an exact base

Give the launcher the branch to create, the Git ref to start from, the expected commit and the GitHub target branch as distinct values. Here issue B depends on A at commit H.

> Implement B with `implement-gh-issue` in the prepared worktree. Start at the verified tip H of the remote branch feature/a. Target feature/a with B's PR. Keep A's PR open. Check that the fetched parent still matches H before claiming. Report drift to the coordinator before adopting another revision. Own B alone. Include the parent PR link and any review-order constraint in the PR body. Report the PR URL and head, independent review, CI and feedback evidence.

For a published parent verify its live remote tip and target branch. For a dependent `t3_thread_launch` worktree use the verified local base at that exact SHA with `startFromOrigin: false`. Check object availability on the execution host, including unpublished local ancestry. These launch settings do not apply to `delegate_task`. It has no `baseRef` override. Never create a checkout manually to work around that constraint. Do not invent a remote target. Never treat a missing parent as permission to use the default branch.

## Multiple parents and early work

One PR has one target. If C needs A and B, first see whether one tip already includes the other. Otherwise choose a primary target and identify the second dependency explicitly. Prefer a clean linear chain where it satisfies the request. When integrating both is appropriate and authorized, the owner incorporates the second pinned tip into C's branch only. Explain inherited changes in C's diff, verify both tips and test their interaction. If that integration is unavailable, hold C and report the prerequisite. Dependencies across repositories require separate PR targets and compatible contract evidence.

When early overlap is authorized, agree on file ownership and the exact usable parent revision. A claim-only branch cannot supply a missing contract. Work based on an interim parent remains provisional until integrated and verified against the final parent.

## When a parent moves

1. Record old and new parent heads. Pause affected launches. Mark every dependent result that used the old work as needing revalidation, including secondary dependencies.
2. If a finding on C belongs to B, reopen B with its existing owner, even if B was green. Keep the finding tracked on C. Fix it once in B, verify B and pass its new head to every affected owner in dependency order.
3. Check ancestry using `git merge-base --is-ancestor <parent-sha> <child-sha>` on verified objects or equivalent forge evidence. Distinguish a missing object from a negative result. Check the actual delta against the intended target and identify inherited files. A clean mergeability badge alone cannot prove containment.
4. Have each owner integrate the exact missing changes on the same branch and PR within authority. Preserve the child's work and inspect shared lines against the contract. Avoid rewriting published history without authorization. Recheck the diff, affected tests, review obligations and new CI before advancing. Never carry an old verdict forward to a different diff.
5. If a parent was merged, deleted or rewritten, verify the live target and resulting history. A squash can preserve changes while losing ancestry. Establish equivalence and inspect the remaining child delta before an authorized retarget or restack. Do not duplicate inherited changes, recreate PRs or assume permission to merge descendants.

## Waiting and recovery

- **Top-level thread** — Use `t3_thread_read` with `view: "activity"` and the correct environment and thread IDs. Match the launch run. Use `t3_thread_wait` for active implementation while code work remains. Follow any returned `next` instruction. Idle status or timeout leaves the outcome unknown. Check for unanswered questions, approvals and failed setup before sending authorized decisions.
- **Delegated task** — Follow the `next` instructions from `delegate_task`. Do not poll, steer its child thread or create a replacement because it is quiet. The parent owns PR waits. A finished, writable implementation child can resume authorized repairs via `t3_thread_send` to the same owner. Read its activity first, record the new task ID, retain the original branch, PR and pass count, and follow the returned instructions. For read-only children contact the owning parent. Each delegated review pass requires a fresh `delegate_task` within the original budget.
- **Outstanding PR checks or reviews** — Inspect existing comments and review bodies first. Finish actionable coordination and pushes. Use `watch_pull_request` with the full URL for work this top-level thread must wait on, then end the turn. Other top-level owners manage their own waits. Never use sleeps, polling loops or CLI watches. On wake keep the active watch, read live status and reconsider eligible work. Reestablish a removed watch if needed. Before final handback use `unwatch_pull_request` for each coordinator watch.

`list_thread_pull_requests` is useful for recovering stack order. Its cached status cannot establish completion.

After interruption recover scope, constraints, launch IDs and owner sessions. Match PRs by repository, head and base. Compare live state with the last verified revisions and continue the first outstanding action. Keep review counts and existing goals. Prior summaries describe earlier state only.

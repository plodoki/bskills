# Stack coordination

## Hand off an exact base

Give the launcher the branch to create, the Git ref to start from, the expected commit and the GitHub target branch as distinct values. Here issue B depends on A at commit H.

> Implement B with `implement-gh-issue` in the prepared worktree. Start at the verified tip H of the remote branch feature/a. Target feature/a with B's PR. Keep A's PR open. Check that the fetched parent still matches H before claiming. Report drift to the coordinator before adopting another revision. Own B alone. Include the parent PR link and any review-order constraint in the PR body. Report the PR URL and head, independent review, CI and feedback evidence.

For a published parent use its verified remote branch. For unpublished local ancestry follow the host's local-base rules and verify object availability on the target host. Do not invent a remote target. Never treat a missing parent as permission to use the default branch.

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

Read the original owner's activity and match the actual run. An idle session or a timeout leaves the outcome unknown. Check for setup failures, unanswered questions and pending approvals. Route authorized decisions to that owner. Respect approval boundaries.

Before waiting, inspect available review bodies, threads, comments and logs through all pages. Finish actionable coordination and pushes. Use the host's supported event mechanism for the outstanding work. Avoid duplicate watches and busy polling. On wake inspect live revisions and reconsider eligible work. Release your own watches on handoff where required.

After interruption recover scope, constraints, launch IDs and owner sessions. Match PRs by repository, head and base. Compare live state with the last verified revisions and continue the first outstanding action. Keep review counts and existing goals. Prior summaries describe earlier state only.

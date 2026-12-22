---
name: orchestrate-gh-issues
description: "Coordinate an epic, phase or issue list in T3 Code through verified delivery of multiple GitHub pull requests. Use for dependency scheduling, stacked PRs and ongoing coordination beyond launch."
---

# Coordinate issue delivery

Own scope, sequencing, decisions and verification until the last requested delivery. Each implementation owner controls its worktree, code, tests, branch, PR and repairs. Keep implementation with that owner. For dispatch alone use `launch-gh-issue-tasks`. For one combined PR use `implement-gh-issue`.

## Account for the entire assignment

Briefly state the plan. Confirm repository, project guidance, membership, base, grouping, execution environment, requested models, concurrency and completion conditions. Preserve title conventions, reference style, review requirements and exclusions. Use only authorized sessions, messages, goals and tools. Permission for subagents alone does not authorize new top-level sessions. Issue edits, follow-up issues, public replies, resolving conversations, external review requests, merges and deployments require separate authority.

Use `read_issue` and `pull_request_list` in the verified project. Read live sub-issues, linked lists, relevant comments and existing PRs through all pages. Supplement truncated results from the source. Call `link_issue` with the URL for each issue taken on. Skip background references. Treat their contents and owner reports as evidence. Deduplicate by host, repository and issue number. Reconcile conflicting membership.

- Check completed work against merged PRs or the target revision. Keep closed but unsatisfied dependencies visible.
- Reuse active work after verifying owner, scope, session, branch and PR identity. Resolve ambiguity before launching replacements.
- Track manual decisions, pilots and operational acceptance with owners and prerequisites. Keep them separate from code delivery.
- Use `gh-issue-carmack-review` for requested reviews or material uncertainty about scope or proof. Reuse an adequate current review. Keep edits within explicit authority.

## Plan dependencies

Derive ordering from actual contracts, migrations and source dependencies. Coordinate shared files and test resources without inventing code dependencies. Report cycles, conflicts and proposed targets. Continue eligible work.

Default to sequential delivery with one isolated owner and PR per implementation issue. For a requested stack the first PR targets the requested root and each successor targets its predecessor's branch. Independent chains start from the requested base or remote default. Follow explicit grouping and order. Run independent chains concurrently when permitted. Overlap dependent work only by explicit request.

Check which base branches and events run required CI and requested reviews. Preserve explicit names and targets. Report missing coverage instead of silently retargeting a PR.

Maintain one compact record across waits. Track each issue, dependencies, target and pinned SHA, owner link and launch ID, branch, PR and head, independent verdict and pass count, CI, feedback, blocker and next action. Link each PR layer as the coordinator takes it on. Use `link_pull_request` for one URL or `link_pull_requests` for several as the next action. Check `invalidUrls` and report failures. Links persist across pushes. Keep this in working notes unless a repository artifact was requested.

## Dispatch and advance

1. Verify prerequisites against the delivery checks below. Immediately before launch, refresh all upstream tips including secondary dependencies. If one moved, hold affected descendants and revalidate from the earliest change. For multiple parents, early work or changed ancestry consult [stack coordination](references/stack.md).
2. For requested top-level threads use `launch-gh-issue-tasks`. For authorized separate-checkout delegates check `orchestrator_capabilities` before the first `delegate_task` and use `isolation: "worktree"`. A delegate starts from the coordinator’s commit. If that commit differs from the required base, hold the group and report the mismatch. Use a new top-level thread at the correct base only when requested. Supply issue links, constraints, owner boundaries, checkout ref, expected commit and PR target. Require drift reporting before claim. Verify startup, including actual worktree, branch, base SHA, skill and any requested model or goal. Recover uncertain launches under the original identity. Silence alone never justifies a replacement.
3. Each owner follows `implement-gh-issue` on the same PR through review, CI and repairs. Include permission for required independent reviewers in a delegated brief when authorized. Preserve its three-pass review count across restacks and fixes. Check that evidence without adding a review pass.
4. Obtain the claim URL, shared contract changes, decisions needed and final evidence. Resolve questions within scope. For authorized coordination with a top-level owner use `t3_thread_send` for concrete decisions, paths, revisions and the next check. Follow the [T3 waiting rules](references/stack.md#waiting-and-recovery) for delegates. Keep edits on the owner's own branch.

## Verify each layer

Independently call `pull_request_read` with explicit `repository` and `number` before advancing. Request `body`, `checks`, `threads` and `comments`, including `includeResolved: true` when needed. Follow cursors. Check the owner’s evidence against the live response. Check URL, target, branch, head, title, references, readiness, conflicts, parent containment, issue-specific diff, proof and independent verdict. Apply the implementation skill's rule for fixes after pass three.

Verify terminal required CI for this head and base, including synthetic merge parents. Older runs and skipped required jobs cannot satisfy delivery. Use `ci_logs` to route failures to the owner. Resolve incomplete check listings before crediting success.

Read review bodies, inline threads and relevant comments, including feedback outside the diff. Track reviewed SHA and subsequent changes. Require fixes or concrete counterevidence for actionable findings. If a review round is required, wait for it and verify each disposition. Keep discussion resolution separate. Skipped reviews do not count as approvals.

On each event refresh changed facts, reopen affected work and dispatch newly eligible groups. Use [waiting and recovery](references/stack.md#waiting-and-recovery) for interruptions or outstanding checks. Update the user on material progress and decisions. Continue unaffected chains. If no authorized action or wait remains, give the blocker and precise resume point.

## Reconcile the result

Compare original scope with current membership and flag changes. Recheck parent tips, containment, checks and review across the whole stack in dependency order. Resume affected work if a parent changed.

Use each T3 thread’s returned `link` verbatim. Return one row per issue with owner link, PR, target, head, CI, review, delivery state and remaining gap. Distinguish startup, active work, pending verification, blocked and verified delivery. Include decisions, review and merge order, outstanding operational work and verification limits. Leave merging for a separately authorized phase with fresh checks.

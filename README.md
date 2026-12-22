# bskills

Six GitHub skills for T3 Code. Choose the skill by the outcome you want.

| I want to… | Start with | Endpoint |
| --- | --- | --- |
| Turn a failure report into an issue | [gh-bug-issue-create](skills/gh-bug-issue-create/SKILL.md) | Complete draft or verified filing |
| Tighten an existing issue before coding | [gh-issue-carmack-review](skills/gh-issue-carmack-review/SKILL.md) | Exact proposal or verified authorized edits |
| Review code and its evidence | [gh-branch-carmack-review](skills/gh-branch-carmack-review/SKILL.md) | Read-only verdict for a pinned comparison |
| Deliver one issue or a group in one PR | [implement-gh-issue](skills/implement-gh-issue/SKILL.md) | Same PR ready with review and required CI |
| Send groups to separate worktrees | [launch-gh-issue-tasks](skills/launch-gh-issue-tasks/SKILL.md) | Verified startup with an owner per group |
| Coordinate multiple PRs through delivery | [orchestrate-gh-issues](skills/orchestrate-gh-issues/SKILL.md) | Verified results in dependency order |

## Use the skills

Install the folders in [skills](skills/) in the skill search path of the agent you run in T3 Code. For linked machines, confirm the skills are available on the execution host. Keep each `SKILL.md` with its `references/` subdirectory when present. If an existing skill has the same name, use a separate profile or project scope to try this version.

The two reviews and bug drafting can run independently. Install the branch review alongside implementation. For orchestration install all six together. Use a T3 project connected to the intended GitHub repository. Live operations need authenticated access. Check the tools exposed in the active thread and use their current schemas. Report missing capabilities before substituting a different workflow.

## How T3 runs the work

- [Launch and recovery](skills/launch-gh-issue-tasks/references/t3.md) covers new top-level threads with their own worktrees. Ask for new threads explicitly. Request persistent goals separately if needed.
- [Delivery](skills/implement-gh-issue/references/t3.md) covers delegated work, draft PRs, links and CI. The top-level owner handles PR watches for its delegates.
- [Stack coordination](skills/orchestrate-gh-issues/references/stack.md) covers pinned dependencies, moving parents and recovery after a wait. Read-only reviews leave GitHub and T3 links unchanged.

## Example requests

- “Draft a bug for the duplicate record after retry. Include a way to reproduce it. Keep it unpublished.”
- “Review issue #18 and propose replacement acceptance criteria. Leave the issue unchanged.”
- “Review PR #32 against its actual target. Separate checks you ran from CI evidence.”
- “Implement #18 and #19 together in one PR. Leave it unmerged.”
- “Launch #18 and #19 in separate T3 worktree threads. Verify startup and stop.”
- “Launch a T3 worktree thread for each issue and coordinate #18 then #19 as a stack. Target the second PR at the first branch and verify both.”

Branch names, templates, CI triggers and review requirements come from the request and target repository. Specify any required model or effort in the host. A launch receipt establishes startup. Delivery requires checking the actual PR and its revision.

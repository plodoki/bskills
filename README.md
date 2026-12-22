# bskills

Six portable agent skills for GitHub issue work. Choose the skill by the outcome you want.

| I want to… | Start with | Endpoint |
| --- | --- | --- |
| Turn a failure report into an issue | [gh-bug-issue-create](skills/gh-bug-issue-create/SKILL.md) | Complete draft or verified filing |
| Tighten an existing issue before coding | [gh-issue-carmack-review](skills/gh-issue-carmack-review/SKILL.md) | Exact proposal or verified authorized edits |
| Review code and its evidence | [gh-branch-carmack-review](skills/gh-branch-carmack-review/SKILL.md) | Read-only verdict for a pinned comparison |
| Deliver one issue or a group in one PR | [implement-gh-issue](skills/implement-gh-issue/SKILL.md) | Same PR ready with review and required CI |
| Send groups to separate worktrees | [launch-gh-issue-tasks](skills/launch-gh-issue-tasks/SKILL.md) | Verified startup with an owner per group |
| Coordinate multiple PRs through delivery | [orchestrate-gh-issues](skills/orchestrate-gh-issues/SKILL.md) | Verified results in dependency order |

## Use the skills

Point a compatible agent at the [skills directory](skills/) or install the individual folders in its skill search path. Keep each `SKILL.md` with its `references/` subdirectory when present. If an existing skill has the same name, use a separate profile or project scope to try this version.

The two reviews and bug drafting can run independently. Install the branch review alongside implementation. The launcher needs implementation on the target host and a way to create and inspect visible sessions with isolated Git worktrees. For orchestration install all six together. The host supplies Git, authenticated GitHub access for live operations, reviewer isolation and any session or event tools. The skills supply instructions only.

## Example requests

- “Draft a bug for the duplicate record after retry. Include a way to reproduce it. Keep it unpublished.”
- “Review issue #18 and propose replacement acceptance criteria. Leave the issue unchanged.”
- “Review PR #32 against its actual target. Separate checks you ran from CI evidence.”
- “Implement #18 and #19 together in one PR. Leave it unmerged.”
- “Launch #18 and #19 in separate worktree sessions. Verify startup and stop.”
- “Coordinate #18 then #19 as a stack. Target the second PR at the first branch and verify both.”

Branch names, templates, CI triggers and review requirements come from the request and target repository. Specify any required model or effort in the host. A launch receipt establishes startup. Delivery requires checking the actual PR and its revision.

### Opening a PR

Invoked at the end of every other playbook.

Work from a git worktree off trunk, and keep unrelated work out of it. `delegate_task` children share it, so writers that must run in parallel each get their own branch and worktree through `t3_thread_launch` with a worktree `workspaceStrategy`. Rebase into small, landable commits. Run `/deslop` over the diff before commit.

Title: `type(scope): subject`, naming a real symbol when one carries the change. Body: a one-minute briefing under 40 lines with these `##` headings in order, dropping empty ones: `## Why`, `## What changed`, `## Scope`, `## Tradeoffs` (only rejected alternatives a reviewer would otherwise ask about), `## Blast Radius`, `## Verification`.

Stack follow-ups by base branch (`gh pr create --base <parent-branch>`). Open PRs ready with `gh pr create` without `--draft`, then call `link_pull_request` with the URL at once, for every layer. A subagent that opens a PR links it and reports the URL, and the parent links it too. Opening a PR does not start a babysit. Call `unwatch_pull_request` before you hand a PR back to the user.

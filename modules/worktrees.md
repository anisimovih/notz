# Agent worktrees — reference

Gated from root `AGENTS.md` → Agent Worktrees. Root names the project's worktrees and anything that makes them costly to rebuild (caches, gitignored assets, editor locks); this file holds the protocol every worktree user follows.

## Rules

- Feature work and its tests run in an assigned worktree under `.worktrees/`, never the main workspace: the main workspace holds the user's uncommitted edits, and a branch cannot be checked out twice.
- **Named worktrees are permanent.** Switch branches inside them (`git switch`, `git switch --detach`); never remove or recreate them, nor delete their gitignored caches.
- One agent, one worktree per task; never touch another agent's worktree.
- **Each worktree owns its gitignored caches and build state.** Never share, symlink or junction them between worktrees (two tools writing one cache corrupt it). Seed by copying, and only from a checkout no running tool is writing.
- Relocate with `git worktree move`, not remove and re-add: it keeps the caches.
- **Remote refs are shared by all worktrees:** a fetch anywhere moves `origin/main` under every branch. Compare or restore against the merge-base with the branch your PR targets (`git merge-base HEAD origin/<target>`, usually `main`), not the moving ref itself, or another agent's landed work leaks into your diff.

## Occupancy

- **The occupancy file is the handshake.** Read `.worktrees/OCCUPANCY` (from inside a worktree: `../OCCUPANCY`) before using a worktree; write `occupied <who> <branch> <why>` (`<who>` = this agent or chat) on start and `free` on finish, abort or hand-off. Gitignored, never committed.
- Missing file: recreate one `<name>:` line per worktree and treat unknown as occupied.
- `free` does not mean clean: ask before wiping uncommitted work.
- Rejected: git status, detached HEAD or branch name as occupancy — none says who holds it or why.

## Thread title

Only when the project opts in and the agent host lets the agent rename its own thread or chat (the project names the tool): the title mirrors occupancy: on `occupied`, prefix the title with `[<worktree>] `; a move replaces it; `free` or hand-off drops it. Otherwise: skip.

## Release

Remove the test outputs this task created, revert incidental tool rewrites of tracked files this task caused, `git switch --detach`, write `free`. Keep caches. Do not keep test evidence in the worktree; report it in the handoff.

## User tests a branch in the main workspace

Put main on it detached (`git fetch; git switch --detach origin/<branch>`) and refresh the same way after each push, so the branch stays free for the worktree that keeps committing to it. If the switch refuses because of the user's uncommitted edits, ask — never stash or discard them.

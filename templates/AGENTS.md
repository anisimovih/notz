<!-- notz:begin core @<sha> https://github.com/anisimovih/notz — synced, edit upstream -->
<!-- the contents of core/notz.md go here -->
<!-- notz:end -->

# <Project name>

<One or two lines: what this project is and where the main code lives.>

## Read First

<!-- Project-specific additions to the reading walk, as gates. Delete if none. -->
- New to the project: read `<path/to/domain overview>`.

## User Preferences

<!-- Durable user rules for this project, each tagged (user, YYYY-MM-DD). -->

## Cross-Model Review

<!-- Reviewer per agent provider, with effort. Machine-specific provider ids belong in local agent memory, not here. -->
- Claude agents → `<GPT/Codex model>` (`<effort>`); Codex agents → `<Claude model>` (`<effort>`).

## Branches and PRs

<!-- Only if modules/branches.md is installed. -->
- **Before creating a branch, or opening, rebuilding or landing a PR, read `AGENTS_NOTZ_BRANCHES.md`.**

## Agent Worktrees

<!-- Only if modules/worktrees.md is installed: name the worktrees and what makes them costly to rebuild. -->
- Worktrees: `<alpha>`, `<beta>` under `.worktrees/`.
- **Before using a worktree, read `AGENTS_NOTZ_WORKTREES.md`.**

## Verification

<!-- Existing checks only: build, test, lint commands. -->

## Backlog

<!-- Where the ordered backlog lives (issue, file, board), if any. -->

## Reference Files

<!-- One line per AGENTS_*.md this file gates. -->

## Child DOX Index

This project is not yet indexed. Scan the project, create child `AGENTS.md` files where a folder is a durable boundary with its own rules, and replace this message with one line per direct child.

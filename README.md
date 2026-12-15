# Notz

**Notz = [DOX](https://github.com/agent0ai/dox) + extensions.** An `AGENTS.md` framework for AI coding agents. DOX is docs; Notz is notes — what an agent cannot get from the code: intent, contracts, hazards, decisions and the alternatives they beat.

Notz keeps DOX's terms (DOX pass, Child DOX Index), so a repository already using DOX upgrades by adding the synced block — no heading renames.

This repo is my source of truth for it: the shared rules I install into every repository, plus opt-in modules and templates. Not a runtime dependency — each repository keeps a committed copy, pinned to a commit of this repo.

Based on [agent0ai/dox](https://github.com/agent0ai/dox) by Agent Zero (MIT), starting from commit `765ae4ac0` (2026-09-01). See [NOTICE](NOTICE).

## What it adds to DOX

- **Reading by activity:** lookups and reviews read less than edits; delegated-edit handoff.
- **What belongs in DOX:** a test for every line (and every code comment), a size signal, a "leave in code" list.
- **Decisions and specs:** durable decisions live in `AGENTS.md`; specs are lifted and deleted on landing; optional landed-specs index; rejected alternatives in one line.
- **Reference files** (`AGENTS_<TOPIC>.md`) behind explicit gates.
- **Fixes prevent their repeat**, `(user, date)` tags for user rules, stricter closeout.
- **Cross-model review:** plans, questions and "verified" claims go past a model from another provider first; projects name the models.
- **Synced block:** the framework lives between `notz:begin` / `notz:end` markers in the root `AGENTS.md`, so any agent always loads it and an update replaces it wholesale.
- **Modules and sync:** opt-in rule sets and an agent procedure to init, update and upstream.

## Layout

| Path | What |
|---|---|
| `core/notz.md` | The framework. Synced into root `AGENTS.md` between markers. |
| `modules/branches.md` | Branch and PR shapes: squash default, stacks, feature base branches. → `AGENTS_NOTZ_BRANCHES.md` |
| `modules/worktrees.md` | Permanent agent worktrees, occupancy handshake, thread titles. → `AGENTS_NOTZ_WORKTREES.md` |
| `templates/` | Root `AGENTS.md` project section, `CLAUDE.md` pointer, child `AGENTS.md` shape. |
| `config/` | `.editorconfig` and `.gitattributes` for LF line endings. |
| `SYNC.md` | What an agent does to init, update or upstream. |

## Use

Tell the agent in the target repository:

- `Init Notz from https://github.com/anisimovih/notz` — installs core, asks which modules.
- `Update Notz from https://github.com/anisimovih/notz` — replaces synced parts with the latest commit and checks the project section against them.
- `Upstream this rule to Notz` — moves a generic rule from a project into this repo, then updates.

The agent follows [SYNC.md](SYNC.md). Works with any agent that reads `AGENTS.md` (Codex, Claude Code via the `CLAUDE.md` pointer, Cursor, OpenCode, …) and any language.

## License

MIT — see [LICENSE](LICENSE). DOX notice in [NOTICE](NOTICE).

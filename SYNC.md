# Installing and updating Notz — agent instructions

Follow this when the user asks to **init**, **update** or **upstream** Notz for a repository. Source: `https://github.com/anisimovih/notz`.

## Fetching

- Pin one commit for the whole run: the full 40-character sha from `git ls-remote https://github.com/anisimovih/notz HEAD`. Markers store the full sha.
- Download each file at that sha to a temporary file and check the exit code: `curl -fsSL -o <tmp> https://raw.githubusercontent.com/anisimovih/notz/<sha>/<path>` (`curl.exe` in Windows PowerShell). Fetch everything you need before writing anything in the repo.
- **Encoding:** synced text is UTF-8 without BOM, LF endings, one final newline. Write it with a tool that keeps bytes as they are; never PowerShell `>` / `Set-Content` / `Out-File` defaults, which change encoding.
- **Comparing:** normalize CRLF to LF on both sides first; a checkout's line-ending conversion is not a local edit.

## What gets installed

| Source | Target in the repo | Owner |
|---|---|---|
| `core/notz.md` | root `AGENTS.md`, between `<!-- notz:begin core @<sha> https://github.com/anisimovih/notz — synced, edit upstream -->` and `<!-- notz:end -->`, each marker on its own line | synced |
| `modules/<topic>.md` | root `AGENTS_NOTZ_<TOPIC>.md` (the prefix is reserved for synced modules), first line `<!-- notz:module <topic> @<sha> https://github.com/anisimovih/notz — synced, edit upstream -->` | synced |
| `LICENSE` + `NOTICE` | root `LICENSE-NOTZ`, next to the `AGENTS.md` it covers: both texts, one after the other. Always installed — MIT asks for the notices in all copies, private ones included. Never touches the project's own licence | synced |
| `templates/AGENTS.md` (below `notz:end`) | root `AGENTS.md` project section | project, written once |
| `templates/CLAUDE.md` | root `CLAUDE.md` | project, written once |
| `templates/child-AGENTS.md` | shape for new child `AGENTS.md` files | project |
| `config/*` | repo root, merged into existing files | project, offered once |

Modules are opt-in. A synced payload is the file's text exactly: for core, every line between the two markers; for a module, every line after its header.

## Init

1. Stop if the repo already has any `notz:` marker: run Update instead. **Preflight every destination:** an existing `AGENTS_NOTZ_*.md` without a valid header, or a `LICENSE-NOTZ` that is not exactly `LICENSE` + `NOTICE`, is a collision — stop until the user decides what happens to it.
2. Ask which modules to install (`branches`, `worktrees`) and whether to merge `config/` files.
3. **Plan the migration, show it, and get approval before writing.** For an existing root `AGENTS.md` and every existing file a module would replace (e.g. an `AGENTS_BRANCHES.md` covering the same topic): list the lines the core or module already covers (to delete) and the project-specific lines that must survive, and where each goes — the root project section, or a project-owned reference file (an existing one can stay, shrunk to its project lines) with its own gate. Nothing project-specific may be lost.
4. Write: core block at the top of root `AGENTS.md` (or `templates/AGENTS.md` with the block filled in, if there was none); existing content below `notz:end` minus the approved deletions; modules; `LICENSE-NOTZ`. If the project keeps a credits file (`CREDITS.md`, `THIRD_PARTY_NOTICES.md` or similar), add one entry: agent docs (root `AGENTS.md` core block, `AGENTS_NOTZ_*.md`) — Notz, extended from DOX by Agent Zero, MIT, see `LICENSE-NOTZ`.
5. In the project section, add a gate line for each module and project reference file and list them under Reference Files; delete template sections and placeholders for modules not installed.
6. Write `CLAUDE.md` if missing; if present, make sure it points at root `AGENTS.md`.
7. Build the Child DOX Index as the template's placeholder says, unless the user scopes init to the root only.
8. Report the pinned sha, installed modules, every file written and every line moved or deleted.

## Update

1. **Validate markers:** exactly one `notz:begin core` and one `notz:end` in root `AGENTS.md`, in that order; a valid header on every `AGENTS_NOTZ_*.md`; all naming the same sha. Anything else: stop and report.
2. Pin the new sha and fetch every payload at both the installed and the new sha.
3. **Detect local edits,** even if upstream has not moved: compare each repo copy with its payload at the installed sha. A missing `LICENSE-NOTZ` is not a local edit (step 5 adds it); a modified one is. A difference is a local edit: stop and show the diff, unless the copy equals the new payload (an upstreamed change, see Upstream). New sha same as installed, no local edits, and `LICENSE-NOTZ` plus any credits entry present: report "up to date" and stop.
4. Show the user the upstream changes since the installed sha (`gh api repos/anisimovih/notz/compare/<old>...<new>`, or the commit list on GitHub), summarised per file.
5. Replace the core block, each installed module and `LICENSE-NOTZ` wholesale; add `LICENSE-NOTZ` or the credits entry from Init if missing; update the sha in every marker. Never merge line by line. Re-read the result and check each payload equals upstream byte for byte (after LF normalization).
6. Check the project section, project reference files and child docs against the new core: remove text that now duplicates it and flag anything that contradicts it.
7. Report the old and new sha, files changed and contradictions found.

## Upstream

A rule change found in a project that belongs to the shared framework:

1. Make the change in the `anisimovih/notz` repo (branch and PR, or direct commit if the user says so), in generic wording — no project names, paths, issue numbers or dates other than `(user, …)` tags the user wants kept.
2. After it lands, run Update in the project. If the project's synced copy was already edited, Update step 3 accepts it only when it equals the new upstream payload; otherwise reconcile the difference with the user first.

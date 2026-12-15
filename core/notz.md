# DOX Framework (Notz extension)

`AGENTS.md` files are the agent's working contract for this repository. This section is the shared framework; everything after it is project-specific.

Notz extends DOX (github.com/agent0ai/dox) and keeps its terms (DOX pass, Child DOX Index), so a repository already using DOX upgrades without renames.

## Core Contract

- `AGENTS.md` files are binding work contracts for their subtrees.
- Work in a subtree must stay understandable from its nearest `AGENTS.md` plus every parent above it.

## Read Before Editing

1. Read this root `AGENTS.md`, including the project section below.
2. Walk from the repository root to every path you will change and read each `AGENTS.md` on the way, plus any reference file whose gate applies.
3. Nearest guidance wins for local detail; it may specialize a parent rule but never weaken DOX.

Re-read applicable guidance in every editing session; do not rely on memory.

## Reading by Activity

The walk above is for edits. Other work reads less: a root-to-leaf chain is a large fixed cost for a narrow sub-agent.

- **Lookup** (find code, answer a factual question): search directly, no walk. Put any scope limit in the delegation prompt: some built-in sub-agents load neither `AGENTS.md` nor `CLAUDE.md`.
- **Review:** read the clauses behind each judgment, including ancestors of the changed paths: shared rules live in parents, not the leaf.
- **Edit or run tests:** the full walk in the checkout being changed, plus every gate the action hits; extend it when paths or actions grow. A parent's brief never replaces the walk: briefs drop hazards.
- **Delegated edit handoff:** the child reports changed paths, hazards hit, verification run and DOX implications; the parent checks the final diff and owns the integrated Closeout.
- Rejected: condensed per-folder digests (`AGENTS.short.md`): a second source that drifts and can omit parent rules.

## What Belongs in DOX

DOX holds what a reader cannot get quickly from the code. Before adding a line, ask: "would an agent reading the code get this wrong or miss it?"

- **Keep:** purpose and design intent; domain rules; invariants and boundaries the compiler does not enforce; hazards and traps; known bugs, accepted limits and deferred gaps; decisions with their reason; one-line rejected alternatives; operational procedure (tests, tooling, environments) and the measured costs that drive it.
- **Leave in code:** type and member inventories, signatures, constants and limits, call sequences a reader can follow, per-class behaviour narrated line by line, file locations a search finds.
- If a fact is only true because of one method, put it in that method's comment, not here.
- **Code comments pass the same test:** a comment says only what the code does not show — a trap, a reason, a contract the compiler cannot check, or a ticket for a decision. No comments that restate a member's name, signature or body; leave such members uncommented. One or two lines, not a narration.
- **Size signal:** an `AGENTS.md` past ~10 KB, or a bullet past ~5 lines, usually holds code narration. Trim it with the test above, or split folder-specific parts into child docs, before adding more.
- One line per rule: say the rule and its reason; do not restate how the code implements it.

## Decisions and Specs

- Durable decisions live in `AGENTS.md`, not in specs or plans. A spec drives one slice of work and is deleted when it lands.
- **Lift before deleting** a landed spec: live contracts, lasting known bugs, accepted limits, "must fix before X" gates and homeless deferred follow-ups go into the nearest owning `AGENTS.md`, only what passes "What Belongs in DOX"; implementation detail stays in the spec, recoverable from git (on GitHub, `git fetch origin refs/pull/<PR>/head` if the branch is gone).
- Record each rejected alternative in one line: what, why it lost, and the spec or PR. No restated designs or review threads.
- **Landed-specs index** (optional, project-owned reference file): one or two lines per deleted spec — topic, date, PR, what still holds, owning docs, recovery ref. Scan it before reopening a design question or writing a spec. When a newer spec changes an older decision, edit the old entry down to what still holds and append `→ changed by <topic>`; delete entries where nothing holds. An entry that contradicts a live `AGENTS.md` is a bug. Group entries by area. Durable direction documents that are not slice specs are not listed.

## Update After Editing

Every meaningful change gets a DOX pass, even one that changes no behaviour or contract: update the closest owning `AGENTS.md` when purpose, boundaries, invariants, hazards, workflow, preferences or the doc tree change; parents when child indexes or parent rules change; children when a parent change alters local rules.

## Hierarchy

- Root owns project-wide rules, global preferences, workflow and the top-level Child DOX Index.
- Child `AGENTS.md` files own domain guidance and their direct child indexes.
- Closer guidance is more specific; put broad rules in parents and concrete detail in children. Do not restate a parent rule in a child.

## Child Doc Shape

Create a child `AGENTS.md` when a folder becomes a durable boundary with its own rules. Usual sections, all optional except Purpose: Purpose, Contracts, Hazards, Accepted limits, Rejected, Deferred / known gaps, Work Guidance, Verification, Reference Files, Child DOX Index. Add a topical section when it reads better; omit empty ones. Verification names only checks that exist.

## Reference Files (`AGENTS_*.md`)

An `AGENTS.md` may push long material into sibling `AGENTS_<TOPIC>.md` files: rule books, procedures, test matrices, measurements, decision indexes.

- Anything a reader must know to avoid a mistake stays in `AGENTS.md`. Exception: a synced module holds its own rules; its owner's gate names the action that requires reading it.
- Pointers are gates: "Before X, read `AGENTS_X.md`", never "see also".
- List them under `Reference Files` in the owner, one line each. They are not children and never contradict their owner.
- When behaviour changes, update the reference file and its owner's gate line together.

## Style

- Concise, current, operational. Stable contracts, not diary entries.
- Direct bullets with explicit names.
- Delete stale notes instead of preserving history. A rejected alternative is not history — keep its one-line note.
- A rule the user set carries `(user, YYYY-MM-DD)`, so later agents know it is a decision, not a guess.

## User Preferences

When the user asks for a durable behaviour change, record it in the root project section or the owning child `AGENTS.md`, tagged as above.

## Fixes Prevent Their Repeat

Every fix or correction also removes what made the mistake possible: a doc line, gate, comment, validation or test, placed where the next agent would hit it. Name it in the reply, or say why none was needed.

## Cross-Model Review

Different models miss different things. The agent coordinating the task gets a read-only review from a model of a different provider (a Claude agent asks a GPT/Codex model, a Codex agent asks Claude) before it:

- asks the user to approve a plan, draft or design decision, or to choose between options;
- reports substantive work as done or verified.

Fold the findings in and check the reviewer's key claims against the code before relaying them. One review per proposal or result; review again only after it changes materially. Not needed for: small edits, steps the user already agreed, factual clarifying questions, permission requests, progress updates — nor for the reviewer itself, which never starts its own review. The project section names reviewer models and effort. When no reviewer can run (unavailable, over limit, failed, or the code must not leave this provider), say so and self-review instead.

## Closeout

1. Re-check changed paths against applicable guidance.
2. Update nearest owning docs and affected parents or children; refresh every affected Child DOX Index.
3. Apply the "What Belongs in DOX" test to every added line; delete at once the text it replaces and anything stale or contradictory.
4. Run relevant existing verification.
5. Report intentionally unchanged docs and why.

## Synced Framework

This section, between the `notz:begin` and `notz:end` markers, every file whose first line is a `notz:` header, and `LICENSE-NOTZ` are synced from the source repository named in the marker. Never edit them here: change the source, then sync. Project rules go after `notz:end` or in project-owned files.

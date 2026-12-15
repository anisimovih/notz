# Branches and PRs — reference

Gated from root `AGENTS.md` → Branches and PRs, which holds only project specifics (a different default branch, merge settings, backlog location). `main` below means the project's default branch.

## Base rule

- Every branch starts from `main` and every PR targets it; default squash merge (one PR = one commit on `main`).

## Shapes

- **Default: one feature = one branch = one PR = one squash commit on `main`.** Its spec or plan is a commit on that branch (the draft PR can open with it for review), never a PR of its own. Rejected: a spec PR plus stacked implementation PRs — it lands a spec-only commit that records nothing lasting (specs are deleted once they land).
- **Stacks are the exception, for gigantic tasks only:** a feature too big to review or test as one PR, and only after the user agrees to the split. Every step must be a significant sub-feature that works on its own; specs, plans, docs and fixes fold into the step they belong to. Before landing more than one PR in a row, show the user the commits `main` will get.
- No long-lived integration branches that collect unrelated features, fixes and docs. Rejected: one branch per milestone that lanes merge into — it grows past review and has to be rebuilt as a curated stack.
- **Stack merge (merge commit, no squash) only for big multi-step features**, rebuilt as a curated stack of 3–6 commits, one per coherent step. Fold fix, review-fix, plan and doc commits into the step they belong to; never stack "fix …" commits on top of their own feature.
- **Feature base branch** for a stack-merge feature too big for one PR. The umbrella PR stays draft against `main`; each step branches from the base, opens its PR against the base and is squash-merged into it after its own review and test. Rules: one feature only (unrelated fixes and lanes still go to `main`); merge `main` into the base before each step branches and before landing; the umbrella PR body lists the steps and the remaining scope. At landing it is rebuilt into the curated stack like any stack merge. Rejected: landing each step on `main` as it finishes — the transition should reach `main` in one piece.
- **Late fixes after manual testing** go on one finalization branch off the feature; squash them into a single fix commit (subject per project, e.g. `fix(<scope>): play-test fixes`) at the top of the stack before it lands.
- **Dependent work:** part of the same feature goes on the same branch. A separate feature waits for its base to land; only when it cannot wait, branch from the base and open the PR against its branch (stacked PR), retargeted to `main` once the base lands. Never merge one feature into another to unblock it.
- **Split off what is not the feature:** work it doesn't need to land (a new lane, an unrelated fix) gets its own branch and backlog entry. This splits by topic, never one feature into a chain of PRs.
- **Keep docs current with `main`:** before opening a PR, merge or rebase `main` and resolve `AGENTS.md` conflicts in `main`'s style; whoever lands second resolves them.

## Finalizing a large feature

Run the docs pass per top-level docs subtree it touched, one fresh sub-agent each (no sub-agents: one subtree at a time, re-reading only that chain), given only root `AGENTS.md`, that subtree's `AGENTS.md` chain, and the specs or plans to lift from; each edits only its subtree and does not commit. The orchestrator then deletes the specs and plans, updates the landed-specs index if the project keeps one, files remaining follow-ups in the backlog, commits, and has one reviewer check the whole doc diff.

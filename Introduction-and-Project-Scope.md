# Introduction & Project Scope

`writ` is a **Rust safety core for coding-agent fleets**: isolated git worktrees, `git`/`gh` mutation allowlists, path sandboxing, process containment, and **no runtime merge path at all**.

Workers run in one worktree each. The portable [`SKILL.md`](SKILL) tells an agent host how to spawn them. The installed companion `babysit-pr` skill can watch a pull request until it is merge-ready. **A human still merges** — `writ` exposes no merge path, auto-merge, or merge queue.

> [!IMPORTANT]
> This repository is **mid-pivot**. It is becoming `writ` — the enforcement and admission-control layer for agent fleets. The crate rename and the GitHub repository rename have both landed under milestone M2. See [#1](https://github.com/rmems/writ/issues/1) for the product epic and [#124](https://github.com/rmems/writ/issues/124) for the current phase (hook enforcement).

## What writ is

- **Admission control for writes.** `writ` does not assign work. It **admits writes**: worktree isolation with exact-base identity, allowlisted `git`/`gh` mutations, path sandboxing, and supervised process execution.
- **One binary, two layers.** `writ` (CLI) parses arguments and maps policy failures to exit code 2; `writ-core` is the reusable library and hard enforcement boundary. Git is always invoked as a subprocess — never libgit2.
- **A portable skill, not a runtime.** `SKILL.md` is platform-neutral procedure for agent hosts (Claude Code agent teams, `/batch`, Cursor, Codex). It is guidance, not a security boundary.

## What writ is not

- **Not an orchestrator.** Scaffold-era hive verbs (`discover`, `add`, `check`, `check-all`, `list`) were removed with the Python layer. The operator flow is: isolate a worktree with `writ worktree create`, implement in that tree, open a PR, optionally hand it to `babysit-pr`, and leave the merge to a human.
- **Not unbypassable (yet).** Until the M1 hook dispatcher is registered in every flow, enforcement applies only to commands routed through `writ` deliberately. It is **opt-in, not unbypassable**. Phase 1 of the hook dispatcher is in the tree: `writ hook` admits `PreToolUse` (Bash `git`/`gh` only), `WorktreeCreate`, and `WorktreeRemove`; `writ install` writes the hook block into Claude Code settings.
- **Not a merge tool.** The runtime rejects `git merge`, `gh pr merge`, auto-merge, and merge-queue operations. A primary interactive agent may perform one human-authorized merge only through the host connector, under the [protocol](Absolute-Safety-Guardrails#human-authorized-one-shot-merge-protocol) in `AGENTS.md`.

## The problem it addresses

Coordination is commoditized — Claude Code agent teams, `/batch`, and Cursor all decompose work and hand each agent an isolated worktree. What none of them enforce is **safe concurrent writing**: measured on 33,596 agent pull requests across 2,807 repositories, 41.7% had cross-agent textual conflicts and 84.4% of conflicts were in source code, largely structural — agents disagreeing about whether a file should exist at all ([arXiv:2607.04697](https://arxiv.org/abs/2607.04697)). `writ` fills that gap: it does not assign work, it admits writes.

## Repository structure

```text
.
├── AGENTS.md        # Authoritative contribution, autonomy, and safety contract
├── REVIEW.md        # PR lifecycle and review checklist
├── SKILL.md         # Portable agent procedure (guidance, not a security boundary)
├── CLAUDE.md        # Claude-specific notes
├── crates/
│   ├── writ/        # Rust CLI adapter
│   └── writ-core/   # Safety core library (Rust) — the hard boundary
├── docs/
│   ├── adr/         # Architecture decisions (ADR 0001: Rust-only v1)
│   ├── workflows/   # Safe Issue → Verified Commit / Verified Commit → PR
│   ├── install.md   # Skill install narrative
│   └── status-schema.md
├── scripts/         # install-skill.sh
└── .github/workflows/  # rust.yml, security.yml, actionlint.yml, release.yml
```

## Non-negotiable safety invariants

- **Never merge autonomously.** Only a primary interactive agent may execute a one-shot merge, and only after a human explicitly approves that exact PR through the authorization protocol.
- **Never enable auto-merge or a merge queue.**
- **Never use bare `git push --force`/`-f`.** Only `--force-with-lease`, and only for rebasing your own branch.
- **Never edit outside** a job's assigned worktree or branch.
- **Process stacked PRs** from the bottom of the stack upward.

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for writ v0.2.0 (main @ `a3d0d57`)*

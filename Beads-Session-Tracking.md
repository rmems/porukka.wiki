# Beads Session Tracking (Retired)

> [!WARNING]
> **Retired.** `AGENTS.md` @ `ce57005` states: the repository has no Beads integration, and no tracker installation, claim, migration, or sync is required. The Beads rules were dropped from the contribution contract in #215 ("docs: remove mandatory tracker and checkpoint bureaucracy") and #221 ("refactor: remove redundant collaboration policy gates"). `REVIEW.md` likewise says no Beads record is required. Use the request or existing task you were given (Linear optional, #205). The text below is kept only as history.

## Historical content (pre-#215)

This project uses **bd (beads)** for issue tracking as lightweight canonical state. Issues live in a local Dolt DB; sync uses `refs/dolt/data` on the git remote; `.beads/issues.jsonl` is a passive export. See https://github.com/gastownhall/beads/blob/main/docs/SYNC_CONCEPTS.md for details and anti-patterns.

### Quick reference

```bash
bd ready              # Find available work
bd show <id>          # View issue details
bd update <id> --claim  # Claim work
bd close <id>         # Complete work
```

### Rules

- Use `bd` as the lightweight canonical task state: one task per cohesive tranche, claimed before code. Do not substitute TodoWrite, TaskCreate, or markdown TODO lists.
- Run `bd prime` for command reference when needed. Acceptance text, Linear sync, GitHub child issues, project metadata, and audit reports may follow implementation but must be complete by PR handoff.
- Use `bd remember` for persistent knowledge — do NOT use MEMORY.md files.

### Session completion

For authorized implementation, complete the cohesive tranche: run focused gates during work and the complete native gate suite once on the exact HEAD before push; commit, push, and create or update the PR for handoff. Record remaining follow-up in Beads and complete required tracking and metadata by PR handoff. A specific user instruction that withholds a push or PR action controls that action. Merge is always a separate, explicitly authorized operation.

Beads tracks session claims, dependencies, and completion locally; it is not a replacement for GitHub product issues.

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `ce57005`*

# Agent Attribution Logging

Git's primary `author` field, a `Co-authored-by` trailer, and the custom `Agent` trailer record different facts (per `AGENTS.md` attribution semantics):

- The primary Git **author** identifies the person or identity responsible for the commit in Git history.
- **`Co-authored-by`** credits an additional contributor; it does not replace or prove the primary author.
- **`Agent`** identifies the coding agent that produced the commit. Every Codex-authored commit must include the exact trailers `Agent: Codex` and `Co-authored-by: Codex <noreply@openai.com>`.

## Rules

- **Post review replies only after pushing**, and include the pushed SHA plus agent attribution.
- **Preserve commit attribution:** never rewrite a Cursor-authored or Cursor-co-authored commit merely to change attribution; add a new correctly attributed commit instead.
- **Never claim you merged a PR.** A worker or companion-skill monitoring agent must not claim it merged the PR. A primary interactive agent may claim a merge only after it performed and verified the authorized one-shot operation. If another actor merged the PR, report that without taking credit.
- Audit attribution only on commits actually introduced by the submitted pull-request head: commits reachable from the PR head and not reachable from its base. Exclude synthetic review-merge or checkout commits and commits created only as test fixtures.

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for writ v0.2.0 (main @ `a3d0d57`)*

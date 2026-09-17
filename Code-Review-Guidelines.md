# Code Review Guidelines

Use [`REVIEW.md`](REVIEW) for the shared checklist — it is mirrored as a [wiki page](REVIEW) and is authoritative. Summary of what reviewers verify:

## Hard enforcement layer

- Runtime merge prohibition (git merge, gh pr merge, auto-merge, merge queue).
- Interactive merge authorization/preflight for the primary agent's one-shot merge path.
- Force-push parsing: bare `--force`/`-f` rejected, combined clusters, `+` refspecs, `--mirror`.
- Expected-branch checks and path traversal defenses, including the object-ID smuggling defense (unit-tested, #153).
- JSON compatibility and cross-platform path handling.

## Soft policy layer

- Skill prompts preserve the safety invariants (never merge, force-with-lease only, assigned worktrees).
- Attribution semantics: primary Git author vs `Co-authored-by` vs `Agent` trailer.
- Worker isolation: one writable worker per assigned worktree and branch; no cross-boundary edits.
- Review replies only after pushing, with SHA plus agent attribution.

## Gates

Every PR must pass the canonical gates (external analyzers are advisory until reproduced):

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

See [Rust Testing Gates](Rust-Testing-Gates) and [REVIEW](REVIEW) for the full checklist.

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for writ v0.2.0 (main @ `a3d0d57`)*

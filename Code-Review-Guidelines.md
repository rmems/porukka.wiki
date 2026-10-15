# Code Review Guidelines

[`REVIEW.md`](REVIEW) is the authoritative review guide (mirrored as a wiki page). Summary as of `ce57005`:

## Lifecycle

Authorized task → suitable checkout → focused checks → checkpoint or PR → independent review and relevant validation → truthful readiness report → authorized merge on GitHub. Checkpoints may publish with honest focused-test status; readiness needs review and validation. GitHub owns merge rules — missing protection is an operator gap to report, not a reason to build a second merge-permission system. Stacks: review and fix the bottom PR first.

## Scope and traceability

- The PR identifies the task already in hand (Linear id, GitHub issue, or the PR itself). No issue twin, child issue, or Beads record is required.
- Generated replies identify the agent; review-fix replies carry the pushed SHA; coordination and no-change replies never invent one.
- Attribution is audited only on commits in the submitted range: Git author = primary author, `Co-authored-by` = additional contributor, `Agent` = coding agent. Codex-authored commits carry exact `Agent: Codex` and `Co-authored-by: Codex <noreply@openai.com>` trailers.

## Safety checks

- GitHub stays the remote permission and merge authority; runtime admission is not operator authorization.
- Local integration and conflict recovery work; dirty-WIP integration and destructive checkout changes stay protected.
- Only `--force-with-lease`; mutating operations verify the expected branch.
- Harness-owned checkouts work at their chosen paths; legacy managed-create path checks stay confined to the deprecated commands.
- Owner allowlist is configuration-only, with no hard-coded org defaults. No credentials in logs.

## Rust review notes

- Policy enforced in `writ-core`, not only in clap; explicit allowlists and argv vectors, never shell strings.
- Remote `gh` operations need explicit repository targeting but no local branch prerequisite.
- Branch verification immediately before mutation.
- Lease-store writes go through SQLite; `watched.json` stays read-only — do not add a writer.
- `supervisor.rs` changes need timeout, idle, reaping, and recovery-policy tests.
- Stable public error codes; no unsafe Rust without a reviewed design.

## Behavior and compatibility

JSON envelope on stdout, policy rejections exit 2, cross-platform paths, focused and negative tests, docs matching the command surface, and CI handling per [CI Classification Taxonomy](CI-Classification-Taxonomy).

## Gates

Before a readiness claim:

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

See [Rust Testing Gates](Rust-Testing-Gates).

## Review outcome

Merge-ready (required CI green, no conflicts, change requests cleared, threads resolved) is advisory and does not authorize a merge.

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `ce57005`*

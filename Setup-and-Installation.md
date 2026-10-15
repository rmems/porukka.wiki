# Setup and Installation

Two pieces: the **binary** (coordination and process helpers) and the **skill** (optional portable agent guidance). Ordinary contribution to a repository does not require installing either helper (`README.md` @ `ce57005`).

## Prerequisites

- [Git](https://git-scm.com/)
- [GitHub CLI](https://cli.github.com/) authenticated (`gh auth status`)
- Stable Rust from [rustup](https://rustup.rs/). The workspace MSRV is Rust **1.97.1** (pinned in `rust-toolchain.toml`)
- An agent host that loads skills from `~/.agents/skills` (or another skill root — see [Other agent hosts](#other-agent-hosts))

## Binary

```bash
git clone https://github.com/rmems/writ.git "$HOME/src/writ"
cd "$HOME/src/writ"
cargo build --workspace
cargo install --path crates/writ
writ --help
```

Override the binary later with `WRIT_BIN` if it is not on `PATH`.

> [!NOTE]
> There is no crates.io install path — and the crate name `writ` is **already taken on
> crates.io by an unrelated project** ([wilfreddenton/writ](https://github.com/wilfreddenton/writ),
> a markdown editor, at v0.18.1 as of 2026-07-08). Install is from a source clone only.
> GitHub releases v0.1.0 and v0.2.0 exist but shipped no binary assets (the release
> workflow was fixed in #151 after both tags); the first tag cut after #151 will carry
> binaries. See [Binary Releases](Binary-Releases).

## Skill (symlink, preferred)

Agents load [`SKILL.md`](SKILL) from a skill root. Symlink the clone so edits stay in one tree:

```bash
mkdir -p "$HOME/.agents/skills"
ln -s "$HOME/src/writ" "$HOME/.agents/skills/writ"
```

Copy is the fallback when a symlink is awkward (some Windows setups):

```bash
mkdir -p "$HOME/.agents/skills"
cp -R "$HOME/src/writ" "$HOME/.agents/skills/writ"
```

A copied tree will drift from upstream; prefer the symlink when you can. See [Skill Install (clone & symlink)](Skill-Install) for the scripted installer (`scripts/install-skill.sh`), the full root table, uninstall, verification, and WSL notes.

Older docs used `~/.agents/skills/worktrees-hives`. Use `writ` as the skill directory name now.

## Verify

```bash
ls "$HOME/.agents/skills/writ/SKILL.md"
writ --help
```

Then confirm the agent host lists a `writ` skill (the exact UI depends on the host: skill list, `/skills`, or equivalent). If the file is present but the host does not show the skill, the host is not reading `~/.agents/skills`.

## Other agent hosts

Skill directories are not standardized. Common roots include `~/.agents/skills`, `~/.claude/skills`, and a project-local skills folder. Cursor, Cline, Codex, and Claude Code each resolve skills differently. This page documents the `~/.agents/skills/writ` primary path only. Point a copy or symlink of this repository at whichever root your host actually scans. A full install matrix is out of scope here ([RM-18](https://linear.app/rpd-34/issue/RM-18)).

## Optional: shared lease store and hooks

- `writ worktree register` in each harness-created checkout joins the same-host lease store (default `{user_data}/writ/leases.db`, override `WRIT_LEASE_PATH`) — see [Lease Store and Crash Recovery](Lease-Store-and-Crash-Recovery).
- Set `WRIT_ALLOWED_OWNERS` (or pass `--allowed-owners`) before using `gh-safe`, `coord`, or `watchlist check`; an empty list denies — see [Allowlist & Configuration](Allowlist-and-Configuration).
- `writ install` registers Claude Code hooks opt-in — see [Hook Dispatcher (Phase 1)](Hook-Dispatcher-Phase-1).

## Contributor quality gates

Run before a readiness claim (checkpoints may report focused checks instead):

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `ce57005`*

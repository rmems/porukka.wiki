# Skill Install (clone & symlink)

Operators place the portable `writ` skill on agent skill roots with one clone plus symlinks (RM-18, #181). No skills-CLI publishing is required for local use.

## Preferred: symlink

```bash
git clone https://github.com/rmems/writ.git "$HOME/src/writ"
mkdir -p "$HOME/.agents/skills"
ln -s "$HOME/src/writ" "$HOME/.agents/skills/writ"
```

Symlinking the clone (not copying) keeps edits in one tree — a copied tree drifts from upstream.

## Scripted: `scripts/install-skill.sh`

The installer is idempotent: it creates parent directories, links the skill **directory** (not a bare file), and refuses to clobber a non-symlink without `--force`.

```bash
git clone https://github.com/rmems/writ.git "$HOME/src/writ"
"$HOME/src/writ/scripts/install-skill.sh"
test -f "$HOME/.agents/skills/writ/SKILL.md" && echo OK
```

`./scripts/install-skill.sh --root all` also links Grok, Cline, Claude Code, and Cursor roots. Full root table, uninstall, verification, and WSL notes live in `docs/install.md`.

## Fallback: copy

Only when a symlink is awkward (some Windows setups):

```bash
mkdir -p "$HOME/.agents/skills"
cp -R "$HOME/src/writ" "$HOME/.agents/skills/writ"
```

## Verify

```bash
ls "$HOME/.agents/skills/writ/SKILL.md"
```

Then confirm the agent host lists a `writ` skill (skill list, `/skills`, or equivalent). If the file is present but the host does not show the skill, the host is not reading `~/.agents/skills`. Restart the agent (or start a new session) and list skills, or run `/skills writ`.

## Distinguish from `writ install`

This is **not** `writ install`. This page installs the *skill* (`SKILL.md` procedure) onto an agent host's skill root. `writ install` registers the *hook block* into Claude Code settings — see [Hook Dispatcher (Phase 1)](Hook-Dispatcher-Phase-1).

Older docs used `~/.agents/skills/worktrees-hives`. Use `writ` as the skill directory name now.

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for writ v0.2.0 (main @ `a3d0d57`)*

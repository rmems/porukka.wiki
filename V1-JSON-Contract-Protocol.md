# V1 JSON Contract Protocol

Versioned JSON envelopes are the machine boundary of the `writ` CLI (`crates/writ-core/src/contract.rs`). With `--json` (a global flag, before or after the subcommand), stdout carries one compact envelope; diagnostics go to stderr.

## Envelope

```json
{"ok":true,"schema_version":1,"command":"cli.bootstrap","data":{},"error":null}
```

| Field | Type | Meaning |
|---|---|---|
| `ok` | boolean | `true` on success |
| `schema_version` | integer | Envelope version for **this** command (see below) |
| `command` | string | Machine-readable identifier, e.g. `cli.status`, `worktree.register`, `coord.announce` |
| `data` | object | Command payload |
| `error` | object \| null | `{code, message}` on failure; `null` on success |

## Versions in use

| Constant | Value | Applies to |
|---|---|---|
| `SCHEMA_VERSION` (`contract.rs`) | 1 | Generic envelope for most commands |
| `STATUS_SCHEMA_VERSION` (`status.rs`) | **2** | `cli.status` / `cli.jobs` success **and** failure (fixed to v2 in #211) |
| `EXACT_BASE_SCHEMA_VERSION` (`contract.rs`) | 2 | Deprecated `worktree create` when `--schema-version 2` is selected; the default v1 request returns an upgrade error naming v2 |

Callers must read both `command` and `schema_version`; one global version does not describe every payload. Additive fields are compatible within a version; removals or semantic renames require a bump. Consumers should ignore unknown fields.

## Envelope command names

| Command | `command` |
|---|---|
| no subcommand | `cli.bootstrap` |
| `status` / `jobs` | `cli.status` / `cli.jobs` |
| `ci classify` | `ci.classify` |
| `git-safe` / `gh-safe` | `git.safe` / `gh.safe` |
| `supervisor run` | `supervisor.run` |
| `worktree register\|unregister\|inspect\|list\|create\|remove\|prune` | `worktree.<verb>` |
| `lease inspect\|reconcile` | `lease.inspect` / `lease.reconcile` |
| `coord announce\|show\|list\|inbox\|send\|ack\|pause\|handoff` | `coord.<verb>` |
| `watchlist list\|check\|check-all\|add\|remove` | `cli.watchlist.list` / `.check` / `.check_all` / `.add` / `.remove` |
| `attribution format` | `attribution.format` |
| `install` | `cli.install` |
| `hook` | none — hook protocol uses exit codes even under `--json` |

## Exceptions (no envelope)

- **Policy violations** from `git-safe` / `gh-safe` validation print `writ: policy violation [CODE]: message` to stderr and exit **2**. Parse the bracketed `PolicyCode`, not the prose.
- `install` failures print to stderr only.
- `hook` never emits an envelope.
- Clap syntax/help errors occur before dispatch.

For status, worktree, lease, coord, attribution, and watchlist commands, dispatch errors under `--json` emit a failure envelope on stdout plus a stderr diagnostic. Status failures use `STATE_LOAD_FAILED` in a v2 envelope.

## Fixtures

Captured envelopes live in the repo's `docs/examples/` (re-captured from the binary, never hand-edited). The README there documents three earlier fixtures that were fiction (`git.run` / `gh.run`, `PolicyForcePushForbidden`, `PolicyMergeForbidden`); none of those exist.

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `ce57005`*

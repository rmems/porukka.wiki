# Coordination Claims & Handoff

`writ coord` is the same-host claims and messaging layer (`crates/writ/src/coord.rs` over `crates/writ-core/src/coord/`). It is an additive mailbox inside the existing `leases.db` — not a second database. Path overlap across distinct branches is advisory; pause never releases or deletes WIP; ownership moves only when a handoff is acknowledged at the current owner generation.

> [!NOTE]
> The repo's `docs/cli-contract.md` snapshot (captured at `9537f67`, 2026-09-22) still says "there is no `writ coord` command". The code at `ce57005` has it (`Command::Coord` in `crates/writ/src/main.rs`) and the README lists it as implemented. This page follows the code.

## Subcommands

All verbs take `OWNER REPO_NAME JOB_ID` except `list`. Envelope command is `coord.<verb>`.

| Verb | Key options | Effect |
|---|---|---|
| `announce` | `--agent` (required), `--session`, `--intent`, `--path` (repeatable) | Record task/agent/branch identity and declared repo-relative paths for a job that holds an **active lease**. Returns the claim, the intent message, and any advisory overlaps (also delivered as inbox messages). A live or paused claim owned by another agent is not overwritten (`COORD_CLAIM_HELD`). |
| `show` | — | Read one claim (read-only open). |
| `list` | — | List live claims joined to non-released, non-tombstoned leases (read-only open). |
| `inbox` | — | Messages the job sent, received, or that were broadcast (read-only open). |
| `send` | `--agent`, `--kind`, `--body` (required); `--to-agent`, `--to-owner`, `--to-repo`, `--to-job`, `--path`, `--ack-of` | Append a message. Kinds: `intent`, `overlap`, `help`, `ack`, `dependency`, `blocker`. `handoff` must go through the `handoff` verb. |
| `ack` | `--id`, `--agent` (required), `--session` | Acknowledge a message. A matching handoff ACK transfers the claim. |
| `pause` | `--agent` (required), `--body` | Mark the current owner paused (`paused_at`) and emit help. Never releases, tombstones, or deletes WIP. A non-owner cannot pause another agent's claim (pause is not a seize). |
| `handoff` | `--agent`, `--to-agent`, `--body` (required); `--to-job`, `--generation` | Offer a generation-bound handoff. Ownership moves only after the recipient ACKs it at the current `owner_generation`; a stale generation fails with `COORD_STALE_GENERATION`. |

The stored message kinds are `intent`, `overlap`, `help`, `handoff`, `ack`, `dependency`, `blocker`.

## Storage

| Table | Key columns |
|---|---|
| `coord_claims` | PK `(owner, repo_name, job_id)`; `branch`, `worktree_path`, `agent_id`, `session_id`, `intent`, `declared_paths` (JSON array), `owner_generation` (starts at 1), `paused_at`, timestamps |
| `coord_messages` | Autoincrement `id`; `kind`; `from_*` and optional `to_*` identity; `owner_generation`; `body`; `paths`; `ack_of`; `acked_at` |

Any writable open of the lease store (register, hook events, coord write verbs, …) applies the schema migration that creates these tables. Read verbs open read-only and return an empty result (`claims: []`, `claim: null`, `messages: []`) when the file is absent.

Declared paths are trimmed, backslashes become `/`, duplicates are dropped, and absolute or empty-after-normalization paths are rejected.

## Owner checks

Every verb checks the owner allowlist: `list` requires a non-empty allowlist (discovery is deny-by-default), `send` also checks `--to-owner`, and the other verbs check their `OWNER` argument (`OWNER_NOT_ALLOWED`). See [Allowlist & Configuration](Allowlist-and-Configuration).

## Errors

| Code | When |
|---|---|
| `COORD_CLAIM_MISSING` | No live lease/claim exists for the job |
| `COORD_CLAIM_HELD` | Another agent already owns the claim |
| `COORD_STALE_GENERATION` | A handoff ACK named a stale owner generation |

## How it surfaces elsewhere

- `writ watchlist` overlays `coord_claims` when the table exists (`coord_available: true`), deriving `paused` and `waiting` collaboration states. See [Active Job Watchlist](Active-Job-Watchlist).
- `writ status` v2 reserves `declared_paths`, `blocker`, `handoff`, `agent_id`, `session_id`, and `ownership_generation` fields on each job; at `ce57005` they are always `null` because status reads lease rows only. See [Status Schema](Status-Schema).
- Messages to peers on GitHub can be rendered with `writ attribution format --task --branch --session` (no invented SHA). See [Agent Attribution Logging](Agent-Attribution-Logging).

---

*Last updated: 2026-10-14*

## Declared scope and ownership in status

The `writ` CLI now compares the paths declared in a claim with the actual checkout changes at handoff. Status v2 surfaces ownership and blocker information from coordination claims and messages. Scope drift is an advisory coordination signal. Lease conflicts and shared-store integrity failures still follow the fail-closed rules in the safety model. The GitHub repository is `porukka`; the executable and existing Devin index use `writ`.

[docs/cli-contract.md](https://github.com/rmems/porukka/blob/14e11541fad7a2e79acafee4d585ee6e4dae632e/docs/cli-contract.md) | [docs/status-schema.md](https://github.com/rmems/porukka/blob/14e11541fad7a2e79acafee4d585ee6e4dae632e/docs/status-schema.md) | [docs/safety-model.md](https://github.com/rmems/porukka/blob/14e11541fad7a2e79acafee4d585ee6e4dae632e/docs/safety-model.md)

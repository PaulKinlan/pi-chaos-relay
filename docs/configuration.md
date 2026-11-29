# Configuration & Profiles

All configuration resolution, profile isolation, session persistence, and locking rules are implemented in [`config.ts`](../config.ts), [`profile-lock.ts`](../profile-lock.ts), and [`ws-client.ts`](../ws-client.ts).

## Precedence & config file location

Values are resolved in strict precedence order:

> **Environment variable > Saved config file > Built-in default**

- The default saved config file is `~/.pi/chaos-relay.json`, created with `0600` permissions (owner read/write only). It holds your ECDSA private key, bearer API key, and registered channel records, so it must never be committed (`.gitignore` also blocks stray `chaos-relay.json` and `.env` files).
- The **ECDSA private key** is intentionally **not** configurable via an environment variable; it lives only in the `0600` config file. The bearer API key is auto-issued from that keypair and re-issued automatically if it expires.
- **`CHAOS_RELAY_URL` validation chain:** The effective URL is the **first valid** candidate in `env → saved file → default` order (trimmed). A malformed env value does not silently wipe out a valid saved self-hosted URL, and a refused plaintext external URL fails closed rather than silently connecting to `https://chaos-relay.com` with a bound session's key (see [Security & tool approvals](security-and-approvals.md#relay-url-and-transport-policy)).

## Environment variables

| Env var | Default | Meaning |
| --- | --- | --- |
| `CHAOS_RELAY_URL` | `https://chaos-relay.com` | Relay base URL (`https://` anywhere; `http://` only on loopback unless `CHAOS_RELAY_ALLOW_INSECURE_HTTP=1`) |
| `CHAOS_RELAY_API_KEY` | — | Bearer API key from `POST /auth/register` (secret; normally auto-issued from ECDSA keypair) |
| `CHAOS_RELAY_AGENT_ID` | `pi` | Friendly connection/session label channels are tagged with |
| `CHAOS_RELAY_POLL_MS` | `15000` | Poll interval override in ms (clamped to minimum `3000` ms) |
| `CHAOS_RELAY_APPROVAL_MODE` | `writes` | Tool-approval policy for channel-driven turns: `off` \| `writes` \| `all` |
| `CHAOS_RELAY_ALLOW_INSECURE_HTTP` | unset | Set to `1` / `true` / `yes` to deliberately allow plaintext `http://` to a non-loopback host (logs a warning on every connect) |
| `CHAOS_RELAY_WS_AUTH` | `query` | WebSocket upgrade auth carrier: `query` (default — `?token=` query param, visible in URL/proxy logs), `header` (`Authorization: Bearer`, keeps key out of URL), or `both` |
| `CHAOS_RELAY_WS_MAX_BACKOFF_MS` | `30000` | Positive integer cap (ms) on WebSocket reconnect backoff (`min(cap, 1000 * 2**min(attempts, 5))`; exponent caps at 5 so values above `32000` behave like `32000`; unset/invalid keeps `30000`) |
| `CHAOS_RELAY_PROFILE` | `default` | Selects a named profile file under `~/.pi/chaos-relay.<profile>.json` (slugified) |
| `CHAOS_RELAY_CONFIG` | — | Explicit config path (`/`-rooted, `~/`-expanded, or containing a path separator) and its `<config>.state` side-car; overrides `CHAOS_RELAY_PROFILE`. Bare non-path values behave like a profile name under `~/.pi`. |

---

## Atomic writes, side-car state & backups

Both the config file (`<config>.json`) and the inbound message-tracking side-car (`<config>.state`, which stores the resume `cursor` and up to 1,000 `seenIds`) are written **atomically** via an exclusive temp file (`<target>.tmp.<pid>.<n>.<random>`, mode `0600`) followed by `rename(2)`:

- A concurrent reader always sees either the complete previous file or the complete new file — never a truncated write.
- If a crash occurs between temp write and rename, an inert `.tmp.*` orphan remains while the previous complete file survives (unless it was a first-ever write).
- **Backups must include BOTH `<config>.json` and `<config>.state`.** The de-dup log lives only in `.state`. Restoring a migrated config without its `.state` side-car resets de-duplication, triggers a loud warning via the `messageStateMigrated` tombstone, and can cause recent messages in the relay's 5-minute replay window to be re-delivered.
- **Damaged config self-healing:** An empty or whitespace-only file is treated silently as empty defaults (`{}`). Unparseable JSON or non-object content never crashes pi — it logs one warning naming the file and error, degrades to defaults (while `/chaos-relay doctor` still marks **config file parses** `✗`), and can be cleared with `/chaos-relay reset` or `/chaos-relay reset all`.

---

## Multiple instances, profiles & sessions

Each config file is a **separate identity** — its own ECDSA keypair → `userId` → message queue. Running two pi instances against `~/.pi/chaos-relay.json` would contend for the same connection and queue. To run independent instances simultaneously, give each its own profile:

```sh
CHAOS_RELAY_PROFILE=work pi   # ~/.pi/chaos-relay.work.json
CHAOS_RELAY_PROFILE=home pi   # ~/.pi/chaos-relay.home.json
```

Then register a **separate channel per instance** (for example, a different Telegram bot or email address) so messages reach the intended session. `/chaos-relay status` prints the active `config file` so you can verify which identity is running.

### Interactive switching & the 100-profile cap

You can switch or create profiles without relaunching pi:

```text
/chaos-relay profile           # list profiles, marking the active one
/chaos-relay profile work      # switch to "work" (creates + provisions if new)
```

Or ask the agent (*"switch to my work connection"*, *"make a new profile called staging"*) via `relay_list_profiles` / `relay_switch_profile`.

- Switching re-points **this** pi instance at the target profile (one active connection per pi process). To run two connections at once, launch separate pi processes with `CHAOS_RELAY_PROFILE=<name>`.
- **100-profile file cap:** Creating a *new* profile file under `~/.pi` is capped at **100** `chaos-relay[.<name>].json` files (`MAX_PROFILE_CONFIGS`). A switch or startup that would create a 101st profile is refused with a clear message and writes nothing — reuse an existing profile or delete unused `chaos-relay*.json` files first. Explicit `CHAOS_RELAY_CONFIG` paths outside `~/.pi` are exempt from the cap.
- *Accepted residual (`pi-chaos-relay-icj`):* The cap is a per-process resource guard rather than a cross-process lock, so two separate pi processes both starting at 99 profiles could each pass the check before writing, ending one or two over 100; the next creation sees the true count.

### Session-to-profile binding

Each pi session remembers which profile it used in `~/.pi/chaos-relay-sessions.json` (keyed by pi session ID, LRU cap **200** entries). New records store both the profile name and resolved config path (older name-only records remain compatible). On `session_start`, profile selection follows this exact precedence:

1. **Explicit env** — `CHAOS_RELAY_CONFIG` / `CHAOS_RELAY_PROFILE` (pins the session to that profile).
2. **Recorded session profile** — stored from a prior switch or launch (covers `resume` and `reload`; on `resume` without an env pin, an existing recorded path wins, falling back to resolving the name under `~/.pi` if that file disappeared). Interactive switches always resolve by name, never by a stale recorded path.
3. **Inherit** — a `/new` or `/fork` session inherits the profile of the parent session it came from.
4. **Default** — `~/.pi/chaos-relay.json` (`default`).

---

## Profile locking & collision refusal

If the profile selected at `session_start` (or targeted by `/chaos-relay profile <name>` / `relay_switch_profile`) is **already held by another live pi process**, the extension **refuses to connect** rather than silently creating or switching to a new identity:

```text
Relay profile "default" is already held by another live pi session (PID 12345).
Lock file: /home/you/.pi/chaos-relay-chaos-relay.json-<path-hash>.lock.
This session will not switch to a new identity. Resolve it by closing that
session, or give this one its own profile: launch with
CHAOS_RELAY_PROFILE=<name> pi, or run /chaos-relay profile <name> here.
```

### Lock protocol invariants

- **Canonical path keying:** Locks live at `~/.pi/chaos-relay-<slug>-<sha256-16hex>.lock` using the canonical (`realpathSync`) config file path, so symlinks to the same file contend for the same lock while an explicit `CHAOS_RELAY_CONFIG` file and a `~/.pi` namesake do not collide.
- **Atomic claim before network I/O:** Claiming uses exclusive file creation (`flag: "wx"`) **before** any connect or registration request, preventing TOCTOU races.
- **Live vs stale holders:** A lock holding a live PID (`process.kill(pid, 0)` succeeds or throws `EPERM`) is never removed. A lock with `ESRCH` (dead process), PID `<= 0`, or an empty/unparseable file older than the `1000` ms create-grace window (allowing in-flight exclusive creates to finish writing their PID) is reclaimed.
- **Fail-visible unbound state:** At `session_start`, a collision surfaces via `ctx.ui.notify` and `~/.pi/agent/logs/chaos-relay.log` and leaves the session unbound/idle instead of quietly minting an identity.
- **Why auto-create was removed:** Prior to `v0.17.3`, collisions auto-minted profiles named `hostname-pid` in base36 (such as `omarchy-2if`), each creating a new config file, ECDSA keypair, and relay session — accumulating ~3,000 orphaned profile files on one project machine before detection.

Check existing profiles and active locks with:

```sh
ls -lt ~/.pi/chaos-relay*.json | head   # newest first, with timestamps
/chaos-relay profile                    # inside pi: lists profiles, marks active
```

---

## Pattern: one profile owns the channels, everything else is silent

To ensure only **one** pi session answers Telegram/Discord/email while all other terminal pi sessions stay quiet and never collide:

```sh
# The ONE session that answers channels
CHAOS_RELAY_PROFILE=default pi

# Every other session: silent and collision-free
export CHAOS_RELAY_PROFILE="no-relay-$$"
pi
```

Or define a shell launcher helper:

```sh
pi-silent() { CHAOS_RELAY_PROFILE="no-relay-$$" pi "$@"; }
```

- `no-relay` is a **convention, not a special-cased feature**: `configPathFor()` simply slugifies whatever `CHAOS_RELAY_PROFILE` specifies, and "silent" means that profile's config has no `channels` array (so it registers, polls, and receives nothing).
- **Why `$$` (and the trade-off):** Two concurrent sessions pinned to the *same* `no-relay` name collide and the second is refused. Per-shell `no-relay-$$` prevents collisions at the cost of accumulating inert empty-channel profile files; alternatively, reuse a small fixed set of per-lane names (`no-relay-a`, `no-relay-b`).
- **Sweeping old silent profiles safely:** Check channel counts before deleting anything:

```sh
for f in ~/.pi/chaos-relay*.json; do
  printf '%s: ' "$f"
  node -e "const d=require(process.argv[1]);console.log((d.channels||[]).length+' channel(s)')" "$f"
done
```

> **Warning — never sweep a profile that owns channels.** That config file *is* the ECDSA identity those channels are bound to; deleting it destroys the keypair and disconnects your Telegram/email threads. Only legacy auto-minted (`omarchy-…`) or zero-channel `no-relay-…` files should be cleaned up.

---

**Related:** [Architecture & protocol](architecture-and-protocol.md) · [Security & tool approvals](security-and-approvals.md) · [Troubleshooting & recovery](troubleshooting.md)

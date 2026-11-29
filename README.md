# pi-chaos-relay

A [pi](https://github.com/earendil-works) coding-agent extension that bridges your pi agent to a [CHAOS](https://github.com/PaulKinlan/chaos) **relay server** ([`packages/server`](https://github.com/PaulKinlan/chaos/tree/main/packages/server)), so you can drive your agent from — and have it reply to — **Telegram**, **Discord**, **email**, and inbound **webhooks**.

External channels deliver messages to the relay. This extension makes pi the client (the same poll-and-reply pattern the CHAOS Chrome extension uses): it receives messages over a WebSocket push connection (with a 120s safety poll fallback), surfaces them to the agent with bounded attachments and reply context, and sends answers back to the originating thread.

![pi-chaos-relay preview](docs/preview.png)

## Quick start

Install from npm (`pi list` confirms installation; remove with `pi remove pi-chaos-relay`):

```bash
pi install pi-chaos-relay
# or pin / install from git or a local checkout:
pi install pi-chaos-relay@latest
pi install git:github.com/paulkinlan/pi-chaos-relay
pi install ./pi-chaos-relay
```

Then inside pi (see [Setup & channels](docs/setup-and-channels.md) for full walkthroughs and headless env-var setup):

1. **Connect to the relay** — run `/chaos-relay setup` (zero-config: generates an ECDSA P-256 identity and auto-registers a session on `https://chaos-relay.com`; pass `--advanced` for a custom relay URL, connection label, or pasted key).
2. **Link a channel** — run `/chaos-relay add`, paste a single credential with `/chaos-relay connect <value>`, or just tell the agent: *"register a Telegram bot, the token is 123:ABC"*:
   - **Telegram:** Create a bot via `@BotFather`, register the token, then send the returned **pairing code** to your bot in Telegram.
   - **Email:** Register your email address, then click the **verification link** emailed to you to activate `inboundAddress`.
   - **Discord / Webhook:** Register a Discord bot token (send pairing code + point bot events at `/discord/<channelId>`) or `webhook [name]` for an inbound-only URL.
3. **Message that channel** — inbound text, reply quotes, photos, and files arrive in pi automatically; the agent answers back via `relay_reply`. Check live state anytime with `/chaos-relay status` or diagnose issues with `/chaos-relay doctor`.

## Architecture

```mermaid
flowchart LR
    Channels["Telegram / Discord / Email / Webhook"] -->|"Inbound events"| Relay["CHAOS Relay Server"]
    Relay -->|"WS push and 120s safety poll"| Ext["pi-chaos-relay Extension"]
    Ext -->|"CSPRNG-fenced prompt + media"| Agent["pi Coding Agent"]
    Agent -->|"relay_reply and approval gate"| Ext
    Ext -->|"WS reply or signed HTTP POST"| Relay
    Relay -->|"Server-side channel dispatch"| Channels
```

## Security & trust boundaries

- **HTTPS or loopback only:** `CHAOS_RELAY_URL` accepts `https://` anywhere and `http://` only on loopback (`localhost`, `127.0.0.0/8`, `[::1]`). Plaintext external hosts carry the bearer API key in the clear and fail closed unless `CHAOS_RELAY_ALLOW_INSECURE_HTTP=1` is explicitly set.
- **ECDSA P-256 identity custody:** Keypairs and auto-issued bearer tokens live only in `~/.pi/chaos-relay.json` (`0600`); the private key is never configurable via env var and never leaves the machine. Authenticated HTTP requests carry signed `X-Timestamp` / `X-Nonce` / `X-Signature` headers, and the relay's public key is TOFU-pinned on first registration.
- **Origin-bound tool approvals:** Channel-driven turns default to `writes` mode (`/chaos-relay approvals <off|writes|all>`). `bash`, `edit`, `write`, file-bearing `relay_reply`, text-only `relay_reply` after local inspection (`read`/`grep`/`bash`), and control-plane `relay_*` tools require `yes <nonce>` (or `#ref: yes`) from the originating sender and channel (5-minute timeout, payload-free prompts; ambiguous-origin turns fail closed).
- **Untrusted inbound isolation:** Delivered batches are fenced with a per-batch CSPRNG token (`--- chaos-relay message <random-token> ---`) and JSON-quoted metadata; malformed payloads are dropped, and bodies over 256 KiB are truncated with an out-of-band note that never triggers approvals.

## What it does

| Capability | Summary |
| --- | --- |
| **Supported channels** | Bidirectional **Telegram**, **Discord**, and **email** (`CHAOS_EMAIL_DOMAIN`), plus one-way inbound **webhooks** and `/chaos-relay configure` browser links |
| **Push delivery & media** | WebSocket push with exponential backoff (`STABLE_UPTIME_MS` 30s reset), 120s safety poll, `<config>.state` cursor + de-dup log, 256-char reply quotes, and signed inbound attachments (max 3 files, 5 MB each, PNG/JPEG/GIF/WebP inline images, 24h cleanup) |
| **Profiles & session locks** | Separate identities per profile (`CHAOS_RELAY_PROFILE` / `CHAOS_RELAY_CONFIG`), session persistence (`~/.pi/chaos-relay-sessions.json`), exclusive `.lock` collision refusal, and 100-profile on-disk cap |
| **Diagnostics & recovery** | `/chaos-relay doctor` 7-point checklist and non-interactive `/chaos-relay reset [all]` recovery |

## Documentation

| Document | Covers |
| --- | --- |
| [Setup & channels](docs/setup-and-channels.md) | Install variants, zero-config onboarding, Telegram / Discord / email / webhook guides, `/chaos-relay configure` |
| [Commands & tools](docs/commands-and-tools.md) | Full `/chaos-relay` command reference and `relay_*` tool parameters, limits, and reply confirmation semantics |
| [Configuration & profiles](docs/configuration.md) | Config precedence, `CHAOS_RELAY_*` env vars, atomic writes & `.state` backups, session binding, profile locks, `no-relay` pattern |
| [Architecture & protocol](docs/architecture-and-protocol.md) | WebSocket transport, `CHAOS_RELAY_WS_AUTH`, backoff & catch-up, debounced persistence, session hand-back, inbound validation |
| [Security & tool approvals](docs/security-and-approvals.md) | ECDSA P-256 signing, TOFU key pinning, TLS/loopback rules, log redaction, approval modes, read-taint & control-plane gates |
| [Troubleshooting & recovery](docs/troubleshooting.md) | `/chaos-relay doctor` 7-point checklist and symptom-to-fix playbook |
| [Development & known gaps](docs/development.md) | Typecheck, version gate, `npm test`, `test:fast` coverage markers, local relay testing, and known limitations |
| [Skill: chaos-relay](skills/chaos-relay/SKILL.md) | Agent-facing guide for connecting channels, replying, profiles, and approvals |
| [Skill: chaos-relay-troubleshoot](skills/chaos-relay-troubleshoot/SKILL.md) | Agent-facing diagnostics and recovery checklist |
| [Agent guide](AGENTS.md) | Contributor invariants, doc-sync checklist, and versioning policy (mirrored in [CLAUDE.md](CLAUDE.md)) |

## Commands & tools at a glance

| Command | Purpose |
| --- | --- |
| `/chaos-relay setup [--advanced]` | Zero-config connect + polling + channel prompt (`--advanced` for custom URL/agentId/key) |
| `/chaos-relay connect <value>` | One-shot setup + register Telegram/Discord token, email, or `webhook [name]` |
| `/chaos-relay profile [name]` | List connection profiles, or switch to / create a named profile |
| `/chaos-relay add` (`channel`) | Interactive channel wizard (Telegram / Discord / email / webhook) |
| `/chaos-relay configure` (`config`) | Mint a one-time browser link to manage all channels on this key |
| `/chaos-relay status` *(default)* | Show config path, identity, WS auth, transport state, and live relay health/channels |
| `/chaos-relay poll` / `stop` | Poll once now (`poll`) or stop WebSocket + safety polling (`stop`) |
| `/chaos-relay approvals [off\|writes\|all]` | Show or set channel-driven tool approval policy |
| `/chaos-relay doctor` | Run the 7-point diagnostic checklist |
| `/chaos-relay reset [all]` | Clear corrupted `relayUrl` (keeps creds/channels), or `reset all` for a full wipe |
| `/chaos-relay help` (`--help`, `-h`, `?`) | Print the `/chaos-relay` command reference |

**LLM-callable tools (`relay_*`):**

| Tool | Purpose |
| --- | --- |
| `relay_connect` | One-shot provisioning + channel registration from a token, email, or `webhook` |
| `relay_list_profiles` | List connection profiles and mark the active profile |
| `relay_switch_profile` | Switch to or create a named connection profile (capped at 100 profiles under `~/.pi`) |
| `relay_check_messages` | Pull pending inbound messages on demand and materialize private attachments |
| `relay_reply` | Reply to a thread (`files`: max 3 files, 5 MB each); unknown/mismatched channels are refused by name |
| `relay_register_telegram` | Register a Telegram bot channel (`@BotFather` token → pairing code) |
| `relay_register_discord` | Register a Discord bot channel (token → pairing code + `/discord/<channelId>` route) |
| `relay_register_email` | Register an email channel (`CHAOS_EMAIL_DOMAIN` → verification link + `inboundAddress`) |
| `relay_register_webhook` | Register a one-way inbound webhook URL (`POST` JSON, form, or text) |

## Multiple sessions & profiles

Each config file holds a distinct ECDSA identity (`userId` + channel queue). If two live pi sessions pick the same profile, the second refuses to connect via its `.lock` file rather than silently minting a new identity:

```bash
CHAOS_RELAY_PROFILE=work pi              # ~/.pi/chaos-relay.work.json (separate identity & channels)
CHAOS_RELAY_PROFILE="no-relay-$$" pi     # silent session (no channels, never collides)
```

See [Configuration & profiles](docs/configuration.md) for session binding, `.state` backup requirements, and the 100-profile cap.

## Key environment variables

Precedence: **environment variable > `~/.pi/chaos-relay.json` (`0600`) > default**. See [Configuration & profiles](docs/configuration.md) for full details.

| Env var | Default | Meaning |
| --- | --- | --- |
| `CHAOS_RELAY_URL` | `https://chaos-relay.com` | Relay base URL (`https://` or loopback `http://`) |
| `CHAOS_RELAY_API_KEY` | — | Bearer API key from `POST /auth/register` (normally auto-issued) |
| `CHAOS_RELAY_AGENT_ID` | `pi` | Connection/session label channels are tagged with |
| `CHAOS_RELAY_POLL_MS` | `15000` | Poll interval override in ms (min `3000`) |
| `CHAOS_RELAY_APPROVAL_MODE` | `writes` | Tool-approval policy: `off` \| `writes` \| `all` |
| `CHAOS_RELAY_ALLOW_INSECURE_HTTP` | unset | Allow plaintext `http://` outside loopback (`1`/`true`/`yes`; warns on connect) |
| `CHAOS_RELAY_WS_AUTH` | `query` | WebSocket upgrade auth: `query` (`?token=`), `header` (`Authorization: Bearer`), or `both` |
| `CHAOS_RELAY_WS_MAX_BACKOFF_MS` | `30000` | WebSocket reconnect backoff cap in ms (effective ceiling `32000`) |
| `CHAOS_RELAY_PROFILE` | `default` | Named profile file (`~/.pi/chaos-relay.<profile>.json`) |
| `CHAOS_RELAY_CONFIG` | — | Explicit config path (`/`-rooted or `~/`-expanded) + `.state` side-car |

## Layout

```text
index.ts                 pi extension entry: commands, tools, lifecycle, delivery queue, approval wiring
config.ts                Precedence resolution, atomic config/state writes, session map, profile cap
profile-lock.ts          Exclusive `.lock` creation, live PID check, stale lock reclamation
relay-client.ts          ECDSA-signed HTTP client and bounded control-plane responses (5 MiB, 15s timeout)
ws-client.ts             WebSocket push transport, upgrade auth modes, backoff, catch-up & reply acks
poller.ts                Cursor comparison, de-dup set, requeue rewind, CSPRNG message fencing
state-writer.ts          Debounced `<config>.state` persistence (drain edge, 2s timer, urgent hand-back)
inbound-message.ts       Shape/ISO-8601 validation, 256 KiB truncation, 3-per-kind log rate limiter
inbound-attachments.ts   Signed attachment downloads, `0700`/`0600` private storage, magic-byte image checks
approvals.ts             Per-request ApprovalQueue (nonce / `#ref`) and payload-free tool summaries
approval-policy.ts       Pure mode × tool matrix and `LOCAL_INSPECTION_TOOLS` read-taint policy
crypto.ts                WebCrypto ECDSA P-256 key generation and `{timestamp}|{nonce}|{path}|{bodyHash}` signing
connect.ts               One-shot input parser (`telegram`, `discord`, `email`, `webhook`)
reply-format.ts          Honest reply confirmations (resolved channel vs. legacy echo warnings) and refusals
url-redact.ts            Origin-only URL formatting and credential redaction for logs, errors, and bash summaries
skills/                  Agent skills (`chaos-relay`, `chaos-relay-troubleshoot`)
scripts/                 Version consistency gates and `fast-gate.ts` affected-test runner
test/                    Unit and integration test suites (`node --test`)
```

## Development

```bash
npm ci                                                     # install devDependencies (needed for tsc)
npx tsc --noEmit -p tsconfig.json                          # type-check against pi types
npm run check:version -- --base refs/remotes/origin/master # verify package.json/lockfile version consistency
npm test                                                   # run node --test over test/*.test.ts (runs pretest gate)
npm run test:fast                                          # fast implementer gate (typecheck + version gate + affected tests)
```

See [Development & known gaps](docs/development.md) for local relay integration testing (`CHAOS_RELAY_URL=http://localhost:8787`) and current limitations.

## License

MIT — see [LICENSE](LICENSE).

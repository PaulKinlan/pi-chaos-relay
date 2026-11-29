# Commands & Tools Reference

All slash commands (`/chaos-relay …`) and LLM-callable agent tools (`relay_*`) stay 1:1 with [`index.ts`](../index.ts).

## Slash commands (`/chaos-relay`)

Running `/chaos-relay` with **no subcommand** defaults to `status`.

| Command | Aliases / flags | Description |
| --- | --- | --- |
| `/chaos-relay setup [--advanced]` | `advanced`, `--advanced`, `-a` | Zero-config connect (auto-registers an ECDSA session and starts polling), then offers to link a channel. With `--advanced`, prompts for custom relay URL, connection label (`agentId`), and keeping/registering/pasting credentials. |
| `/chaos-relay connect <value>` | — | One-shot setup + channel registration from a single Telegram token, Discord token, email address, or `webhook [name]`. Prefix with type if ambiguous (e.g. `discord <token>`). |
| `/chaos-relay profile [name]` | — | With no argument, lists known connection profiles (`*` marks active). With `<name>`, switches to or creates that profile (fresh identity if new; subject to lock and 100-file cap). |
| `/chaos-relay add` | `channel` | Interactive wizard to register a Telegram, Discord, email, or inbound webhook channel. |
| `/chaos-relay configure` | `config` | Generates a short-lived, one-time browser link (tied to your ECDSA key, no login required) to view and manage all channels on this identity. |
| `/chaos-relay status` | *(default)* | Shows version, active config path, `relayUrl` origin, connection `agentId`, identity mode, API key state, `userId`, WebSocket + safety-poll state, WS auth mode, approval mode, local channel cache, plus live `GET /health` and live channels from the relay. |
| `/chaos-relay poll` | — | Immediately polls `GET /messages` once and delivers any new inbound messages. |
| `/chaos-relay stop` | — | Stops the WebSocket connection and the background safety poller. |
| `/chaos-relay approvals [off\|writes\|all]` | — | Shows the current approval policy (no argument) or updates it (`off`, `writes`, `all`). See [Security & tool approvals](security-and-approvals.md). |
| `/chaos-relay doctor` | — | Runs the non-interactive 7-point diagnostic checklist (config parse, URL TLS policy, ECDSA identity, API key, relay `/health`, WebSocket transport/auth, registered channels) with concrete `→ <fix>` hints. |
| `/chaos-relay reset [all]` | `all`, `--all`, `-a` | Without `all`, clears only `relayUrl` (preserving credentials, keypair, channels, and `.state` side-car). With `all`, wipes the active config file and its `.state` side-car for a clean start. |
| `/chaos-relay help` | `--help`, `-h`, `?` | Prints the `/chaos-relay` command reference (also shown on unknown subcommands). |

---

## LLM-callable tools (`relay_*`)

In the default `writes` tool-approval mode, read-only plumbing tools (`relay_check_messages`, `relay_list_profiles`) run without confirmation, `relay_reply` is gated when shipping files or after local inspection, and all control-plane tools (`relay_connect`, `relay_register_*`, `relay_switch_profile`, plus any future `relay_*` tool) require human approval on channel-driven turns. See [Security & tool approvals](security-and-approvals.md#tool-approvals) for details.

| Tool | Approval class (`writes` mode) | Purpose |
| --- | --- | --- |
| `relay_connect` | Control-plane (gated) | One-shot provisioning + channel registration from a single input string |
| `relay_list_profiles` | Read-only (open) | List connection profiles and report the active profile |
| `relay_switch_profile` | Control-plane (gated) | Switch to or create a named connection profile |
| `relay_check_messages` | Read-only (open) | Pull pending inbound messages on demand and materialize attachments |
| `relay_reply` | Egress-gated (files or post-inspection) | Reply to an inbound channel message with optional attachments |
| `relay_register_telegram` | Control-plane (gated) | Register a Telegram bot channel |
| `relay_register_discord` | Control-plane (gated) | Register a Discord bot channel |
| `relay_register_email` | Control-plane (gated) | Register an email channel |
| `relay_register_webhook` | Control-plane (gated) | Register an inbound (one-way) webhook channel |

### Tool parameters & behavior

#### `relay_connect`
- **Parameters:** `input` (`string`, required) — Telegram bot token, Discord bot token, email address, `"webhook"`, or `"webhook <name>"` (prefix with channel type to disambiguate, e.g. `"discord <token>"`).
- **Behavior:** Auto-provisions an ECDSA relay session if unconfigured, registers the detected channel, and returns the next step (`pairingCode`, verification notice, or `webhookUrl`).

#### `relay_list_profiles`
- **Parameters:** none (`{}`).
- **Behavior:** Lists every `chaos-relay[.<name>].json` under `~/.pi` plus the active profile (even if pointed elsewhere via `CHAOS_RELAY_CONFIG`), marking which one is active.

#### `relay_switch_profile`
- **Parameters:** `name` (`string`, required) — target profile name (slugified; `"default"` refers to `~/.pi/chaos-relay.json`).
- **Behavior:** Checks the 100-profile on-disk cap, atomically claims the target profile lock before connecting, flushes the outgoing profile's `.state` side-car, binds the active pi session to the target profile, and auto-provisions if new. Switching changes this instance's single active connection; to run two connections simultaneously, launch separate pi processes with `CHAOS_RELAY_PROFILE=<name>`.

#### `relay_check_messages`
- **Parameters:** none (`{}`).
- **Behavior:** Polls the relay via `poller.poll()`, filters out and settles any matching pending approval answers, downloads inbound attachments into private `0700`/`0600` directories, formats fenced message text, and returns supported images (`PNG`/`JPEG`/`GIF`/`WebP`) as image content when the active model supports image inputs.

#### `relay_reply`
- **Parameters:**
  - `channelType` (`"telegram" | "email" | "webhook" | "discord" | "slack"`, required) — from the inbound message.
  - `channelId` (`string`, required) — `channelId` from the inbound message. Must match a channel registered on the relay.
  - `content` (`string`, required) — reply text to send back to the channel.
  - `replyTo` (`string`, optional) — `id` of the inbound message being answered (not a quoted reply-context ID).
  - `files` (`string[]`, optional) — absolute file paths to attach. Images render inline on Telegram; email receives real attachments. **Limits:** max **3 files**, **5 MB** (`5 * 1024 * 1024` bytes) each. Files are passed through base64-encoded to the channel and never stored on the relay.
- **Transport & confirmation guarantees:**
  - Sends over the active WebSocket first; falls back to signed HTTP `POST /reply` if the socket is disconnected or times out (except on deterministic `ok: false` / HTTP `400` refusals, which are surfaced verbatim without fallback).
  - **Unknown or type-mismatched channels are refused by name:** the relay returns `REFUSED by relay — …` naming the channel (and listing registered channels) before anything is stored or sent.
  - **"Accepted" means stored, not delivered:** `ok: true` means the relay resolved and stored the reply; actual Telegram/Discord/SMTP delivery happens server-side and is not observable from the client. Newer relays quote the resolved `type / label / id` in the confirmation; if an older relay omits those fields, the tool explicitly warns that the confirmation only echoes the requested ID and is not proof of delivery.

#### `relay_register_telegram`
- **Parameters:** `botToken` (`string`, required) — token from `@BotFather`.
- **Behavior:** Calls `POST /channels/telegram/register`, saves the channel record locally (including `botToken` for session re-binding), and returns `channelId`, `botUsername`, and `pairingCode`.

#### `relay_register_discord`
- **Parameters:** `botToken` (`string`, required) — token from Discord Developer Portal → Bot → Token.
- **Behavior:** Calls `POST /channels/discord/register`, saves the channel record locally, and returns `channelId`, `botUsername`, and `pairingCode` (remind the user to route bot events to `/discord/<channelId>`).

#### `relay_register_email`
- **Parameters:** `userEmail` (`string`, required), `channelName` (`string`, optional — defaults to slugified local part of `userEmail` or `agentId`).
- **Behavior:** Calls `POST /channels/email/register` (requires `CHAOS_EMAIL_DOMAIN` on the relay), saves the channel record, and returns `channelId` and `inboundAddress`. The user must click the verification link emailed to `userEmail`.

#### `relay_register_webhook`
- **Parameters:** `channelName` (`string`, optional).
- **Behavior:** Calls `POST /channels/webhook/register`, saves `webhookSecret` locally for stable URL recovery, and returns `channelId` and a one-way inbound `webhookUrl`. Do not call `relay_reply` on webhook channels.

---

**Related:** [Setup & channels](setup-and-channels.md) · [Security & tool approvals](security-and-approvals.md) · [Architecture & protocol](architecture-and-protocol.md)

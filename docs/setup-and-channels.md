# Setup & Channels

This guide covers installing `pi-chaos-relay`, provisioning your first relay session, and wiring up Telegram, Discord, email, and inbound webhook channels.

## Installation

Published on npm as [`pi-chaos-relay`](https://www.npmjs.com/package/pi-chaos-relay):

```bash
pi install pi-chaos-relay
# or pin a version:
pi install pi-chaos-relay@latest
# or from git / a local checkout:
pi install git:github.com/paulkinlan/pi-chaos-relay
pi install ./pi-chaos-relay
```

Verify installation with `pi list` (should include `pi-chaos-relay`). Remove with `pi remove pi-chaos-relay`.

## First-time setup

### Option A: Zero-config conversational setup

Ask the agent directly in plain English:

> "connect my Telegram"

or paste a credential directly:

> "register a Telegram bot, the token is 123456:ABC..."

The extension auto-provisions an ECDSA P-256 identity and session on first use (no manual `/chaos-relay setup` needed) and walks through linking the channel. You can also use the one-shot command or tool:

```text
/chaos-relay connect <telegram-token | discord-token | email | webhook [name]>
```

If `/chaos-relay connect` (or `relay_connect`) cannot tell what you pasted, prefix the type explicitly:

- `telegram 123456:ABC…`
- `discord <token>`
- `email you@example.com`
- `webhook <name>` (or bare `webhook`, or `webhook:<name>`)

### Option B: Interactive setup wizard

Run inside pi:

```text
/chaos-relay setup
```

In the common case, `/chaos-relay setup` asks **no questions**: it connects to the hosted relay (`https://chaos-relay.com` unless `CHAOS_RELAY_URL` is set), generates your ECDSA P-256 keypair, registers a private session, starts the background WebSocket transport + safety poller, verifies `/health`, and offers to link your first channel right away.

**Self-hosting or custom relay?** Run:

```text
/chaos-relay setup --advanced
```

This lets you:

1. Enter a custom **Relay URL** (`https://…` or loopback `http://…`; see [Relay URL and transport policy](security-and-approvals.md#relay-url-and-transport-policy)).
2. Pick or enter a friendly **Connection name** (`agentId` label so you can distinguish multiple connections).
3. Choose whether to keep an existing key, **Register a new session (ECDSA)**, or **Paste an existing API key** (legacy Bearer-only fallback).

> **Headless / non-interactive pi:** `/chaos-relay setup` and `/chaos-relay add` require interactive UI. Set `CHAOS_RELAY_URL` and `CHAOS_RELAY_API_KEY` in the environment instead, or ask the agent to call `relay_connect` / `relay_register_*`.

## Channel registration walkthroughs

You can add channels anytime with `/chaos-relay add` (guided wizard), `/chaos-relay connect <value>`, or by asking the agent to call the `relay_register_*` tools.

### Telegram (end-to-end)

1. In Telegram, talk to **@BotFather**, run `/newbot`, create a bot, and copy the **bot token** (e.g. `123456:ABC-DEF…`).
2. Ensure the relay is configured (`/chaos-relay setup`) or use `/chaos-relay connect <token>` directly.
3. Ask the agent to register Telegram (or call `relay_register_telegram`). The extension calls `POST /channels/telegram/register`, which validates the token, sets the Telegram webhook, and returns:
   - `channelId`
   - `botUsername`
   - `pairingCode`
4. Open Telegram, message your bot (`@<botUsername>`), and send it the **pairing code** to link your chat.
5. Done. Text, photos, and files sent to the bot arrive in pi automatically, and the agent replies via `relay_reply`.

### Discord (end-to-end)

1. Go to the [Discord Developer Portal](https://discord.com/developers/applications), create an application, open the **Bot** tab, reset/copy the **bot token**.
2. Register it via `/chaos-relay add`, `/chaos-relay connect <token>` (or `discord <token>` if disambiguation is needed), or `relay_register_discord` (`POST /channels/discord/register`).
3. The relay returns `channelId`, `botUsername`, and a `pairingCode`.
4. **Two finishing steps required for Discord:**
   - Send the **pairing code** to the bot in Discord.
   - Because Discord has no `setWebhook` API, point the bot's interaction endpoint (or a gateway relay) at the relay's `https://<relay>/discord/<channelId>` URL.

### Email (end-to-end)

> **Relay prerequisite:** The relay server must be running with `CHAOS_EMAIL_DOMAIN` configured (and an email provider such as Resend wired up). See the CHAOS relay self-hosting docs.

1. Ensure the relay is configured (`/chaos-relay setup`) or run `/chaos-relay connect <you@example.com>`.
2. Register via `/chaos-relay add` or `relay_register_email` (`POST /channels/email/register`). The extension defaults `channelName` from the local part of your email if omitted and returns:
   - `channelId`
   - `inboundAddress` (e.g. `ch_abc123@your-relay-domain`)
3. Check your inbox for the **verification link** and click it to activate the channel.
4. Done. Email text and attachments sent to `inboundAddress` reach the agent; replies via `relay_reply` go back to the sender.

### Inbound webhooks (one-way)

1. Run `/chaos-relay add` → Webhook, `/chaos-relay connect webhook [name]`, or `relay_register_webhook`.
2. The extension calls `POST /channels/webhook/register` and returns `channelId` and a public `webhookUrl`.
3. Any external service (GitHub, Zapier, cron, custom script) that `POST`s JSON, form data, or plain text to `webhookUrl` delivers a message to the agent.
4. Webhooks are **one-way (inbound only)** — there is no outbound reply path, so do not call `relay_reply` for webhook channels.

## Managing channels in the browser

Run `/chaos-relay configure` (or `/chaos-relay config`) to request a short-lived, one-time browser admin URL (`POST /device-link` equivalent via `client.deviceLink()`). No separate login is needed: the token is tied to this profile's ECDSA identity and lets you view, add, or remove multiple bots, email channels, and webhooks.

---

**Related:** [Commands & tools](commands-and-tools.md) · [Configuration & profiles](configuration.md) · [Troubleshooting & recovery](troubleshooting.md)

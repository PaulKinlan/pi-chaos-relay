# Troubleshooting & Recovery

Always start with `/chaos-relay doctor` — it runs a non-interactive diagnostic checklist and points directly to the failing layer and its fix.

## Step 1: Run `/chaos-relay doctor`

```text
/chaos-relay doctor
```

It checks (`✓` / `✗`) in order:

1. **Config file parses** — verifies the active `~/.pi/chaos-relay*.json` file exists and parses as valid JSON.
2. **Relay URL is valid https (or loopback http)** — verifies the effective URL is `https://` or loopback `http://`, reports `effective`, `env`, `file`, and any `refused` plaintext external URL. Prints an extra failing security line if `CHAOS_RELAY_ALLOW_INSECURE_HTTP=1` is currently enabling plaintext traffic to an external host.
3. **ECDSA identity (keypair)** — verifies the durable P-256 keypair is present.
4. **session API key** — when an ECDSA keypair exists, a missing cached `apiKey` is **not** an error (it is auto-issued on next connect). In legacy Bearer-only mode (no keypair), an API key is required.
5. **Relay reachable** — performs a live unauthenticated `GET /health` check against the effective relay URL.
6. **WebSocket transport** — shows `connected`, `connecting/reconnecting`, or `stopped (polling safety net only)`, together with `CHAOS_RELAY_WS_AUTH` carrier details and actionable fix hints.
7. **Channels registered** — lists registered channel types and truncated IDs (or warns `none — run /chaos-relay add`).

Work through failures from top to bottom — earlier failures (such as a bad URL or corrupt config) commonly cause later ones.

---

## Step 2: Symptom → fix playbook

### `Failed to parse URL from /…` or setup/onboarding URL error

Usually a slash command or non-URL string was accidentally pasted into `relayUrl` in an older config or `CHAOS_RELAY_URL`.

- **Fix (URL only):** Run `/chaos-relay reset` (non-interactive; clears only `relayUrl` while keeping credentials, keypair, channels, and `.state` side-car), then run `/chaos-relay setup`.
- **Fix (full wipe):** If the config file itself is corrupt, run `/chaos-relay reset all` and then `/chaos-relay setup` (or `/chaos-relay connect <token|email|webhook>`).

### Refused plaintext external URL

`isValidRelayUrl` refuses plaintext `http://` outside loopback (`localhost`, `127.0.0.0/8`, `[::1]`) and fails closed so bound credentials are never sent in the clear or redirected to `https://chaos-relay.com`.

- **Fix:** Switch `CHAOS_RELAY_URL` (or `/chaos-relay setup --advanced`) to `https://…` or loopback `http://localhost:8787`. Only if you intentionally run an unencrypted LAN relay, set `CHAOS_RELAY_ALLOW_INSECURE_HTTP=1`.

### Config file won't parse

A hand-edit, merge conflict, or partial external edit corrupted `~/.pi/chaos-relay*.json`. The extension will not crash — it logs one warning naming the file and parse error and falls back to defaults, while `doctor` flags **config file parses** `✗`.

- **Fix:** Repair the JSON file or run `/chaos-relay reset all`, then `/chaos-relay setup` (or `/chaos-relay connect <value>`).

### Messages not arriving

- **Poller stopped (`WebSocket transport` stopped, `relay reachable` ok):** Run `/chaos-relay setup` or start a new session to re-arm the WebSocket, or run `/chaos-relay poll` to drain pending messages once.
- **Socket stuck `connecting/reconnecting`:** Check `CHAOS_RELAY_WS_AUTH` — the default is `query` (`?token=`); if you set `header` against a relay that only reads `?token=`, set `CHAOS_RELAY_WS_AUTH=query` (or `both`). If `query` fails, verify `apiKey` / run `/chaos-relay setup`.
- **Relay unreachable (`✗`):** Inspect URL/network with `/chaos-relay status` and check the relay server.
- **Transport connected, still no messages:** Channel pairing isn't finished (send Telegram/Discord pairing code to the bot, verify Discord's `/discord/<channelId>` route, or click the email verification link). Re-register with `relay_register_*` if the code/link expired.
- **A specific message vanished, or log shows `WARN: dropped an inbound message: …` / `WARN: dropping relay frame: …`:** The client rejected an invalid/missing field, a non-ISO-8601-with-zone timestamp, or a WebSocket frame over 5 MiB. Each issue code is logged at most **3 times** per session (the 4th logs a suppression note), so long-running sessions may have already exhausted the log budget for that code — inspect the relay server's own logs. Content over 256 KiB is *not* dropped: it arrives truncated with a visible `[chaos-relay: content truncated …]` note.
- **Duplicate messages on restart or crash:** If pi was killed hard (`SIGKILL`) before the 2-second `.state` flush, or if a backup restored the config file without its `<config>.state` side-car, the relay's 5-minute replay window can re-deliver recent messages (harmless; self-heals on next flush).

### Replies not sending / `REFUSED by relay` / "accepted" vs "delivered"

- **`relay_reply: REFUSED by relay — Unknown channel <id>` (or type mismatch):** Your `channelId` does not match a registered channel on this session (typo, deleted channel, or wrong profile). Nothing was stored or sent. Copy `channelId` directly from the inbound message envelope (or check the registered list printed in the refusal / `/chaos-relay status`).
- **`ok: true` returned, yet no message appeared in Telegram/email:** Remember that `ok: true` means the relay **resolved and stored** the reply — actual Telegram API / SMTP delivery happens server-side (`reply_reply` logs this on WebSocket acks). Do **not** blindly retry the send; inspect the relay server logs and the channel's own state (can the bot still post in that chat? is the email channel verified?).
- **Legacy Bearer-only error or signature rejection:** If your profile lacks an ECDSA keypair (`doctor` shows Bearer-only) and the relay enforces signatures, run `/chaos-relay setup --advanced` and pick **Register a new session (ECDSA)**. If signatures fail with a valid keypair, check for **system clock skew** (timestamps must stay within the relay's ±5-minute window).

### Channel pairing failures

- **Telegram:** Send the `pairingCode` to your **bot in Telegram**, not in the pi terminal. Re-run `relay_register_telegram` for a new code.
- **Discord:** Send the `pairingCode` to the bot in Discord **and** verify the bot's interaction/gateway forwarding points to `https://<relay>/discord/<channelId>`.
- **Email:** Click the verification link in your inbox; re-run `relay_register_email` if it expired. Check that the relay server has `CHAOS_EMAIL_DOMAIN` and an email provider configured.

### Attachment listed but unavailable

- Inbound attachment downloads require ECDSA request signing; legacy Bearer-only profiles receive text only and cannot fetch attachments (`/chaos-relay setup` → register ECDSA identity).
- Provider media/signed URLs (Telegram/Resend) can expire before download — ask the sender to re-send the file.
- Messages with more than **3 attachments** or files over **5 MB** (`5 * 1024 * 1024` bytes) are intentionally capped/rejected and noted beside the message.
- Local temporary attachment copies expire and are removed after **24 hours**.

### `"unknown"` from `/chaos-relay connect`

Auto-detection couldn't infer the channel type from the input shape. Prefix explicitly: `telegram <token>`, `discord <token>`, `email <addr>`, or `webhook <name>`.

### Locked profile collision at startup or profile switch

Another live pi process already holds `~/.pi/chaos-relay-<slug>-<hash>.lock`. The refusing session stays unbound/idle rather than creating a surprise identity. Close the holding pi session, or give this session its own profile via `CHAOS_RELAY_PROFILE=<name> pi` or `/chaos-relay profile <name>` (see [Silent `no-relay` pattern](configuration.md#pattern-one-profile-owns-the-channels-everything-else-is-silent)).

---

## Recovery command summary

| Command | Use when |
| --- | --- |
| `/chaos-relay doctor` | **First step** — pinpoints config, URL, auth, reachability, WS, or channel failures |
| `/chaos-relay status` | Inspect active config path, URL origin, WS auth mode, and live relay health/channels |
| `/chaos-relay reset` | Clear corrupted `relayUrl` while preserving keypair, API key, channels, and `.state` |
| `/chaos-relay reset all` | Wipe broken active config and `.state` side-car for a clean start |
| `/chaos-relay setup [--advanced]` | Provision or re-bind ECDSA identity, URL, or credentials |
| `/chaos-relay connect <value>` | One-shot re-provision + channel registration |
| `/chaos-relay poll` | Manually drain pending inbound messages once |
| `/chaos-relay stop` | Stop WebSocket + safety poller |

> **Re-binding channels after session loss:** Channels bound to an expired or wiped relay session cannot be reclaimed from the keypair alone and must be re-registered (`relay_register_*`). When stored `botToken`, `userEmail`, or `webhookSecret` records exist in the profile, automatic session recovery attempts to re-register them for you.

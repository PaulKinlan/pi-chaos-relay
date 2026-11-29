# Security & Tool Approvals

`pi-chaos-relay` bridges untrusted external messages (Telegram, Discord, email, webhooks) to a coding agent that executes tools with your local OS account permissions. This document details its cryptographic identity, transport safeguards, logging privacy, and channel-driven approval gates.

## Identity, signing & key custody

### ECDSA P-256 identity ([`crypto.ts`](../crypto.ts))

- **Default identity path:** At setup or auto-provisioning, the client generates a WebCrypto **ECDSA P-256 (`ES256`)** keypair (`generateKeyPair`) and sends only the **public JWK** to `POST /auth/register`. The relay binds the session (`userId`) to that public key and returns a bearer `apiKey`.
- **Signed requests:** Every authenticated HTTP request (`GET /messages`, `POST /reply`, `/channels/*`, attachment downloads, device links) carries:
  - `X-Timestamp`: ISO-8601 UTC timestamp (relay enforces a ±5 minute replay window)
  - `X-Nonce`: 16 random bytes as 32 lowercase hex characters (single-use replay protection)
  - `X-Signature`: Base64 raw IEEE P1363 ECDSA-SHA256 signature over `${timestamp}|${nonce}|${path}|${bodyHash}`, where `path` is URL pathname only (no query string) and `bodyHash` is lowercase hex SHA-256 of the raw body (`SHA-256("")` for `GET`/`HEAD`).
- **Private key custody:** Both `keyPair` and `apiKey` live only in `~/.pi/chaos-relay*.json` (`0600`, outside the repo). The private key is deliberately **not** configurable via environment variables and never leaves the machine.
- **Bearer-only fallback:** Legacy sessions registered without a keypair (e.g., pasted `apiKey` in `--advanced` or `CHAOS_RELAY_API_KEY`) fall back to Bearer-only HTTP auth where the relay permits it, **except** inbound attachment retrieval always requires ECDSA request signing (`no-store`).
- **Channel secrets custody:** Bot tokens (`botToken`), email addresses (`userEmail`), and webhook secrets (`webhookSecret`) are sent to the relay over HTTPS (where the relay encrypts bot tokens at rest) and stored only in the local `0600` `~/.pi/chaos-relay*.json` profile file so automatic session recovery can re-bind registered channels (keeping webhook URLs stable).

### TOFU server key pinning ([`config.ts`](../config.ts))

- Registration returns the relay's `serverPublicKey`, which the client persists on first contact (**Trust On First Use** via `resolveServerKeyPin`).
- On any subsequent re-registration or key recovery, if the relay returns a **different** or unparseable `serverPublicKey`, the client **fails closed** and refuses to adopt the new key — preventing silent relay impersonation after first contact.
- *Current limitation:* Pinning currently protects registration/re-registration; WebSocket frames and HTTP `/messages` responses are not yet server-signed (see [Known gaps](development.md#known-gaps--future-work)).

---

## Relay URL and transport policy

Because the bearer `apiKey` travels in every HTTP request and in the WebSocket upgrade, `isValidRelayUrl` enforces TLS outside loopback:

- **Accepted by default:** `https://` on any host, and `http://` **only** on loopback hosts (`localhost`, `127.0.0.0/8` checked across all four octets, `[::1]` / `::1`).
- **Refused by default:** Any plaintext `http://` URL to a non-loopback host (e.g. `http://192.168.1.5:8787`, `http://relay.example.com`).
- **Fail-closed behavior:**
  - A bound session with a refused saved plaintext URL (or a malformed/plaintext `CHAOS_RELAY_URL` with no valid fallback) **fails closed** instead of silently falling back to `https://chaos-relay.com` and leaking credentials to the wrong host.
  - Refusals explicitly name the plaintext-credential risk rather than falsely reporting a "malformed URL".
- **Explicit LAN opt-in:** Set `CHAOS_RELAY_ALLOW_INSECURE_HTTP=1` (`true` / `yes`) only on a trusted LAN relay without TLS. It is off by default, never implied, logs a warning on every connection, and flags a failing security check in `/chaos-relay doctor`. Prefer `https://` (even with a self-signed certificate on a private network) and `CHAOS_RELAY_WS_AUTH=header` wherever possible.

---

## Log privacy & secret redaction

- **Durable log:** `~/.pi/agent/logs/chaos-relay.log` is enforced owner-only (directory `0700`, file `0600`; older looser permissions are tightened automatically on startup).
- **Withheld identifiers:** Pairing codes, raw channel IDs, bot usernames, email addresses, and webhook URLs are **withheld** from the durable log (logs record only 8-hex SHA-256 `shortId` fingerprints where correlation is needed; interactive tool outputs still display pairing codes and verification details to the operator).
- **URL secret redaction:** [`url-redact.ts`](../url-redact.ts) and `safeUrlOrigin` strip URL userinfo, paths, and query parameters (`?token=…`) from all error messages, status lines, doctor output, and durable logs, so credentials never reach the LLM conversation or log files.

---

## Tool approvals

Implemented in [`approval-policy.ts`](../approval-policy.ts) and [`approvals.ts`](../approvals.ts). pi has no built-in per-tool permission prompts. When a turn originates from an external channel, `pi-chaos-relay` intercepts `tool_call` events and requires explicit human approval over that channel according to `CHAOS_RELAY_APPROVAL_MODE` (or `/chaos-relay approvals <off|writes|all>`). **Terminal/local turns are never gated.**

### Approval modes

| Mode | Behavior on channel-driven turns |
| --- | --- |
| `writes` *(default)* | Gates destructive/write tools (`bash`, `edit`, `write`), `relay_reply` when carrying `files` attachments, text-only `relay_reply` once the session is read-tainted, and all control-plane `relay_*` tools (`relay_connect`, `relay_register_*`, `relay_switch_profile`, plus any unrecognized/future `relay_*` name). Plain reads/searches (`read`, `grep`, etc.) and read-only relay plumbing (`relay_check_messages`, `relay_list_profiles`) run without prompts. |
| `all` | Gates **every** tool except read-only relay plumbing (`relay_check_messages`, `relay_list_profiles`). Strongest posture: channel turns cannot even inspect local files without approval. |
| `off` | Fully autonomous — runs every tool without prompting. Explicit opt-out; best paired with an isolated sandbox or container. |

### Session-scoped read taint (`writes` mode)

To close the **inspect → plain-text reply exfiltration path** without prompting on every file read:

- `LOCAL_INSPECTION_TOOLS` (`read`, `grep`, `bash`) mark `sessionReadLocalFile = true` whenever executed — whether during a channel-driven turn **or** a terminal/local turn (and whether ungated or approved).
- Once tainted, **every subsequent channel-driven text-only `relay_reply`** requires approval until the session ends (`session_start` / `session_shutdown`). Taint is intentionally **session-scoped**, not per-turn, because LLM conversation context persists across turns.

### Control-plane gating

In `writes` and `all` modes, `relay_connect`, `relay_register_telegram`, `relay_register_discord`, `relay_register_email`, `relay_register_webhook`, `relay_switch_profile`, and any unknown future `relay_*` tool are **always gated** (default-deny). Without this gate, a prompt-injected message could register an attacker's channel or switch to a profile configured with `approvalMode=off`, hijacking the session and redirecting future approval prompts to the attacker.

### Turn origin binding & fail-closed ambiguity

- Inbound batches record `{ channelType, channelId, from, sentText }` into `pendingOrigins` when `pi.sendUserMessage(content, { deliverAs: "followUp" })` succeeds.
- Binding happens inside `message_start` (not `agent_start`, which misses queued follow-up turns, and not `before_agent_start`, which fires only on idle `prompt()` calls) by checking that the user message starts with the **entire** `sentText` (at least 24 chars, tolerating only pi's appended image hints — never matching a static prefix like `"You have N new message(s)"`).
- **Ambiguous turns fail closed:** If a turn starts while `pendingOrigins` is non-empty and its text matches no pending delivery (e.g., operator typed/steered ahead of a queued relay message, or an `input` extension rewrote it), the turn is marked `ambiguousTurn`: **any gated tool call is blocked outright and no channel is asked**, preserving the pending origin for the real relay turn when it arrives.

### Approval protocol & payload-free prompts

When a gated tool pauses, the extension sends an approval prompt over the active channel (WebSocket with one HTTP retry; fails closed/denies if the prompt cannot be sent):

- **Valid answers:** Reply `yes <nonce>` / `no <nonce>` (12-hex CSPRNG nonce) or `#<ref>: yes` / `#<ref>: no` (punctuation `:`, `-`, `–`, `—`, `,` tolerated; positive words `y`, `yes`, `yep`, `ok`, `okay`, `approve`, `allow`, `sure`, `do it`).
- **Strict origin & truncation checks:** Only replies from the **same `channelId` and `from` sender** that initiated the turn can settle that request. Bare `"yes"`/`"ok"` or answers targeting another request/sender are never treated as consent and pass through to the agent. Messages whose body was truncated at 256 KiB never settle approvals.
- **Out-of-band `inboundMeta`:** Repair notes live outside `content`, so a valid approval reply that happens to carry an unusable attachment still settles its request, and a hostile sender cannot spoof `[chaos-relay: …]` lines to hide a trailing refusal.
- **Independent 5-minute timers:** Each pending entry in `ApprovalQueue` owns its own `ref`, `nonce`, and 5-minute (`300000` ms) auto-deny timeout.
- **Payload-free summaries (`summarizeToolCall`):** Prompts never echo raw secret values or local file contents back over the channel:
  - `relay_reply`: channel type, `shortId` fingerprint, character/byte count, and attachment basename/relative path + byte size (never message body or file contents).
  - `bash`: command string passed through `redactCommandSecrets` (secret-shaped values masked, truncated at 400 chars).
  - `write` / `edit`: relative path (or basename, hiding absolute home directories) + byte size / edit count.
  - Control-plane `relay_*` calls: parsed channel kind, `shortId` for `channelId`, `fp:<8-hex>, <N> chars` shape fingerprint for caller-chosen `name`/`channelName` (preventing exfiltration via crafted profile names), `userEmail` (showing the routing target a verification link goes to), and only character lengths for credentials (`botToken`, `token`, `password`, `secret`, `apiKey`, `webhookUrl`, `signingKey`), plus a warning telling the operator to deny if they did not ask for it.

---

**Related:** [Commands & tools](commands-and-tools.md) · [Architecture & protocol](architecture-and-protocol.md) · [Troubleshooting & recovery](troubleshooting.md)

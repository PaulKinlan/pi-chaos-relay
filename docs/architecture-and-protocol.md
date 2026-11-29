# Architecture & Protocol

`pi-chaos-relay` connects pi to a CHAOS relay server over two coordinated transports — a persistent WebSocket push connection and a signed HTTP client — backed by bounded inbound validation, debounced side-car persistence, and synchronous session hand-back.

## Transport lifecycle: WebSocket push + safety poll

While a pi session is active:

1. **Primary WebSocket (`/ws`):** `RelayWebSocket` ([`ws-client.ts`](../ws-client.ts)) converts the relay `http(s)://` URL to `ws(s)://…/ws` and receives pushed `{type: "message", message}` frames in real time. Outbound replies via `relay_reply` also prefer this socket (`{type: "reply", …}` → `{type: "reply_ack"}`) before falling back to signed HTTP `POST /reply`.
2. **Catch-up on every (re)connect:** Whenever the WebSocket opens, `onCatchUp` fetches missed messages via `poller.pollRaw()` (which does *not* de-duplicate on its own) and feeds them through `onMessage` → `poller.accept()` so de-duplication runs in **one** place per batch.
3. **Background safety poll:** A slow `120000` ms (`120` s) `SAFETY_POLL_MS` timer runs in the background solely as a backstop if a push frame is missed between reconnects.
4. **Keepalive & earned backoff reset:** Keepalive pings run every `30` s (`pingIntervalMs`). Failed connects back off exponentially using `min(maxBackoffMs, 1000 * 2**min(attempts, 5))` (default cap `30000` ms, configurable via `CHAOS_RELAY_WS_MAX_BACKOFF_MS`). The backoff counter resets **only** after a socket stays open for `STABLE_UPTIME_MS` (`30000` ms), so an accept-then-immediately-drop relay receives full exponential backoff rather than hammering at a flat 2-second floor.
5. **Auth recovery:** Repeated handshake failures that close before opening trigger `onAuthFailure`, which re-registers with the stored ECDSA keypair to mint a fresh session API key without losing the identity.

### WebSocket upgrade authentication (`CHAOS_RELAY_WS_AUTH`)

The `/ws` upgrade handshake is authenticated with the bearer `apiKey` (not ECDSA headers). `CHAOS_RELAY_WS_AUTH` controls how it is sent:

| Mode | Behavior |
| --- | --- |
| `query` *(default)* | Sends `?token=<apiKey>` in the upgrade URL. **Why default:** the canonical CHAOS relay's `/ws` handler reads `url.searchParams.get("token")` and rejects connections without it (`401`); changing the default would silently downgrade every session to the 120s safety poll. Logs one warning per connection lifecycle because URL query parameters reach proxy and access logs. |
| `header` | Sends `Authorization: Bearer <apiKey>` in the Node WebSocket upgrade `{ headers }` init and keeps the credential out of the URL (`toWsUrl` never embeds credentials). Use this once your relay server accepts an upgrade `Authorization` header. If a runtime rejects the `headers` init option, the error log explains how to switch back rather than masking it as a dead key. |
| `both` | Sends both the `Authorization` header and `?token=` query parameter, useful during server migrations. |

Unrecognized `CHAOS_RELAY_WS_AUTH` values emit a warning naming the fallback and use `query`. `/chaos-relay status` and `/chaos-relay doctor` report both the active mode and whether the key travels in the URL.

---

## Cursor, de-duplication & debounced persistence

[`MessagePoller`](../poller.ts) and [`DebouncedStateWriter`](../state-writer.ts) maintain resume state in the `<config>.state` side-car:

- **Cursor + de-dup set together:** `since` tracks the newest delivered message timestamp (compared by parsed instant via `Date.parse`, never lexicographically, so fractional seconds and UTC offsets order properly). `seen` keeps up to `1000` message IDs (`SEEN_MAX`), trimming to the newest `500` (`SEEN_KEEP`), filtering out the relay's 5-minute on-connect replay window and catch-up overlaps.
- **Coalesced writes:** Rather than rewriting disk on every WebSocket frame, `stage()` batches updates and flushes at:
  1. **Drain edge** of the serialized `deliveryQueue` (when `inFlightBatches.size === 0`, one write covers an entire burst);
  2. **2-second safety interval** (`DEFAULT_FLUSH_INTERVAL_MS = 2000`);
  3. **Synchronous flush on profile switch or `session_shutdown`** (`releaseStateWriter(true)`);
  4. **Urgent hand-back writes (`stageUrgent`)** when a batch is requeued.
- **Hard-kill trade-off (`SIGKILL` / power loss):** A kill before the 2-second flush can leave the last window unpersisted, causing the relay to replay already-seen messages on restart. Conversely, a kill during a slow attachment download after `accept()` has already flushed (at the 2s interval) but before `sendUserMessage()` completes can drop that batch. Both windows are bounded by a few seconds.

### Session replacement & synchronous hand-back

Inbound background delivery is bound to a single pi extension runtime (`ExtensionAPI`):

- On `/new`, `/resume`, or `/fork`, pi disposes the old session (invalidating the extension instance so later `pi.*` calls throw a stale-session error). On `/reload`, pi loads a fresh module instance while the old context must stop.
- At `session_shutdown` (which pi awaits *before* creating the replacement instance), `requeueInFlight()` synchronously hands every accepted-but-undelivered batch in `inFlightBatches` back to `MessagePoller.requeue()`: it removes those message IDs from `seen`, rewinds `since` to **1 second before** the batch's earliest timestamp (never forwards), and flushes urgently to `<config>.state` so the replacement session's `session_start` reads the rewound state reliably without racing slow attachment downloads.
- Any in-flight `pollRaw()` or `deliverToAgent()` re-checks `runtimeReplaced` after awaiting the relay or hydration, immediately before `accept()` or `pi.sendUserMessage()`, preventing a superseded runtime from advancing the cursor past undelivered messages.

---

## Inbound message validation, framing & attachments

Because the relay forwards channel payloads as-is without signing WebSocket frames or HTTP `/messages` bodies, [`inbound-message.ts`](../inbound-message.ts) enforces a strict boundary inside `MessagePoller.accept()` (while `ws-client.ts` enforces the raw frame size cap before `JSON.parse` and runs the parser as a verdict-only check so repair warnings fire once in `accept()`):

### Drop vs. repair rules

| Condition | Action | Notes |
| --- | --- | --- |
| Raw WS frame or HTTP response body `> 5 MiB` (`5 * 1024 * 1024` bytes, `MAX_CONTROL_PLANE_BYTES`) | **Dropped** | Enforced pre-`JSON.parse` on WS and via `readBoundedBytes` on HTTP so push and poll share identical caps. |
| Missing/mistyped required field or non-ISO-8601-with-zone `timestamp` (`YYYY-MM-DDTHH:mm:ss(.sss)?(Z\|±HH:MM)`) | **Dropped** (`WARN: dropped an inbound message: <why>`) | Never half-delivered; rejected message ID is remembered in `seen` so relay replays stay silent. |
| Missing `timestamp` | **Delivered** | Allowed through, but never advances the resume `since` cursor. |
| Unknown `channelType` outside `webhook\|telegram\|discord\|email\|slack` | **Delivered** + logged | Reported once within log budget rather than silently discarding future relay channel types. |
| `content` `> 256 KiB` (`262144` bytes, `MAX_INBOUND_CONTENT_BYTES`) | **Truncated** | Emits out-of-band note `[chaos-relay: content truncated at 262144 bytes, from <n> bytes]`. Truncated messages are **never** accepted as approval answers (`approvals.settle` rejects them). |
| Attachments `> 3` (`MAX_INBOUND_ATTACHMENTS`) or unusable descriptors, filenames `> 200` chars (`MAX_INBOUND_FILENAME_CHARS`) | **Repaired** | Keeps first 3 valid attachments, clips long filenames, and adds `[chaos-relay: <n> attachments not delivered (…)]` to `inboundMeta.notes`. |

- **3-per-kind log budget (`frameIssueLimiter`):** To prevent a broken or hostile relay from flooding `~/.pi/agent/logs/chaos-relay.log`, the extension logs the first **3** occurrences of each issue `code`; the **4th** appends `(further "<code>" occurrences are not logged)` and suppresses that code for the remainder of the session while other issue codes still log.
- **`inboundMeta` isolation:** Repair notes are kept out of the sender's `content` string and rendered only by `formatMessagesForAgent()`. That guarantees `ApprovalQueue.settle()` evaluates only what the sender wrote — a reply that carried an unusable attachment still answers an approval, and a sender cannot inject fake `[chaos-relay: …]` lines to trick the matcher.

### Prompt fencing & reply context

[`formatMessagesForAgent`](../poller.ts) formats each delivered batch into a `followUp` user message:

- **Per-batch CSPRNG fence:** Every batch generates an unguessable 12-byte random hex token (`--- chaos-relay message <24-hex> ---`) before and after each message block, with JSON-quoted envelope fields (`id=`, `channel=`, `channelId=`, `from=`, `at=`) immediately after the opening fence. Remote senders control both their display name and body, so the random fence and JSON escaping prevent spoofing a second envelope or sender.
- **Reply threading context:** When an inbound message replies to an earlier message (e.g., Telegram reply-to, including photo captions when no text exists), a `[In reply to message id="…" from "…": "…quoted text…"]` line appears **before** `content` (channels supplying only an ID emit `[In reply to message id="…"]`). Quoted text is capped at **256 Unicode characters**; longer quotes append `… (truncated; original length: <n> characters)`. Always pass the *inbound* message's `id` — not the quoted ID — as `replyTo` in `relay_reply`.

### Inbound attachments ([`inbound-attachments.ts`](../inbound-attachments.ts))

- Downloaded through an ECDSA-signed, user/message-scoped relay endpoint (`Cache-Control: no-store`, bounded at `5 MiB`).
- Saved under `$XDG_RUNTIME_DIR/pi-chaos-relay-inbound-<uid>` (falling back to `<tmpdir>/pi-chaos-relay-inbound-<uid>`) in owner-only `0700` directories with opaque hashed subdirectories and `0600` exclusive (`wx`) files.
- Supported **PNG / JPEG / GIF / WebP** images pass magic-byte verification and are injected directly into pi's image context when the active model supports images (if a text-only runtime rejects image content, delivery automatically retries as text with the private file paths intact).
- Per-file failures attach a note without dropping the text message. Stale local attachment directories older than **24 hours** (`MAX_ATTACHMENT_AGE_MS`) are cleaned up at `session_start` and hourly thereafter.

---

## Outbound replies & server resolution semantics

- `relay_reply` uses the live WebSocket when connected and falls back to signed HTTP `POST /reply` on socket absence/timeout — **except** on a deterministic channel refusal (`ok: false` on WS or HTTP `400`), which never falls back and surfaces `relay_reply: REFUSED by relay — <reason>. Nothing was sent.`
- Every HTTP request in [`relay-client.ts`](../relay-client.ts) enforces `DEFAULT_TIMEOUT_MS = 15000` ms via `AbortController` so a stalled relay cannot hang the agent.
- **Resolution vs. delivery:** Relay `ok: true` means the relay resolved the target channel against your registered channels and stored/queued the response. Actual delivery to Telegram, Discord, or SMTP occurs server-side (`reply-format.ts` logs and reports this distinction explicitly).

---

**Related:** [Configuration & profiles](configuration.md) · [Security & tool approvals](security-and-approvals.md) · [Development & known gaps](development.md)

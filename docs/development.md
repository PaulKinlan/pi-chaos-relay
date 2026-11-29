# Development & Known Gaps

Validation gates, local relay testing, and known limitations for contributors working in `pi-chaos-relay`. See [AGENTS.md](../AGENTS.md) and [CLAUDE.md](../CLAUDE.md) for the authoritative contributor rules (version bumping, doc-sync checklist, and runtime invariants).

## Validation gates

Run both gates before every commit:

```bash
npm ci                                                     # installs typescript + typebox + pi types
npx tsc --noEmit -p tsconfig.json                          # type-check against pi types
npm run check:version -- --base refs/remotes/origin/master # strict version consistency check
npm test                                                   # runs pretest version gate + node --test over test/*.test.ts
```

- **`npm ci` before `tsc`:** `npx tsc --noEmit` requires the `typescript` devDependency; without `node_modules` installed, `npx` attempts to download the unrelated `tsc` npm package and fails. `npm test` needs no install for standalone unit suites, while `test/index.test.ts` imports `typebox` and `@earendil-works/pi-coding-agent` types.
- **Version consistency (`pretest` and `check:version`):**
  - `package.json`, `package-lock.json`'s top-level `version`, and `package-lock.json`'s `packages[""].version` must always agree.
  - Against the default branch (resolved via fully qualified `refs/remotes/origin/master` so a local `origin/master` branch cannot shadow it), the version must not move backwards. In shallow, single-branch, offline, or remote-less checkouts, the `pretest` wrapper falls back to `HEAD` and states explicitly which half it skipped; `npm run check:version -- --base <ref>` requires the ref and fails closed if unresolvable or ambiguous.
  - Per [AGENTS.md](../AGENTS.md), commits touching shipped code must bump `package.json` `version` (semver) in the same commit; pure doc-only or test-only commits may keep the version unchanged.

### Fast iteration gate (`npm run test:fast`)

```bash
npm run test:fast                  # npx tsc --noEmit + version gate + affected unit tests
npm run test:fast -- --dry-run     # print selection plan and commands without executing
npm run test:fast -- --base <ref>  # diff against <ref> instead of default branch
```

- `npm run test:fast` (`scripts/fast-gate.ts`) always runs the whole-tree typecheck and version gate, then narrows unit tests using the explicit `MODULE_TESTS` reverse-dependency map (verified against the live import graph by `test/fast-gate.test.ts`).
- **What `test:fast` does NOT cover:** `test/index.test.ts` (the ~3,000-line integration suite) is excluded from affected mode. Changes to `index.ts`, `package.json`, `package-lock.json`, `tsconfig.json`, anything under `test/`, unmapped paths (including docs/skills), unreadable change lists, or unresolvable default bases automatically fall back to the **full** suite. `test:fast` is for local iteration only — landing requires the full `npx tsc --noEmit && npm test` gate.
- **Coverage markers:** Every run prints line-anchored markers for fleet tooling:
  - `fast-gate: running: <suite>` (printed *before* execution)
  - `fast-gate: passed: <suite>` / `fast-gate: failed: <suite>`
  - `fast-gate: unknown: <reason>` (when a whole-tree check fails before dispatching suites)

---

## Local integration testing

To test against a local CHAOS relay server (`~/chaos/packages/server`):

```bash
# In ~/chaos/packages/server:
deno task start   # with --unstable-kv

# Launch pi pointing at loopback (plaintext http:// allowed without opt-in):
CHAOS_RELAY_URL=http://localhost:8787 pi
```

- Loopback (`localhost`, `127.0.0.0/8`, `[::1]`) permits plaintext `http://` without `CHAOS_RELAY_ALLOW_INSECURE_HTTP=1`.
- Pointing at a LAN relay over plaintext `http://` requires `CHAOS_RELAY_ALLOW_INSECURE_HTTP=1`; prefer `https://` (even a self-signed certificate on a private network keeps the bearer key off the clear wire).

---

## Known gaps & future work

- **Locked profile leaves the losing session without relay delivery:** Profile collisions fail closed and refuse to connect instead of auto-minting an identity (see [Profile locking & collision refusal](configuration.md#profile-locking--collision-refusal)), leaving the losing session idle until the holder closes or you set `CHAOS_RELAY_PROFILE`. Note also that the lock check currently runs at `session_start` (and on profile switches), so a second instance racing before provisioning is prevented by atomic `wx` creation, while an unexpected later lock change isn't re-polled mid-session.
- **Reply-ack log nuance on HTTP fallback:** The WebSocket reply path logs explicitly that `ok` means *resolved + stored, not delivered* (`index.ts`), whereas the HTTP fallback log line prints a briefer `ok=`. (Both paths share `formatReplyConfirmation` for the tool result returned to the agent/TUI.)
- **Server response & WebSocket frame signing:** The client enforces TOFU pinning on the relay's `serverPublicKey` during registration, but WebSocket frames and HTTP `/messages` responses are not yet signed by the relay server, so inbound frame/response integrity relies on TLS transport security rather than server signatures. (Outbound request signing — protecting against API key theft — is fully implemented.)
- **Email channel relay dependency:** Email registration depends on server-side `CHAOS_EMAIL_DOMAIN` and an outbound/inbound email provider (such as Resend) configured on the relay.

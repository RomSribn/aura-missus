# AURAF-0007 — Real chat backend (Chatwoot-backed)
Type: technical
Status: in-progress
Priority: P1
Source spec: AURAI-0002, AURAD-0001, AURAD-0002, AURAD-0003

## What

Replace the in-memory chat simulation with a real backend: an Aura
backend-for-frontend (BFF) fronts Chatwoot as an internal "agent desk", so a
user's message reaches a real human chatter and the chatter's reply comes back
live and as a push. Free chat is the baseline; paid fixed-minute sessions layer
on behind a flag.

## Scope

| # | Src | Own | App | UI | BE | Del | Item |
|---|-----|-----|-----|----|----|-----|------|
| AURAF-0007-001 | spec | ✓ | ✓ | ✗ | ✓ |   | Message an advisor and reach a real human chatter |
| AURAF-0007-002 | spec | ✓ | ✓ | ✗ | ✓ |   | Get the chatter's real reply live, and as a push when the app is backgrounded |
| AURAF-0007-003 | spec | ✓ | ✓ | ✗ | ✓ |   | Chat history persists across restarts and devices (one durable thread per advisor) |
| AURAF-0007-004 | spec | ✓ | ✓ | ✗ | ✓ |   | Start a free chat from the advisor profile; see persona-level presence + typing |
| AURAF-0007-005 | dev  | ✓ | ✓ | ✗ | ✗ | ✗ | Retire the in-memory chat simulation (canned replies / 1.5s timers) |
| AURAF-0007-006 | spec | ✓ | ✓ | ✓ | ✓ |   | Book a paid session as a fixed minute-block ("Book now"), prepaid from the wallet, with red start/finish markers |
| AURAF-0007-007 | spec | ✓ | ✓ | ✓ | ✓ |   | Near the end, extend / book another block; end a session early (block non-refundable) |
| AURAF-0007-008 | spec | ✓ | ✓ | ✓ | ✓ |   | Top up and see the USD wallet balance (wire the existing Top Up sheet to the real wallet) — the credit itself stays the BFF stub until a PSP |

Rows 006–008 ship behind the `billing_enabled` flag (`AURAD-0002`); **v1 launches
with 001–005 only (free chat)** — owner-ratified 2026-07-09 — enabling paid
sessions later with no migration.

## NOT in scope

- **The Chatwoot dashboard & chatter tooling** (canned responses, inline
  translation, per-shift paid-minute reporting) — Chatwoot config + ops, not our
  app to build.
- **Payment-provider (PSP) integration** for real top-ups — a separate feature;
  this only wires the wallet + Top Up UI to the backend.
- **Scheduling a session for later** — sessions start immediately only
  (`AURAD-0002/0003`).
- **Voice / video calls** and **automated bot first-line replies** (Agent Bot
  automation is an optional later add).
- **Chatter provisioning automation (O6), instance topology (O7), identity
  merge / retention (O5)** — decided/handled outside this feature.

## Context

- **Architecture = `AURAI-0002` Option B (BFF proxy).** The app talks only to
  our backend (every call authenticated by the Firebase ID token). The backend
  holds a Chatwoot **User access token** (server secret), drives the Application
  API on a **`Channel::Api`** inbox (contact upsert with `identifier = Firebase
  UID`; user messages as `message_type: incoming`), receives agent `outgoing`
  replies via the **api-inbox `webhook_url`** (verify `X-Chatwoot-Signature`,
  filter `outgoing` + non-private), and pushes to the phone via **FCM** + its own
  store. A **reconciliation poll** (`GET …/messages` after last id) covers the
  webhook's no-retry / no-ordering gaps.
- **Implements the decisions:** `AURAD-0001` (advisor = persona, pool of chatters,
  identity hidden, persona-level presence/typing), `AURAD-0002` (free chat +
  paid fixed-minute sessions vs a prepaid USD wallet, `billing_enabled` flag),
  `AURAD-0003` (one durable rolling conversation per (user, advisor), tagged
  `custom_attributes.advisor_id`; sessions are windows inside it; inbox keeps
  `lock_to_single_conversation` OFF, BFF owns dedupe).
- **App-side changes:** replace `features/chat` `ChatProvider` (in-memory,
  canned replies) with a real backend client; add `@react-native-firebase/
  messaging` (FCM — currently only Firebase app+auth are installed); add the
  REST/realtime client (`shared/api` is Firebase-only today). The app's
  per-`advisorId` thread maps 1:1 to a backend conversation.
- **Backend (stack = O3, undecided):** app-facing REST + realtime/push; Chatwoot
  token vault; webhook receiver; session + wallet ledger (append-only; blocks
  non-refundable per `AURAD-0002`); FCM sender; session state pushed back to
  Chatwoot as conversation
  `custom_attributes` so chatters see the live meter, and session start/finish
  posted as activity lines into the conversation.
- **Depends on:** O3 (stack, `AURAD-0004`) ✓ and O7 (self-host + topology,
  `AURAD-0005`) ✓ are resolved — implementation is unblocked. A PSP choice gates
  real top-ups; O5 (identity / retention) + O6 (chatter provisioning) are
  production-hardening follow-ups.
- **Cut into `AURAT` tasks (2026-07-10, see `brain/tasks/`):** v1 free chat =
  **AURAT-0004** bff-foundation (**done 2026-07-11** — NestJS/Prisma 7
  foundation, Firebase guard, idempotent Chatwoot provisioning, on `develop`
  @ `24e6727`) → **AURAT-0005** messaging-and-delivery (**done 2026-07-11** —
  BE of items 001–003: send/history REST, id-ordered message store, HMAC
  webhook receiver, 60s reconciliation poll, WS gateway + data-only FCM +
  device registry; live-verified against dev Chatwoot in the manor —
  send→dashboard and reply→webhook→history; persona presence/typing deferred
  to 0006 planning) →
  **AURAT-0006** app-real-chat-client (**done 2026-07-13, owner-approved**
  — app on the real BFF: REST send/history + WS live events + FCM/notifee
  persona push, sim deleted, `@aura/contracts` v0.2.0 shared; Android
  device e2e passed incl. push + notification-tap deep link; iOS/APNs leg
  deferred; persona presence/typing emission split out as **AURAT-0009**).
  **v1 free chat — items 001–005 — is complete** (004's live
  presence/typing landed with AURAT-0009 — see below). Behind the
  `billing_enabled` flag: **AURAT-0007** wallet-and-topup and **AURAT-0008**
  paid-sessions. Dependency chain: 0004 → 0005 → 0006; 0004 → 0007;
  {0005,0006,0007} → 0008.
- **AURAT-0007 BE side (2026-07-11):** wallet + append-only ledger in the BFF
  Postgres (`wallets` / `ledger_entries`, signed cents, `balance == Σ ledger`
  transactional invariant), `GET /v1/wallet`, idempotent stubbed
  `POST /v1/wallet/top-ups` (PSP pending; refused in production), all behind
  `BILLING_ENABLED=false` (routes 404). Item 008's BE ✓ = this API; the App
  column stays for the Top Up sheet wiring (app manor, contract in
  `src/contracts/wallet.ts` → `@aura/contracts`).
- **AURAT-0008 BE side (2026-07-11):** paid sessions in the BFF — `sessions`
  module + `advisors` price table (D1: DB is the price authority; unregistered
  advisor = not bookable, no default price), booking with an up-front
  transactional debit (`minutes × price`, SESSION_CHARGE ledger entries, same
  `SELECT … FOR UPDATE` discipline), one-ACTIVE-per-conversation partial
  unique index, delayed meter finish job + 60s sweep backstop (BullMQ
  `sessions` queue), extend = same window/new charge, early end forfeits
  (non-refundable), start/finish activity lines through the sealed adapter
  stored as `system` messages (history + WS/FCM fan-out from the store),
  live state + paid minutes mirrored to conversation `custom_attributes`,
  display-only pricing endpoint. All behind `BILLING_ENABLED` (404 off).
  Items 006/007 BE ✓ = this API. **App column pending AURAT-0006**: markers
  rendered red in the app and no-session-UI-when-flag-off are app-manor
  acceptance, not verifiable here.
- **App side of P1 = AURAT-0010 (2026-08-04, app manor).** The tail AURAT-0008
  parked (it named AURAT-0006, which had already closed) grew into the full
  P1 UI: a new `features/paid-session` slice — block picker driven by the
  pricing endpoint, wallet pre-check, booking with a client `idempotencyKey`
  kept across retries, a countdown *derived from `endsAt`* (no server ticks),
  the near-end extend prompt as a state of the session bar, early finish
  behind an explicit forfeit warning — plus red markers rendered from the
  `direction: 'system'` messages the BFF already stores, a new
  `entities/wallet` (real Profile balance + the stub top-up), and a client
  `BILLING_ENABLED` flag that hides all of it. **`@aura/contracts` v0.3.0**
  aligned session/wallet to the as-built BFF and added `'system'` +
  `session.updated` — without it a single marker in history breaks the app's
  history parse, so the flag must not be enabled anywhere before this ships.
  Items 006/007 complete; 008's App/UI ✓ too, with the credit still the BFF
  stub until the PSP feature.
- **AURAT-0009 BE side (2026-08-05, BFF manor) — item 004's BE ✓, the last v1
  gap.** The BFF now emits the two persona-level WS events the app already
  handled: `typing.update`, translated from Chatwoot `conversation_typing_on/off`
  on the existing HMAC receiver (which turned out to already *receive* them and
  204 them — for a `Channel::Api` inbox Chatwoot posts every event to the inbox
  `webhook_url`, so no Chatwoot config was involved), and `presence.update` from
  polled inbox agent availability. Both WS-only and never stored — they carry no
  content and mean nothing stale. Two source-verified facts shaped the design:
  Chatwoot fires `typing_on` **once per burst** and never refreshes it (so the
  45s TTL is a lost-`typing_off` safety net, not a heartbeat — the ~10s
  originally sketched would have hidden a live indicator), and there is **no
  availability webhook** (hence the 30s poll). Presence is inbox-wide in v1: per-
  persona teams are not deployed and one pool answers every persona, which is the
  alternative `AURAD-0001` itself names. The chatter's identity (`user`, with
  their email) is never read at the seam. **No app changes** — `AURAT-0006`'s
  graceful fallback simply stopped being the fallback. Deliberately deferred with
  the reasons recorded in `TECH-DEBT` #11–13: the `@aura/contracts` migration
  (v0.3.0 lacks the BFF-only shapes), `GET /v1/conversations` (repository half
  built for presence fan-out; the endpoint needs an app-side contract decision),
  and per-persona presence.
  `GET /v1/conversations` shipped later in `AURAT-0236` (contracts `v0.37.0`, prod
  2026-12-10; the web adopts it in `AURAT-0237`, the app in a task of its own).

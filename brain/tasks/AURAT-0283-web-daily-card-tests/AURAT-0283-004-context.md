# AURAT-0283-004 — context

## Cause — the test, not the code

- `use-daily-card.test.tsx` hard-codes "today" as `'2026-12-15'` — the day `AURAT-0279` wrote it — in the read's answer, the guest card and the claim's answer.
- `useDailyCard` reads the card again when `localDateIn(serverNow(), tz) !== data.localDate` (`AURAT-0137`: a tab open across midnight). Since 2026-12-16 00:00 every answer in the test is "yesterday's card", so the hook does what it should: one more `daily` read (`calls` = `['daily','daily']`, `['claim','daily']`) and the read's card (STAR) replaces the claimed one (SUN). Exactly the four failures; the fifth test (guest) reads nothing.
- Proof: the same file with the clock pinned (`vi.useFakeTimers({ toFake: ['Date'] })`) — at 2026-12-15T12:00Z 5/5 pass, at 2026-12-16T12:00Z the same 4 fail. Changing `TZ` cannot bring it back (13:05 UTC — the 16th in every zone).
- Prod: not affected. In prod the server answers with the real day; a card of a past day being re-read is the intended behaviour of `AURAT-0137`.
- Whole suite on `e4628f1`: 4 failed | 2952 passed — only this file. Other tarot tests with fixed dates (`use-claim-guest-card`, `guest-card`) do not compare with the clock (the TTL is counted from `Date.now()` at save).
- House pattern for pinned time: `vi.useFakeTimers({ toFake: ['Date'] })` + `vi.setSystemTime(NOW)` (`ad-consent.test.ts`, `advisors.test.tsx`).

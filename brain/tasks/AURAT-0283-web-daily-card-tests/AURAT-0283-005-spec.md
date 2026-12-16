# AURAT-0283-005 — spec

Type: task (test-only fix), no feature file. Status: draft — waiting for the owner via the manor.

## Change — one file: `src/entities/tarot/model/__tests__/use-daily-card.test.tsx`

1. Pin the clock for the file: `NOW = 2026-12-15T12:00:00Z`; `beforeEach` → `vi.useFakeTimers({ toFake: ['Date'] })` + `vi.setSystemTime(NOW)`; `afterEach` → `vi.useRealTimers()`. Only `Date` is faked — RTK Query and `waitFor` keep real timers (as `ad-consent.test.ts`).
2. "Today" in the test is not a literal: `TODAY = localDateIn(NOW.getTime(), deviceTimeZone() ?? null)` — the day the hook itself will compute, in whatever zone the machine runs (noon UTC is the 15th in most zones, the 16th in UTC+12…+14). Every `'2026-12-15'` becomes `TODAY`.
3. Test names and assertions unchanged — the tests keep saying what `AURAT-0279` meant.

## Not in this task

- No change to `use-daily-card.ts` or any prod code.
- Optional, not done unless the owner says: an explicit test "the claim's card is of a past day → today's card is read" (the behaviour the broken tests hit by accident).
- slave-1 (`AURAT-0282`) files untouched.

## Check

`npm run lint`, `npm run typecheck`, `npm test` (whole suite green), plus the file run with the clock at 2026-12-16 / 2027-01-01 to show the date no longer matters.

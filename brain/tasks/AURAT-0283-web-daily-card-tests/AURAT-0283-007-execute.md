# AURAT-0283-007 — execute

Date: 2026-12-16 · slave-2 · `feature/AURAT-0283-web-daily-card-tests` (from develop `e4628f1`). Staged, not committed.

## Changed — one file

`src/entities/tarot/model/__tests__/use-daily-card.test.tsx` (+20 −8), as spec `005`:

- `NOW = 2026-12-15T12:00:00Z`; `beforeEach` → `vi.useFakeTimers({ toFake: ['Date'] })` + `vi.setSystemTime(NOW)`; `afterEach` → `vi.useRealTimers()`. Only `Date` is faked — RTK Query and `waitFor` keep real timers.
- `TODAY = localDateIn(NOW.getTime(), deviceTimeZone() ?? null)` — the day the hook computes, in the machine's zone; all 7 `'2026-12-15'` → `TODAY`.
- Test names and assertions unchanged. No prod code touched; slave-1 (`AURAT-0282`) files untouched.

## Checks

- `npm run lint` (eslint + steiger) — no problems. `npm run typecheck` — clean. Prettier — the changed file only, clean.
- `npm test` — 181 files, 2956 tests passed (develop `e4628f1`: 4 failed | 2952 passed).
- The machine's clock does not matter any more: a probe copy of the file with the clock faked from the start (scratch file, deleted) —
  new file: 5/5 at 2026-12-16T13:00Z and 2027-01-01T00:30Z, each in UTC, Europe/Kyiv, Pacific/Kiritimati (UTC+14 — `TODAY` is the 16th) and Pacific/Pago_Pago (UTC−11);
  old file under the same probe: 5/5 at 2026-12-15, 4 failed at 2026-12-16 and 2027-01-01 — the probe reproduces the bug.

## Open

Nothing. Next: the manor's review → commit → merge gate (owner).

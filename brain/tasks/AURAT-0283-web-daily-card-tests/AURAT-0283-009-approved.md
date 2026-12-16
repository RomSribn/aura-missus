# AURAT-0283-009 — Approved (web)

Date: 2026-12-16 · Manor `manor-1d`. Status: done.

The owner's acceptance is the same answer as `008`: «Влить и закрыть (Recommended)» — commit in the slot, `wts-finish` into develop, acceptance and `wts-release slave-2`.

- Cause: the four `use-daily-card` tests had "today" written as `'2026-12-15'`; from 2026-12-16 the hook (correctly, `AURAT-0137`) re-read the card. Prod not affected.
- Fix: aura-web `00c44d5` — the clock pinned, "today" computed with `localDateIn` in the machine's zone. Suite 2956/2956 green; the file independent of date and zone (`007`).
- Reaches web main with the next release; nothing to verify on the site.

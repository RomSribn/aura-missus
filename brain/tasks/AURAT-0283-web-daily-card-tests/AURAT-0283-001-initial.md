# AURAT-0283-001 — initial

Date: 2026-12-16 · Slave: veb slave-2 · Branch: `feature/AURAT-0283-web-daily-card-tests` (from develop `e4628f1`) · ID minted in aura-app-manor.

## Owner's decision (verbatim)

Manor asked: «На develop веба уже падают 4 теста карты дня (use-daily-card, похоже, зависят от текущей даты; на сайт не влияют, но прогон красный). Завести на них отдельную задачу?»
Owner: «Отдельной задачей (Recommended)» — option text: «AURAT-0283, свободный слот веба: найти причину и починить тесты.»

## Brief from the manor (coordinator `manor-1d`; not the owner's words)

- Failing on develop `e4628f1`, `src/entities/tarot/model/__tests__/use-daily-card.test.tsx`:
  «signed in, no guest card in the tab: today's card is read at once», «a guest card in the tab: claimed first…»,
  «the claim fails: today's card is read after it», «the session and two screens claim at once…».
- Slot AURAT-0282 (slave-1) saw an extra `daily` request and another day's card — looks date-dependent (today 2026-12-16). Fails 4/4 in slave-1 too.
- First establish the cause: test depends on date / time zone, or a bug in the daily-card code (then it may touch prod — tell the manor at once).
- Do not touch slave-1 (AURAT-0282) files.

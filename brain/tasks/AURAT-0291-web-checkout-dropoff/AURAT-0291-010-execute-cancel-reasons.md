# AURAT-0291-010 — Причины `/cancel` (контракты v0.50.0)

Дата: 2026-12-17. B+C (`d5e77c4`) влиты отдельно — develop `1866f88` (владелец «Влить, веб на прод
(Recommended)»; web-dev смоук 31/31, прод — манор). Ветка перемотана на `1866f88`, сверху два коммита:
`a31f3cd` — пин контрактов, `b97b72c` — причины.

## Пин

`package.json` / `package-lock.json`: `@aura/contracts` `#v0.49.0` → `#v0.50.0` (lock: `5cb5c11`).

## Что шлёт веб

`POST /v1/wallet/top-ups/card/:paymentId/cancel` всегда с телом-объектом `CardTopUpCancelRequest.parse({ reason })`
(никогда пустое тело с `Content-Type: application/json`). Причина — где закрывается попытка:

| Причина | Где |
|---|---|
| `amount` | новая сумма (эффект суммы в `use-card-session.ts`); сумма стала не нужна (баланс покрывает и т. п.) — по умолчанию |
| `closed` | размонтирование шторки / полосы (×, Esc, ушёл из чата) |
| `handoff` | полоса отдаёт сессию шторке продления («Extend» в шапке) |
| `window` | окно продления пробы кончилось, оплата не в пути — **новое**: раньше сессия полосы оставалась открытой до ухода из чата или 60 мин |
| `ttl` | свой таймер веба (60 мин) |
| `load_failed` | Stripe.js / Elements не загрузились (`fail`) |
| `stale` | ответ старта пришёл, когда попытка уже не нужна |
| `returned` | возврат на `/checkout?cancelled=1` (hosted / банки, bfcache) — `settle-top-up.ts` |

Протянуто: `TopUpProvider.cancel(paymentId, reason)` → `card-provider` → `useCancelCardTopUpMutation({ paymentId,
reason })`; `letGo` (почему закрыть, когда сумма не нужна) — `useCardSession` ← `useCardCheckout` ← `useCardTopUp` ←
`useExtensionPayment(sessionId, onDone, cardWanted, windowOpen)` (`letGoOf`: `handoff` / `window` / `amount`); полоса
передаёт `windowOpen = open`. Фейковый провайдер причину игнорирует.

## Тесты

- `card-top-up-api.test.tsx` — тело `{ reason: 'window' }`, POST на `…/cancel`;
- `card-provider.test.ts` — причина уходит в BFF;
- причины в существующих сценариях: `psp.test.tsx` (`returned` ×4, `load_failed` ×2, `closed`, `amount`, `ttl`),
  `checkout-top-up.test.tsx` (`returned`), `top-up-sheet.test.tsx` (`amount`, `closed`);
- `trial-extension.test.tsx` — новые: конец окна с открытой сессией полосы → `window`; «Extend» в шапке поверх сессии
  полосы → `handoff`. «Платёж в пути в 0:00 держит полосу» — зелёный (сессия в пути не закрывается).

lint 0, typecheck 0, `npm test` 201 файл / 3219 тестов зелёные, build собран.

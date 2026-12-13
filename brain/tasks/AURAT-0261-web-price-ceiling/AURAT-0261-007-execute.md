# AURAT-0261-007 — Execute

Date: 2026-12-13. Ветка `feature/AURAT-0261-web-price-ceiling` (от develop `9e5a716`), всё в индексе, **не закоммичено**.

## Продление (`features/extend-session`)

- `api/extend-api.ts` — `ExtendArgs.expectedCostMinor: number | null` в тело (только не-null); на 409
  `SESSION_PRICE_CHANGED` инвалидируется `{ type: 'Session', id: sessionId }` → `getExtensionPricing` читается
  заново (без `Wallet`, ответ манора §5.1); 402 → `Wallet`, как было.
- `lib/failure.ts` — `failureOf(status, code?)`: код `SESSION_PRICE_CHANGED` → `'priceChanged'` раньше статуса.
- `lib/error-line.ts` — `ExtendError` += `priceChanged`; деньги карты на балансе → `credited.priceChanged`
  (список таких ошибок — один источник `CREDITED_ERRORS`).
- `model/use-extend-session.ts` — `send(…, expectedCostMinor)`; цена выбранного блока из `extension-pricing`
  (`shownCostMinor`, null — блоки по ставке сессии посчитаны на клиенте); с баланса — при нажатии, картой —
  при `card.begin` (`cardExpected`, рядом с `cardConsent`). Ветка `priceChanged`: попытка забыта, ключ потрачен,
  строка ошибки; блоки не выключаются, шторка не закрывается. `ExtendOutcome.kind` += `priceChanged` (виджет
  смотрит только `extended`). Doc хука — абзац о цене.
- Строки `errors.priceChanged` / `credited.priceChanged` — en + 23 языка, **дословно** из
  `pay:error.priceChanged` / `pay:credited.priceChanged` (скопированы скриптом из файлов `pay`).
  **Дубль строк `pay` ↔ `extend-session`** — кандидат на общий namespace позже, не в этой задаче (манор).

## Гость (`features/book-session`)

- `lib/quote.ts` — `isRepriced`: тот же блок и `priced.costMinor > quote.costMinor`; doc `GuestQuote`,
  `use-guest-quote.ts`, `use-pay.ts` (`repriced`) — «дороже».

## Тесты

- `extend-session/lib/__tests__/failure.test.ts` — 409 с кодом → `priceChanged`, с другим кодом → `conflict`.
- `extend-session/lib/__tests__/error-line.test.ts` — `errors.priceChanged`, `credited.priceChanged` с суммой.
- `app/__tests__/extend-card.test.tsx` (`MOON_PRICED`, `$19.00`): та же цена — `expectedCostMinor: 1900`, продлено;
  ниже — сервер ответил 201 по $18.00, продлено без строки о цене; выше — 409, строка, `extension-pricing`
  перечитан, блоки не выключены, попытка не хранится, кнопка «Pay $19.50 & extend», второе нажатие — новый ключ
  и `1950`; карта: зачислено $9.00, продление 409 о цене — `credited.priceChanged`, в продлении `1900` от
  старта оплаты; сервер без `extension-pricing` — поля в теле нет.
- `test-support/top-up-bff.ts` — `extensionPricing` в возвращаемом `state` (тест меняет цену под шторкой).
- `book-session/lib/__tests__/quote.test.ts` — дороже `true`, дешевле / так же / другой блок `false`.
- `app/__tests__/guest-funnel.test.tsx` — своя цена $8.00 ниже котировки $10.00: строки нет, кнопка
  «Confirm & pay $8.00»; рост — существующий тест.

## Проверки

`npm run lint` (eslint + steiger) — чисто; `typecheck` — чисто; `npm test` — 156 файлов, 2662 теста, все зелёные;
`build` — ок. Контракты `v0.41.0` без бампа (в слоте переставлен `npm ci`: лежали `0.37.0`).

## Открыто

- Мёрж — **после** BFF `AURAT-0257` (develop и прод), по «да» владельца.
- Рантайм (bff-dev) — в маноре после мёржа: продление с Луной, поднятой пополнением картой в той же шторке.

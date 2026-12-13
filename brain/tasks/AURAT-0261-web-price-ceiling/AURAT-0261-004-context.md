# AURAT-0261-004 — Context

Сверено с develop `9e5a716` (места из брифа — на тех же строках, что и в `7e0c144`).

## Источники

- Спека BFF `AURAT-0257-005` §1, §4 (ветка aura-bff-manor slave-1; ревью манора пройдено, одобрена владельцем).
- BFF develop (aura-bff-manor manor): `sessions.service.ts:573` — продление уже принимает `expectedCostMinor`
  (`v0.40.0`, `AURAT-0248`); `prisma-sessions.repository.ts:486` — повтор по ключу отвечается **до** сравнения цены
  (`replaysExtend` сравнивает ключ и минуты, не цену).
- `@aura/contracts` `v0.41.0` (пин веба): `ExtendSessionRequest.expectedCostMinor` — есть (с `v0.40.0`),
  `SESSION_PRICE_CHANGED` — есть. Бамп не нужен.
- Слот держал `node_modules` с контрактами `0.37.0` (без поля) — переставлено `npm ci`, теперь `0.41.0`.

## Веб — как сейчас

**Продление** (`features/extend-session`):
- `api/extend-api.ts:51-55` — тело `{ minutes, idempotencyKey, consent? }`, `expectedCostMinor` не шлётся;
  `invalidatesTags` — только `Wallet` на 402.
- `getExtensionPricing` (`v0.40.0`) — цена блоков, как её спишет `extend`; `providesTags: ['Wallet', {Session, id}]`.
  Сервер без неё (404/409) — блоки по ставке сессии, считанные на клиенте (`blocksAtSessionRate`).
- `lib/failure.ts` — отказ только по статусу: 409 → `conflict` → читаются сессии: идёт — «столько времени нет»
  (`refused`, блок и длиннее выключены), кончилась — шторка закрывается. Кода причины не смотрит.
- `model/use-extend-session.ts` — `confirm` (с баланса) и `card.begin` / `card.extend` (после зачисления карты) идут
  через `send`; попытка (ключ + минуты) хранится до известного исхода (`attempt-store`); потерянный ответ —
  тот же блок и тот же ключ.
- `lib/error-line.ts` — строка ошибки; при деньгах карты на балансе — `credited.failed` / `credited.refused`.
- После успеха — сессия и баланс из ответа в кэш (`sessionUpdated`, `walletBalanceUpdated`), шторка закрывается.
  Котировка после успеха нигде не показывается.

**Бронь** (образец): `features/pay/lib/outcome.ts` — код `SESSION_PRICE_CHANGED` → `priceChanged` раньше статуса;
`entities/session/api/session-api.ts:133` — на этот код инвалидируется `Pricing` советника; `use-pay.ts` —
`setError('priceChanged')`, ключ потрачен, следующая попытка — новый ключ. Строки `pay:errors.priceChanged` и
`pay:credited.priceChanged` (24 языка).

**Гость после входа**: `features/book-session/lib/quote.ts:35-36` — `isRepriced` = тот же блок и `!==`;
`model/use-guest-quote.ts:39` → `repriced` → `use-pay.ts` показывает `priceChanged` один раз. Тесты:
`lib/__tests__/quote.test.ts`, `app/__tests__/guest-funnel.test.tsx` («a returning person’s own price is told»).

## Находки

- Строки брони подходят продлению дословно («The price has just changed. Nothing was charged — check the new price
  and confirm again.» / «…{{amount}} is on your balance — …»). Импортировать из `features/pay` нельзя (тот же слой) —
  ключи копируются в `extend-session` теми же словами во всех 24 языках.
- Путь `/checkout` для продления (`purpose: 'extend'`) только зачисляет и ведёт в чат — продление там не
  отправляется; задача его не касается.

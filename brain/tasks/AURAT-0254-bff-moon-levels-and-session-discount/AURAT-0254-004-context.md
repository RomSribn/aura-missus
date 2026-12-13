# AURAT-0254-004 — Контекст

Date: 2026-12-13.

## Код BFF (develop `c6acfaa`)

- Лестница — `LOYALTY_LEVELS` в `src/modules/loyalty/loyalty-policy.ts` (`level`, `key`, `name`, `thresholdMinor`,
  `pct`); та же таблица считает уровень. `name` — английское, для деска и бэк-офиса, на провод не идёт.
- `WalletLoyalty` собирается в одном месте — `LoyaltyService.walletLoyalty` (`loyalty.service.ts`); `undefined`, пока
  программа выключена (`LOYALTY_LAUNCHED_AT`), — тогда `loyalty` в кошельке нет.
- `stepDownAt = state.stepDowns[0]?.at ?? null` — значит `null` ровно тогда, когда `stepDowns` пуст.
- `Session` на проводе собирает одна функция — `toDto` в `sessions.service.ts`; её же отдаёт WS
  (`pushSessionUpdate`). `SessionRecord.discountKind` уже читается репозиторием (Prisma enum
  `FIRST_SESSION | CAMPAIGN | LOYALTY`, nullable), на провод не выходит. Пишется бронью один раз, продление не меняет.
- Сопоставления Prisma-enum → строка контракта (`first_session` / `campaign` / `loyalty`) сейчас нет: строки
  контракта появляются только в `BlockDiscount.kind` (`session-discount.ts`).
- OpenAPI — `src/contracts/openapi.ts`: схема `Session` (~стр. 430–470), `loyalty` в кошельке (~стр. 733–800, doc
  `stepDownAt` уже смягчён в `AURAT-0248-016`). README — разделы кошелька (`loyalty`, ~стр. 669) и сессий (~стр. 822).

## Контракты (`aura-contracts` `main` `f620034`, `v0.40.0`)

- `loyalty.ts`: `LoyaltyNextLevel { level, key, thresholdMinor, pct }` — ровно та форма, что нужна элементу `levels`.
  Doc `stepDownAt`: «Null only at level 0» — неверно (долг `AURAT-0248-016`).
- `session.ts`: `Session` без вида скидки. Прецедент необязательного поля — `question` (`.nullable().default(null)`,
  `v0.24.0`). `SESSION_DISCOUNT_KINDS = ['first_session','campaign','loyalty']`; `SessionPriceDiscount.kind` — нарочно
  `z.string()`, чтобы новый вид не ломал старый клиент.
- Выпуск — по памяти исполнителя: клон вне маноров, ветка → `main` + аннотированный тег → `npm install …#vX.Y.Z` в BFF.

## Противоречий нет

Бриф `001` и долг `AURAT-0248-016` совпадают. Один выбор формы — в спеке (`005`, §3): `discountKind` без `default(null)`.

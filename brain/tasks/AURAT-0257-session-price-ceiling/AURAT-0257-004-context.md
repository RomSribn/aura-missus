# AURAT-0257-004 — Context

Date: 2026-12-13

## Код BFF (develop `36aa433`)

- Сравнение — только в двух местах: `prisma-sessions.repository.ts:361` (`book`) и `:534` (`extendLocked`), оба
  `expectedCostMinor !== null && expectedCostMinor !== costMinor` → `PriceChangedError`. Оба — внутри транзакции,
  после замков (advisor → wallet), после повтора по ключу и проверок календаря, **до** проверки баланса и списания.
  Значит при меньшей цене баланс проверяется уже против неё, а повтор по ключу отвечается раньше сравнения (как сейчас).
- `PriceChangedError` → 409 `{code: session_price_changed}` — `sessions.service.ts` `toHttpError`. Других мест, где
  сравнивается цена, нет (grep по `src`).
- Скидка Луны: `loyalty.discountFor(user.id, now)` читается в сервисе **до** транзакции (бронь `sessions.service.ts`
  ~строка 401, продление ~561) — «факт леджера в этот момент». Пополнение, зачисленное до запроса брони, уже в нём.
  (Уточнение к брифу: не под замком, а перед транзакцией; на задачу не влияет.)
- Тексты-описания «differs» живут в: doc-комментариях `sessions.repository.ts` (`PriceChangedError`, два поля
  `expectedCostMinor`), описаниях 409 в `sessions.controller.ts` (бронь и продление), OpenAPI `src/contracts/openapi.ts`
  (два `expectedCostMinor`), README BFF — проверить.
- Тесты: `prisma-sessions.repository.spec.ts` — «refuses … not the one the client showed» (бронь: показано 500, цена
  1000 — рост, остаётся 409) и продление (показано 920, цена 1000 — рост, остаётся 409); «books/extends when the
  price shown is the price». `sessions.service.spec.ts` — проводка `expectedCostMinor` и маппинг в 409.

## Контракты (`aura-contracts`, main `b6f01ae`, тег `v0.41.0`, BFF пинит `#v0.41.0`)

- JSDoc `BookSessionRequest.expectedCostMinor`, `ExtendSessionRequest.expectedCostMinor`, `SESSION_PRICE_CHANGED`
  («no longer holds»), абзац README у `v0.24.x`-описания скидок («if the booking's own price differs…»).
- Правило версий README: SemVer по тегам, «breaking = major». Прецедент документационной версии — `v0.26.0`
  (публичные промокоды: поведение сервера поменялось, схем нет — minor, «Documentation only»). Патчи (`v0.5.1`,
  `v0.8.1/2`, `v0.9.1`) — исправления самого пакета.

## Согласия

- Тексты `booking-v1` / `now-v1` / `extension-v1` суммы не называют — списание меньшей суммы им не противоречит.

## Клиенты

- Аудит aura-web и aura-app (что показывают после брони/продления: ответ или котировку) — отдельным агентом на чтение,
  результат — в спеке §4.

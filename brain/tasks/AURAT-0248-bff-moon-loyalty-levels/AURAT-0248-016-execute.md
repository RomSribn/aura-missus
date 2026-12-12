# AURAT-0248-016 — Исполнение правок `015`

Date: 2026-12-13 · Status: **сделано в слоте, в индексе, не закоммичено**. Ждёт перепроверки манора и слова
владельца на коммит.

## Что сделано

1. **Повтор продления со скидкой** (`prisma-sessions.repository.ts`, `replaysExtend`):
   - `ledgerEntry.findUnique` теперь читает и `sessionExtension { sessionId, minutes }`;
   - повтор = `SESSION_CHARGE` той же сессии и тех же минут, по строке продления;
   - без строки — списание до миграции — прежняя сверка с полной ценой;
   - правило одно для `findExtendReplay` и для проверки внутри транзакции.

   Тесты:
   - продление со скидкой повторяется → `replayed: true` в обеих проверках, без списания;
   - ключ продления другой сессии или других минут → `IdempotencyKeyReusedError`, в обеих проверках.
2. **«Один запрос».** Комментарии в `prisma-loyalty.repository.ts`, `loyalty.service.ts` и в его тесте:
   постоянное число запросов (1 + 7 связей), не на человека.
   - **Отступление от спеки §1** («одним запросом, LEFT JOIN»): Prisma 7 без `relationJoins` читает связи
     отдельными запросами. N+1 нет, на `$queryRaw` не переписываем.
3. **`bounded` перенесён в `src/common/redis/bounded.ts`**, с нейтральной `RedisTimeoutError` («Redis did not
   answer within …ms») и тестом.
   - Пинг кошелька и `contact-attributes.enqueue` берут его оттуда.
   - Перевод зовёт общий `bounded` и сохраняет свою ошибку `TranslationStoreUnavailable`.
4. **`levelTimeline`:** `while` вместо `for` по изменениям суммы.
5. **Конец убывания** — в переменной `waneEnds`.
6. **`getExtensionPricing`** на неактивную сессию бросает `SessionNotActiveError` через общий маппер — тот же
   409 «Session is not active», что и `extend`.
7. **`fcm.sender`:** параметр `what` → `logLabel`.
8. **Контракты не поднимали.** Описание `stepDownAt` смягчено только в OpenAPI BFF: `null` — на уровне 0 и в
   редком случае, когда прогноз обрывается на подъёме.
   - **Долг:** то же в `WalletLoyalty.stepDownAt` (`aura-contracts` `loyalty.ts`) — при следующей версии
     контрактов.

## Проверки

- `npm run typecheck` — чисто.
- `npm run lint` — чисто.
- `npm test` — 237 наборов, 3596 тестов, все зелёные.
- `npm run build` — собран.

Изменения против `c02678a`: 14 файлов, +153/−34.

# AURAT-0248-011 — Исполнение правок `010`

Date: 2026-12-12 · Status: **сделано в слоте, ничего не закоммичено**. Ждёт ревью владельца в IDE и перепроверки
манора.

## Что сделано

1. **Перезакрепление.** `package.json`: `@aura/contracts` → `github:RomSribn/aura-contracts#v0.40.0`. Lock
   разрешает тег в `f620034` (0.40.0). `npm ci` прошёл начисто, ручная копия в `node_modules` ушла.
2. **`prisma-loyalty.repository.spec.ts`** — 7 тестов:
   - один `findMany` с фильтром по пользователям и `LOYALTY_COUNTED_TYPES`; для пустого списка — запроса нет;
   - якорь — момент пополнения для `CARD_REFUND`, `STORE_REFUND` и `CARD_DISPUTE_REVERSAL`;
   - `null` без связи и при связи с пополнением без записи в журнале;
   - строки раскладываются по людям;
   - `spentSince`: −3000 → 3000, +500 → 0, `null` → 0, фильтр `createdAt: { gt: since }`.
3. **`levelTimeline`** разбит на `candidateTimes`, `applyChange` и `candidateLevel`. Цикл теперь в три шага:
   изменения суммы до `at`, уровень-кандидат, счёт убывания. 16 тестов политики зелёные без правок.
4. **`wallet.changed` без сужения повтора:**
   - `WalletChangedJobData` — только `userId`;
   - `sendWalletChanged(userId, data)` всегда шлёт на все Android-устройства;
   - процессор при временном сбое валит задачу, `updateData` не вызывается;
   - тесты: повтор уходит на все устройства (FcmSender), процессор не сужает повтор.

## Проверки

- `npm run typecheck` — чисто.
- `npm run lint` — чисто.
- `npm test` — 236 наборов, 3588 тестов, все зелёные.
- `npm run build` — собран.

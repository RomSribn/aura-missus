# AURAT-0295-007 — Сделано: код BFF и контракты v0.50.0 (на ревью манору)

Дата: 2026-12-17. Слот slave-1, ветка `feature/AURAT-0295-bff-card-failure-reasons` (master — в индексе, не
закоммичено). Контракты — `aura-contracts`, ветка `feature/v0.50.0-card-cancel-reason`, коммит `147d0f6` (не
запушен, тега нет).

## Причины — по сверке слота 0291 (через манора)

Все 7 подтверждены. Добавлена восьмая — **`returned`**: человек вернулся с hosted-страницы Stripe без оплаты
(`/checkout?cancelled=1`, `settle-top-up.ts:66` веба). `handoff` остаётся (старые клиенты, кэш). Незнакомое
значение — «нет причины», без 400. `window` и «сумма стала null» веб различает сам. Таблица в `005` §2 дополнена.

## Контракты `v0.50.0` (`147d0f6`)

`src/card-top-up.ts`: `CardTopUpCancelReason` (8 значений, doc по каждому), `CardTopUpCancelRequest { reason? }`
(doc: тело необязательно, 400 из-за `reason` нет, причина хранится только у закрывшего вызова); doc
`CardTopUpStatusResponse` — ссылка на тело. `package.json` 0.50.0, README — таблица модулей и абзац `v0.50.0`.
`typecheck` + `build` чисто.

## BFF

- `stripe/card-payments.port.ts` — `payment_intent.payment_failed` в `CARD_EVENT_TYPES`; `CardPaymentFailure`;
  `CardEvent.paymentFailure?`.
- `stripe/stripe-card-payments.ts` — `toPaymentFailure`: снимок `last_payment_error` из тела события, по полям,
  чего нет — `null`; `message`, `billing_details`, `last4`, `fingerprint`, срок не читаются.
- `jobs/queues.ts` (`StripeEventJobData.paymentFailure?`), `stripe-webhook.controller.ts`,
  `jobs/stripe-events.processor.ts` — поле идёт через очередь.
- `wallet/card-events.service.ts` — `recordPaymentFailure`: попытка по `metadata.paymentId`; чужая → `skipped`;
  строка в `stripe_payment_failures` (идемпотентно по id события), статус и деньги не трогает; лог
  `card payment failed`.
- `wallet/card-top-up.service.ts` — `cancel(auth, paymentId, reason)`: причина уходит в `close` / `apply` →
  пишется тем же условным `updateMany` (только PENDING → CANCELLED). Логи `card top-up started` / `cancel` /
  `credited` (последний заменил строку-шаблон: те же числа + `paymentId`).
- `wallet/card-top-up-rules.ts` — `cardTopUpCancelReasonOf(body)` (мягкий разбор: нет → `null`, незнакомое →
  `unknown`), `cancelReasonState`.
- `wallet/card-top-up.controller.ts` — `@Body() body: unknown` у `cancel`, OpenAPI
  `cardTopUpCancelRequestOpenApi` (`contracts/openapi.ts`), `required: false`.
- `wallet/card-top-ups.repository.ts` + `prisma-…` — `CardTopUpRecord.cancelReason`, `close(…, cancelReason)`,
  `recordPaymentFailure` (P2002 → `created: false`).
- `prisma/schema.prisma` — enum `StripeTopUpCancelReason` (8), `StripeTopUp.cancelReason`, модель
  `StripePaymentFailure`. Миграция `20261217130000_card_failure_reasons`: CREATE TYPE, ADD COLUMN nullable,
  CREATE TABLE + 2 индекса + FK (RESTRICT, как у `stripe_refunds`). Написана руками: `prisma migrate diff` в
  Prisma 7 без datasource ничего не выводит; сверено с DDL `stripe_refunds`.
- `src/contracts/card-top-up.ts` — реэкспорт.
- Тесты: адаптер (поля, PII не уходит, `null`-ы, другие типы без `paymentFailure`), события (запись, несколько
  отказов, повтор, после зачисления, чужой, без снимка), сервис (причина у закрывшего вызова, без сессии,
  без причины, `unknown`, не перезаписывается, оплачено раньше, логи старта и зачисления), правила, контроллер,
  вебхук, процессор; фейки и фикстура бэк-офиса.

## Гейт в слоте

`typecheck`, `lint`, `build` — чисто; `jest` — 255 наборов, 4187 тестов, все зелёные. Prettier — только на
тронутых файлах.

## Важно для мёржа

- BFF проверен на **локальной сборке** контрактов (`dist` скопирован в `node_modules/@aura/contracts`). Пин в
  `package.json` / `package-lock.json` BFF ещё `v0.49.0` — после тега `v0.50.0`:
  `npm install @aura/contracts@github:RomSribn/aura-contracts#v0.50.0`, проверить
  `node_modules/@aura/contracts/package.json`, закоммитить пин. До этого develop из чистого клона не соберётся
  (`npm ci` возьмёт `v0.49.0`, где нет `CardTopUpCancelReason`).
- Подписка Stripe — `005` §1: одно событие `payment_intent.payment_failed` на «Aura BFF prod» и на bff-dev,
  после выкатки BFF.

## Дальше

Ревью манора → правки (новые шаги) → коммит в ветку слота → тег контрактов, пин, мёрж — у манора по слову
владельца.

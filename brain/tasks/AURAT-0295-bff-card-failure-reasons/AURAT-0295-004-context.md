# AURAT-0295-004 — Контекст (код BFF develop `5f8dff0`, контракты `v0.49.0`, веб slave-4 `566e56b`)

## BFF сейчас

- `src/modules/stripe/card-payments.port.ts` — `CARD_EVENT_TYPES` (11 типов), `CardEvent { id, type, objectId,
  created }`: событие сводится к id объекта, обработчик перечитывает объект у Stripe. `payment_intent.*` нет.
- `stripe-card-payments.ts` — адаптер; `toEvent` отбрасывает чужие типы; `listEvents` (sweep) читает события
  **аккаунта** по тем же типам — подписка эндпоинта на это не влияет.
- Вебхук `stripe-webhook.controller.ts` → очередь `stripe-events` (`StripeEventJobData` = те же 4 поля) →
  `StripeEventsProcessor` → `CardEventsService.handle/dispatch`. Sweep — каждые 5 мин (`SWEEP_EVERY_MS`),
  курсор — время последнего обработанного события − 10 мин, глубина ≤ 72 ч.
- PaymentIntent несёт наши `metadata { paymentId, userId }` (`payment_intent_data.metadata`) — по нему находим
  попытку.
- `CardTopUpService.cancel(auth, paymentId)` — тела нет; `expireCheckout` → `apply` → `close(id, 'CANCELLED')`.
  Закрывают попытку также: `checkout.session.expired` (через `settle`), sweep (без сессии > 60 мин), отказ Stripe
  при создании, мало времени до `expiresAt`.
- `CardTopUpService.decline` — только `checkout.session.async_payment_failed` (банковские методы). Синхронный отказ
  карты в Elements оставляет сессию открытой → строка `PENDING`, потом `/cancel` → `CANCELLED`. Отличить нельзя.
- Логи: зачисление — `Card top-up <id> credited …` (по `topUp.id`, без `paymentId`); старт и отмена — **без строки
  лога**; процессор пишет `stripe event handled {type, outcome}`.
- Схема: `StripeTopUp` (`stripe_top_ups`), статусы `PENDING/CREDITED/DECLINED/CANCELLED/REVIEW`; рядом
  `StripeRefund`, `StripeDispute`, `StripeEvent` (журнал обработанных событий). Строки пополнений не удаляются
  (деньги), `customerEmail` обнуляется при сессии/закрытии.
- Бэк-офис «Пополнения картой» — `views/card-top-ups.view.ts`: список и карточка пополнения (факты, возвраты,
  диспуты).
- Stripe SDK `23.0.1`, API `2026-09-30.endive`: `PaymentIntent.last_payment_error` = `{ type, code,
  decline_code, advice_code, network_decline_code, payment_method_type, payment_method{type, card{brand,
  country, funding, wallet{type}}, billing_details…}, message, … }`.

## Веб (slave-4, `features/pay/model/use-card-session.ts`) — где сейчас зовётся `/cancel`

Один путь `closeBehind(provider, paymentId)` без причины, из:
1. смена суммы → новая попытка (эффект по `amountMinor`) — **`amount`**;
2. шторка/полоса ушла (unmount) — **`closed`**; конец окна продления и переход полоса ↔ шторка сейчас приходят
   сюда же — веб должен различить: **`window`**, **`handoff`**;
3. свой таймер `CARD_SESSION_TTL_MS` (60 мин) — **`ttl`**;
4. Stripe.js не загрузился / не смонтировался (`fail`) — предлагаю **`load_failed`**;
5. ответ старта пришёл, когда сессия уже не нужна (`closeBehind` в `start`) — предлагаю **`stale`**.

## Прод (агрегаты от манора, `001` и `0291-004`)

6 попыток с 15.12 от 5 человек, все `ELEMENTS`, все `CANCELLED` вызовом `/cancel` в первые ~10 мин, все — встроенный
браузер Facebook; был ли отказ карты — только в Stripe.

## Вывод

Отказ карты нельзя узнать по сессии (она открыта) — только по событию `payment_intent.payment_failed`, причём нужен
**снимок** `last_payment_error` на момент события (перечитывание PI позже даст последний отказ или пусто после
успешной оплаты). Попыток оплатить в одной сессии может быть несколько (другая карта) — отказов на попытку тоже
несколько → отдельная таблица, а не колонка. Причина закрытия — одна на попытку → колонка.

## Дополнение 2026-12-17 — боевой Stripe (манор, агрегаты)

- Вебхук «Aura BFF prod» → `/webhooks/stripe`, **API `2026-10-28`** (SDK BFF закреплён на `2026-09-30.endive` —
  тела событий вебхука приходят в версии эндпоинта), 11 событий: `charge.dispute.created` / `funds_reinstated` /
  `funds_withdrawn`, `charge.refunded`, `checkout.session.async_payment_failed` / `async_payment_succeeded` /
  `completed` / `expired`, `refund.created` / `failed` / `updated`. `payment_intent.payment_failed` и
  `charge.failed` не подписаны.
- С 15.12 в live **0 PaymentIntent и 0 событий отказов**; 12 `checkout.session.expired` = 12 строк `CANCELLED`.
  До `confirm` не дошёл никто — отказов карт в эти дни не было; обрыв раньше формы (это меряет часть A 0291).
- Методы в live: Cards, Apple Pay, Google Pay, Link.

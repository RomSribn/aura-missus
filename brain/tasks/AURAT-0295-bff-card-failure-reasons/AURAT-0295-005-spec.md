# AURAT-0295-005 — Спека: отказы карт и причина закрытия карточной оплаты (BFF + контракты)

Type: task, BFF + `@aura/contracts`. Status: **done** — принята (`010-approved.md`, 2026-12-17); одобрена `006`, §4 вычеркнут.
Основание: бриф `001`, часть D спеки `AURAT-0291-005` (одобрено, `0291-006` п. 3), контекст `004`.
Не меняет: 3DS на каждой карте (`request_three_d_secure: 'any'`, `AURAT-0207-006`), статусы попыток, деньги,
лимит стартов, согласия. Код: BFF develop `5f8dff0`, контракты main `f8109aa` (`v0.49.0`).

## 1. Отказы карт — `payment_intent.payment_failed`

**Зачем:** синхронный отказ карты в Elements оставляет сессию Stripe открытой, строка остаётся `PENDING`, потом
веб закрывает её `/cancel` → `CANCELLED`, неотличимо от «ушёл, не пробуя». Узнать отказ можно только по событию.

- `CARD_EVENT_TYPES` += `payment_intent.payment_failed`. Адаптер в `toEvent` для этого типа берёт **снимок**
  `last_payment_error` из тела события (подписанного вебхука или списка событий API — оба от Stripe), а не
  перечитывает PaymentIntent: позже там будет последний отказ или пусто после успешной оплаты.
  `CardEvent` получает необязательное `paymentFailure` (тип порта, без Stripe-типов), `StripeEventJobData` —
  то же поле (в Redis уходят только коды ниже).
- Что берём (без PII): `paymentId` из `metadata` PI; `type` ошибки (`card_error` …), `code`, `decline_code`,
  `advice_code`; тип метода (`payment_method.type`), кошелёк (`card.wallet.type`: `apple_pay` / `google_pay` /
  `link` …), `card.brand`, `card.country` (страна карты — для разговора о 3DS в США), `card.funding`
  (credit/debit/prepaid). **Не читаем**: `message`, `billing_details` (имя, email, адрес, ZIP), `last4`,
  `fingerprint`, срок карты, IP. 3DS не пройден виден как `code = payment_intent_authentication_failure`.
- Обработка (`CardEventsService.dispatch`): нет `paymentId` или нет такой попытки → `skipped` (не наш платёж);
  иначе — строка в новой таблице, **статус попытки не меняется** (сессия открыта, человек может ввести другую
  карту; если уйдёт — её закроет `/cancel` или истечение как сейчас). Идемпотентно по id события Stripe
  (unique), плюс общий журнал `stripe_events`. Порядок событий Stripe не гарантирует — отказ после зачисления
  тоже записывается: это история попыток, денег не трогает.
- Таблица `stripe_payment_failures` (новая, аддитивно): `id`, `topUpId` → `stripe_top_ups`, `stripeEventId`
  unique, `paymentIntentId`, `errorType`, `code`, `declineCode`, `adviceCode`, `methodType`, `walletType`,
  `cardBrand`, `cardCountry`, `cardFunding` (все текст, nullable, кроме id/topUpId/eventId), `failedAt` (время
  события у Stripe), `createdAt`. Индекс `(topUpId, failedAt)`. Строки не удаляются, как и сами попытки.
- Факт прода (манор, `004` доп.): с 15.12 в live 0 PaymentIntent и 0 отказов — до `confirm` не дошёл никто.
  Задача — чтобы следующий отказ был виден, а не объяснение уже случившегося.
- **Без подписки тоже работает:** sweep каждые 5 мин читает события аккаунта по `CARD_EVENT_TYPES` — после выкатки
  отказы попадут в БД с задержкой до 5 мин. Подписка нужна, чтобы видеть их сразу и не зависеть от sweep. Задним
  числом (6 попыток с 15.12) не заполняем — это манор читает в Stripe.

### Что включить в Stripe (делает владелец или манор по слову владельца, я не трогаю)

Dashboard → Developers → Webhooks → «Aura BFF prod» (`/webhooks/stripe`; и так же эндпоинт bff-dev в sandbox) →
«Edit» → добавить **одно** событие **`payment_intent.payment_failed`** к уже включённым 11. `charge.failed` не
нужен (тот же отказ, без снимка PI). Больше ничего: версию API эндпоинта (`2026-10-28`) и секрет не менять.
Разбор снимка не зависит от разницы версий эндпоинта и SDK (`2026-09-30.endive`): поля `last_payment_error`
одинаковы, читаются по одному, чего нет — `null`. Порядок: сначала выкатка BFF, потом
подписка — старый BFF такое событие проверит по подписи и молча подтвердит (тип не его), то есть и обратный
порядок ничего не ломает, просто отказы до выкатки не запишутся.

## 2. Причина закрытия — `POST /v1/wallet/top-ups/card/:paymentId/cancel`

- Новое **необязательное** тело `CardTopUpCancelRequest { reason?: CardTopUpCancelReason }`. Без тела — как
  сейчас (нынешний веб не ломается).
- `CardTopUpCancelReason` — предложение, **имена согласовать со слотом 0291 через манора** (по местам в
  `use-card-session.ts`, `004`):

  | Значение | Когда веб шлёт |
  |---|---|
  | `closed` | человек закрыл шторку / полосу (или ушёл со страницы чата) |
  | `amount` | сменилась сумма — старая попытка закрывается за новой |
  | `window` | кончилось окно продления пробы, полоса ушла сама |
  | `ttl` | свой таймер веба (60 мин) истёк, сессия не оплачена |
  | `handoff` | переход полоса ↔ шторка закрыл сессию (после части B 0291 должно исчезнуть — значение оставляем, чтобы видеть, что исчезло) |
  | `load_failed` | Stripe.js / Elements не загрузились или не смонтировались (`fail`) |
  | `stale` | ответ старта пришёл, когда сессия уже не нужна, — закрыта сразу |
  | `returned` | вернулся с hosted-страницы Stripe без оплаты (`cancel_url`, `?cancelled=1`) — добавлено по сверке слота 0291 (`007`) |

- **Никогда не 400 из-за `reason`** (как `adAttribution`, `v0.36.0`): закрыть сессию важнее, чем причина.
  Незнакомое значение (веб новее BFF) — сохраняется как «нет причины», в логе `reason: 'unknown'`. Контракт
  строгий для клиентов (`z.enum`), BFF читает поле мягко.
- Хранится колонкой `stripe_top_ups.cancelReason` (Prisma enum `StripeTopUpCancelReason`, nullable, аддитивно) —
  **только если именно этот вызов закрыл попытку** (`PENDING` → `CANCELLED`). Повторный `/cancel`, закрытие
  истечением, sweep, отказ Stripe при создании — колонку не трогают (там `null`; статус и `checkedAt` уже
  говорят, кто закрыл). Если человек успел заплатить — причина не пишется.

## 3. Строки лога (без uid, телефона, email, IP)

Структурные (`logger.log({...}, msg)`), ключ — `paymentId` (uuid веба) и `topUpId`:

| Сообщение | Поля | Где |
|---|---|---|
| `card top-up started` | `paymentId`, `topUpId`, `amountMinor`, `ui` | новая сессия Stripe создана (не повтор старта) |
| `card top-up cancel` | `paymentId`, `topUpId`, `reason` (или `null` / `unknown`), `status` после (`cancelled` / `credited` / `pending`) | каждый `/cancel` по `PENDING` |
| `card top-up credited` | `paymentId`, `topUpId`, `amountMinor`, `balanceMinor` | вместо нынешней строки зачисления (те же числа + `paymentId`) |
| `card payment failed` | `paymentId`, `topUpId`, `code`, `declineCode`, `adviceCode`, `methodType`, `walletType` | записан новый отказ |

## 4. Бэк-офис — вычеркнуто владельцем (`006`)

## 5. Контракты `v0.50.0` (аддитивно, ветка `feature/v0.50.0-card-cancel-reason` в `aura-contracts`)

- `card-top-up.ts`: `CardTopUpCancelReason` (`z.enum`, таблица §2 с doc по каждому значению),
  `CardTopUpCancelRequest` (`reason` optional; doc: без тела — как раньше; незнакомое значение сервер не
  отвергает); doc `CardTopUpStatusResponse` / `cancel` — дописать про тело.
- Отказов карт в контракте **нет**: они не идут на клиент (веб свою ошибку видит в `confirm` — часть A 0291).
- `package.json` → `0.50.0`, абзац в README. Тег и пуш — манор по слову владельца; до тега BFF проверяю сборкой
  пакета локально (`dist` в `node_modules`), версию в `package.json` BFF не коммичу без тега.
- Номер версии: `v0.50.0` свободен в клоне; если другой слот уже занял — сдвину.

## 6. BFF — файлы

- `stripe/card-payments.port.ts` — тип, `CardPaymentFailure`, `CardEvent.paymentFailure?`.
- `stripe/stripe-card-payments.ts` — разбор снимка `last_payment_error` (только поля §1).
- `jobs/queues.ts` (`StripeEventJobData`), `stripe-webhook.controller.ts`, `jobs/stripe-events.processor.ts` —
  протащить поле.
- `wallet/card-events.service.ts` — ветка `payment_intent.payment_failed`.
- `wallet/card-top-up.service.ts` — `cancel(auth, paymentId, reason)`, логи start/cancel/credited.
- `wallet/card-top-up.controller.ts` — тело `cancel` (мягкий разбор), OpenAPI (`contracts/openapi.ts`).
- `wallet/card-top-ups.repository.ts` + `prisma-…` — `close(…, cancelReason?)`, `recordPaymentFailure`,
  `CardTopUpRecord.cancelReason`.
- `prisma/schema.prisma` + миграция `2026121…_card_failure_reasons` (CREATE TYPE, ADD COLUMN nullable, CREATE
  TABLE) — только добавление.
- `src/contracts/card-top-up.ts` — реэкспорт.

## 7. Проверка

- Слот: unit (адаптер: разбор события с картой / кошельком / без PM, PII-поля не попадают; сервис: причина пишется
  только при закрытии этим вызовом, мягкий разбор; события: запись отказа, идемпотентность, чужой PI → skipped,
  статус не меняется), lint, typecheck, build.
- Манор после мёржа (bff-dev, sandbox): тестовая карта отказа `4000 0000 0000 0002` (`card_declined` /
  `generic_decline`) и `4000 0000 0000 9995` (`insufficient_funds`) в шторке → строка в
  `stripe_payment_failures` и лог `card payment failed`; закрыть шторку новым вебом → `cancelReason`. Без нового
  веба — `/cancel` с телом руками.
- Прод: выкатка BFF (миграция аддитивная, при старте) → подписка §1 → через сутки агрегат: попытки × (есть отказ /
  причина).

## Вопросы владельцу

1. Одобрить спеку (отказы — отдельная таблица, причина — колонка, логи, контракты `v0.50.0`)?
2. Бэк-офис §4 — делать сейчас или вычеркнуть?
3. Имена причин §2 — ок как предложено (с `load_failed`, `stale`), или ждём ответа слота 0291?

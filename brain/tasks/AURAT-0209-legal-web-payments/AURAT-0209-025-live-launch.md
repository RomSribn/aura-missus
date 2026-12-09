# AURAT-0209-025 — оплата картой на проде включена

Дата: 2026-12-09. Манор `manor-1d`. Владелец: «давай включим оплату на проде». Ключи и секреты владелец
вставлял прямо в Coolify, в чат они не попадали.

## Ворота `AURAD-0023`

- Stripe активировал аккаунт — ✓ 2026-12-07 (`024`).
- Terms, Privacy и данные продавца опубликованы — ✓ (`021`, `022`).
- Прод-веб на `web.aura-app.cc` — ✓ (`AURAT-0224`); в тот же день вышел релиз PR #4 (`AURAT-0228`, пиксель
  выключен), main `bc47bb6`.
- Способы оплаты и домен в live — ✓ (`024`).
- Согласие с Terms — своя галочка (`STRIPE_TERMS_CONSENT=client`, `AURAT-0216` / `0218`). На web-dev
  согласие `terms-v1` сохранилось при каждой оплате владельца 2026-12-09; пункт принят вместе с запуском.
- НДС — ответа EMTA нет (запрос 2026-12-07). Запущено по решению владельца и рекомендации манора (`024`):
  первая реклама — только на US, Великобритания — после ответа.

## Прод-BFF

- Ограниченный ключ «Aura BFF prod», `rk_live_`. В новом Dashboard на пустой странице API keys есть только
  «Create a secret key» (полный доступ, `sk_`, прод-BFF его не примет); форму ограниченного ключа владелец
  нашёл отдельно (манор предлагал `dashboard.stripe.com/apikeys/create`). Charges и Refunds там — один
  ресурс. Права, шесть: Charges and Refunds и Checkout Sessions — Write; Events, Payment Disputes, Payment
  Intents, Products — Read. Issuing Disputes — None. Права сверены с вызовами в коде: сессии — create /
  retrieve / expire, `refunds.create` / `retrieve`, `disputes.retrieve`, `charges.retrieve` с
  `payment_intent`.
- Вебхук «Aura BFF prod»: `https://bff.aura-app.cc/webhooks/stripe`, Your account, Snapshot, 11 событий из
  `deploy/env/bff.env.example`. Версия API `2026-10-28.endive`: `2026-09-30.endive` Stripe больше не
  предлагает. Это та же линейка endive, а BFF задаёт свою версию только для своих запросов и версию событий
  не сверяет.
- Переменные: `CARD_TOP_UP_ENABLED=true`, `STRIPE_TERMS_CONSENT=client`, `STRIPE_SECRET_KEY`,
  `STRIPE_PUBLISHABLE_KEY`, `STRIPE_WEBHOOK_SECRET`, `STRIPE_TOP_UP_PRODUCT_ID`. `BILLING_ENABLED=true` был
  и раньше; `WEB_CONSENT_REQUIRED` не задан — веб с галочкой перед бронью (`AURAT-0216`) ещё не на проде.
- Проверка манора после редеплоя (контейнер на main `5b0b46b`):
  - ключи — `rk_live_`, `pk_live_`, `whsec_`, `prod_`, без лишних символов;
  - изнутри контейнера ключом BFF: продукт «Aura balance top-up» — 200, `livemode: true`, `active: true`;
  - вебхук без подписи — 400 (до включения — 503), старт оплаты без токена — 401, `/health` — 200;
  - в логе старта ни предупреждений, ни ошибок.

## Прод-веб

`VITE_PSP_ENABLED=true`, пересборка main `bc47bb6`: главный бандл сменился, CSP пускает Stripe, Meta нет
(`VITE_META_*` не заданы).

## Пробный платёж

- Владелец пополнил на $10 своей картой на `web.aura-app.cc`. Первая попытка ($25) отменена —
  `checkout.session.expired` пришёл и обработан, то есть секрет вебхука верный. Вторая — зачислена:
  `checkout.session.completed` обработан, согласие `CARD_TERMS` `terms-v1` сохранено при каждой попытке.
- В Stripe: $10 пришли как €9,19 gross, €8,62 net — зачисление в EUR, USD-счёта пока нет (`024`, п. 1).
- Возврат владелец сделал в Dashboard (Transactions → платёж → Refund). `refund.created` и `charge.refunded`
  обработаны, BFF списал $10. Предупреждение в логе — намеренное: так BFF отмечает возврат не через нашу
  админку. Банк прислал владельцу пуш о возврате. Комиссия Stripe не возвращается.
- Плательщик в Stripe — «Guest»: Customer мы не создаём, связь с пользователем — `client_reference_id` и
  `metadata` (`paymentId`, `userId`). Сохранённые карты в нашей форме — отдельной задачей, если понадобятся.

## Дальше

- USD-зачисление и Adaptive Pricing — владелец (`024`, п. 1); запуск не держат.
- Кнопки кошельков на проде (Apple Pay, Google Pay, Link) — владелец не сообщил; проверить при следующей
  оплате.
- Access policy (IP) для `rk_live_` — по желанию, Stripe рекомендует.
- Ответ EMTA → `AURAI-0013` шаг 4, затем решение о Великобритании.

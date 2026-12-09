# AURAT-0227-004 — context

Date: 2026-12-07. Сверено с кодом: aura-bff develop `ffa420f`, aura-contracts main `a610947`
(v0.35.0), aura-web develop `c1a5d23`.

## Брейн
- `AURAI-0015` §4: CAPI только с согласием, флаг согласия приходит в BFF с регистрацией и стартом
  оплаты, `event_id` общий с пикселем. §10: D1 = W1 (баннер всем; до Accept не сохраняются UTM и
  click id), D2 — вход на «Pay» (`AURAT-0226`), D4 — только Meta. Оптимизация сначала на
  CompleteRegistration / InitiateCheckout (5–6 покупок в неделю мало для Purchase).
- `AURAT-0216` / `AURAD-0024`: таблица `consents` — append-only, строка пишется в транзакции
  акта, время — часы сервера, версия — из контрактов, «новый текст — только с новой версией».

## Код BFF
- **Отдельного «входа» нет.** Строку `users` создаёт `UsersService.ensureUser` (upsert по
  Firebase uid) на первом же авторизованном запросе. Значит, «вместе со входом» = новый вызов
  веба сразу после входа; «регистрация» = строка `users` создана только что.
- `consents` (`prisma/schema.prisma` ~1166): `kind` (`BOOKING|NOW|EXTENSION|CARD_TERMS`),
  `textVersion`, `language`, `channel` (`WEB|APP` по Origin), ссылки на акт, `acceptedAt`
  (default now). Нет понятия «отказ» — добавить колонку решения.
  `ConsentPolicy` (`modules/consents`) проверяет версии.
- Старт оплаты картой: `CardTopUpService.start` (`modules/wallet/card-top-up.service.ts`); новая
  попытка = новый `paymentId` (он же `client_reference_id` Stripe). Origin проверяется по
  `WEB_ALLOWED_ORIGINS`.
- Зачисление — единственная точка `CardTopUpService.apply` → `topUps.credit` (`outcome.status ===
  'credited'`); туда приходят вебхук, status, cancel, повтор старта и sweep. Purchase вешать на
  неё, а не только на вебхук: иначе зачисление через status-роут потеряет событие.
- Fastify `trustProxy: 1` — `request.ip` — адрес клиента за прокси Coolify.
- Env: схема `config/env.schema.ts` с проверкой при старте; образец флага с ключами,
  обязательными только при включении, — `CARD_TOP_UP_ENABLED` + `STRIPE_*`.
- Очереди: `jobs/queues.ts` (имя + `defaultJobOptions` attempts/backoff/removeOn*), процессоры
  тонкие. Адаптеры внешних сервисов — порт + реализация (`stripe`, `telegram`).
- Удаление аккаунта: `prisma-account-erasure.repository.ts` чистит пользовательские таблицы —
  новую таблицу атрибуции надо добавить туда.

## Контракты
- `@aura/contracts` v0.35.0: `consent.ts` (версии, `TermsConsent`), `card-top-up.ts`
  (`CardTopUpRequest.termsConsent`). Новая версия — v0.36.0.

## Веб (для понимания, не меняем)
- Вход — `signInWithPhoneNumber` в `shared/api/firebase.ts`; после входа веб ходит в `GET /me`.
  Пикселя и захвата UTM нет (это `AURAT-0228`).

## Противоречий нет. Открытые места — в спеке (решения для координатора / владельца).

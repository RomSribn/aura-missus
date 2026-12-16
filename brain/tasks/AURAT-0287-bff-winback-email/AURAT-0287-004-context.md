# AURAT-0287-004 — Контекст: код BFF и контрактов

Дата: 2026-12-16. BFF `develop` `a441959`, контракты `main` `v0.46.0` (`8e08aa6`), веб `develop` `89b674e`.

## Согласия
- `consents` — append-only (триггер), CHECK `consents_kind_references` по видам (последняя версия —
  `20261214120000_trial_session`), `consents_banner_only_fields`: `REJECTED` и `decidedAt` только у `AD_MEASUREMENT`.
  Новые значения enum — отдельным файлом миграции (`20261207120000_ad_consent_kind`).
- `ConsentChannel` = `WEB` / `APP` по `Origin` (`requestChannel`). Источника (`source`) нет.
- `ConsentPolicy` (`modules/consents`) проверяет версии; строку пишет репозиторий акта в его транзакции.

## Профиль
- `PATCH /v1/me` → `ProfileService.updateProfile` → `UsersRepository.updateProfile`; `marketingOptIn` пишется
  как есть, без записи согласия. Контракт `ProfilePatchRequest` — `.strict()`, email уже нормализован.
- Часового пояса у человека нет; есть `common/time/zoned-date.ts` (`isKnownTimeZone`, `zonedWallTime`,
  `zonedDateKey`) — хватает для окна 9–20 и DST.

## Проба
- Исход пишется в `SessionsService.finishEarly` (`USED`) и `finishIfDue` (`trialOutcomeAtEnd`: `USED` /
  `UNANSWERED` / `NO_SHOW`), только при `transitioned`. Других мест нет.
- `AURAT-0286` (ответ слота 1): продление в окне — та же строка `sessions`, `session_extensions` ordinal 1 с
  `baseKind FIRST_SESSION`, статус снова `ACTIVE`, на новом финише `trialOutcome` = `USED` и новый `finishedAt`.
  Проверка при отправке — `firstSessionOfferUsed` (`sessions/first-session-offer.query.ts`) + нет `SCHEDULED` /
  `ACTIVE` сессии. Версии: 0286 — `v0.47.0`, мы — `v0.48.0` поверх; пересечение только README и `package.json`.
- Цена: `priceBlock` / `firstSessionDiscount` (`session-discount.ts`), блоки `SESSION_BLOCK_MINUTES`,
  `advisor.priceMinorPerMinute`. Свободное время советника — `SessionsService.getAvailability(null, …)`.

## Очереди, вебхуки, секреты
- Очереди: `jobs/queues.ts` (`allQueueOptions` + `queues.spec.ts`), процессоры тонкие (`LoggingWorkerHost`),
  страховочные sweep-планировщики (`upsertJobScheduler`). `moveToDelayed` нигде не используется.
- Вебхук Stripe — образец: `@Public() @NoRateLimit()`, `VERSION_NEUTRAL`, `rawBody`, проверка подписи до разбора,
  постановка в очередь. Формы `x-www-form-urlencoded` уже разбираются (бэк-офис).
- Ключевой хэш номера — `erased-phones/phone-fingerprint.ts` (HMAC-SHA256, ключ в замыкании, версия ключа).
- Env — `config/env.schema.ts`, кросс-проверки в `superRefine`; `.env.example`.

## Удаление аккаунта
- `prisma-account-erasure.repository.ts` `removePersonalRows` — список `deleteMany` по таблицам; профиль чистится
  в `CLEARED_PROFILE` (`email: null`, `marketingOptIn: false`). Согласия остаются у надгробия.

## Тексты на 24 языках
- Образец — `campaigns/texts/<lang>.ts` (AURAT-0189): разговорник по фразам, правила голоса и глоссария в
  `index.ts`, проверки в спеке (плейсхолдеры, `avoid`-формы, типографика).

## Веб (для ссылок)
- Советник: `/advisors/{advisorId}?book=1` (шторка брони), подбор — `/match`. id советника в BFF = slug (`mia`).

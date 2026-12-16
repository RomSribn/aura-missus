# AURAT-0287-007 — Исполнение: контракты v0.48.0 + BFF (письма после пробы)

Дата: 2026-12-16. Слот `slave-2`, ветки: BFF `feature/AURAT-0287-bff-winback-email`, контракты
`feature/v0.48.0-winback-email` (отдельный worktree `project/slave-2/contracts`). **Ничего не закоммичено** — всё
проиндексировано (`git add -A`) для ревью в IDE.

## Проверки (слот, без стека)

- BFF: `npm run lint` — чисто; `npm run typecheck` — чисто; `npm run build` — чисто; `npx jest` — **253 наборов,
  4039 тестов, все зелёные**. `prettier --check` по своим файлам — чисто (44 чужих файла с дрейфом формата были до
  задачи, не тронуты).
- Контракты: `npm run typecheck`, `npm run build` — чисто (тестов в репо нет).
- Миграции **не накатывались** (нет БД в слоте) — проверка в маноре после мёржа.

## Контракты `@aura/contracts` v0.48.0

- Ветка перемотана на тег **v0.47.0** (a3d1404, AURAT-0286) по слову манора; мои правки сверху. Конфликты README /
  `package.json` решены: версия `0.48.0`, абзац v0.48.0 над абзацем v0.47.0.
- `src/email.ts` (новый): `MarketingConsent {version, language, source}`, `MARKETING_EMAIL_CONSENT_VERSIONS`
  (`marketing-email-v1`), `MARKETING_CONSENT_SOURCES` (signup / profile / trial_end), `MARKETING_EMAIL_CONSENT_TEXTS`
  (английский), `EmailUnsubscribeRequest {token}`, `EMAIL_UNSUBSCRIBE_PATH`, `EMAIL_UNSUBSCRIBE_TOKEN_MAX_LENGTH`.
- `src/profile.ts`: `ProfilePatchRequest.marketingConsent`, `ProfilePatchRequest.timeZone` (IANA, `null` — очистить),
  `TIME_ZONE_MAX_LENGTH`. `src/index.ts`, `README.md`, `package.json`.

## BFF

**Схема и миграции** (`prisma/schema.prisma`, две миграции `20261216120000_marketing_email_enums`,
`20261216120100_winback_email`): `users.timeZone`; `ConsentKind.MARKETING_EMAIL`, `ConsentDecision.WITHDRAWN`,
`ConsentChannel.EMAIL`, `consents.source` (+ CHECK по виду); таблицы `email_messages` (уникально по
сессия/вид/шаг, CHECK целостности отправки) и `email_suppressions` (только HMAC-дайджест адреса); бэкфилл согласия
`marketing-email-v0`/`LEGACY` для тех, у кого `marketingOptIn` уже включён.

**Новые модули:**
- `src/modules/email/` — отправка через Resend по HTTP за портом `Mailer` (`resend-mailer.ts`, ключ идемпотентности =
  id письма); ссылки AES-256-GCM с ключами HKDF по назначению (`email-links.ts`); дайджесты адресов
  (`email-address.ts`); проверка подписи Svix (`svix-signature.ts`); рендер письма HTML + текст, без картинок и
  пикселя, с почтовым адресом (`render-email.ts`); тексты: английский `texts/email-phrases.ts` + **23 перевода**
  `texts/{lang}.ts` и `texts/index.ts` (`emailPhrasesFor`); репозиторий `email.repository.ts` /
  `prisma-email.repository.ts`; `email-events.service.ts` (клик, отписка, отчёты провайдера); три публичных маршрута:
  `GET /v1/e/:token` (302), `POST /v1/email/unsubscribe` (RFC 8058 one-click формой `?t=` + JSON от веб-страницы,
  всегда 200), `POST /webhooks/resend` (Svix, жёсткий bounce / жалоба → очередь); `email.module.ts`.
- `src/modules/winback/` — `winback-verdict.ts` (чистое решение §3.4 с правкой манора: `recently_active` → defer),
  `send-window.ts` (окно 9–20 в поясе человека; `+1` → New York 12–20; иначе Paris 9–20; DST по базе поясов),
  `winback.repository.ts` / `prisma-winback.repository.ts` (факты на момент отправки), `winback.service.ts`
  (`plan` / `send` / `sweep`), `winback.module.ts`.
- `src/jobs/email.processor.ts` (тонкий: plan / send / sweep / provider-report), `src/jobs/email.scheduler.ts`
  (страховочный sweep раз в 10 минут), очередь `email` в `src/jobs/queues.ts`.

**Изменения существующего:**
- `SessionsService`: в конце `if (transitioned)` в `finishEarly` и `finishIfDue`, **после `this.pushUpdate(...)`**,
  ставится `winback-plan` с `jobId winback-plan-<id>-<finishedAt ms>` от `session.finishedAt` возвращённой записи —
  как договорено с AURAT-0286. Только при `WINBACK_EMAIL_ENABLED` и известном исходе пробы; ошибка постановки не
  ломает закрытие (лог). Конфликт с 0286 по этим строкам решает тот, кто мёржит вторым.
- Профиль: `PATCH /v1/me` принимает `marketingConsent` и `timeZone` (неизвестный пояс — 400); каждое переключение
  `marketingOptIn` пишет строку согласия (вкл / выкл) под блокировкой строки пользователя; новое согласие снимает
  отписку/жалобу с адреса (не bounce). Канал записи — по `Origin` (WEB / APP).
- Удаление аккаунта: `email_messages` пользователя удаляются, `timeZone` очищается; список подавленных адресов
  остаётся (в нём нет аккаунта, только дайджест).
- `env.schema.ts` + `.env.example`: `WINBACK_EMAIL_ENABLED` (по умолчанию **off**), `WINBACK_EMAIL_STEPS_HOURS`
  (`1,24,72`), `WINBACK_DAILY_CAP` (50), `WINBACK_UNANSWERED_DELAY_MINUTES` (10), `RESEND_API_KEY`,
  `RESEND_WEBHOOK_SECRET`, `EMAIL_FROM`, `EMAIL_REPLY_TO`, `EMAIL_LINK_SECRET`, `EMAIL_SUPPRESSION_KEY`,
  `EMAIL_LINK_BASE_URL`, `WEB_APP_URL` (`https://web.aura-app.cc`). Включение без ключей — отказ на старте.
- OpenAPI (`src/contracts/openapi.ts`): поля патча профиля и тело отписки. `src/contracts/email.ts` — реэкспорт.
- Мелочь: `ad-attribution` сужает решение до ACCEPTED/REJECTED (новое значение `WITHDRAWN` в общем enum).

**Тесты (новые):** `winback-verdict.spec` (каждая причина пропуска/отложки, порядок, сервисное письмо),
`send-window.spec` (окно, DST America/New_York 2027-03-14 и 2027-11-07, Europe/Paris), `winback.service.spec`
(план и его идемпотентность при повторном закрытии, отправка, заголовки List-Unsubscribe только у маркетинга,
отложка с новой задачей, отказ провайдера vs повтор, sweep), `email-links.spec`, `svix-signature.spec`,
`marketing-consent.spec`, `email-urls.spec` (+ разбор отчётов Resend), `render-email.spec` (вступление по
источнику, два варианта шага 2, пустое имя, цена, ни слова об «истекает», без пикселя, экранирование),
`texts/email-texts.spec` (полнота и типографика 23 языков), `email.smoke.spec` (три маршрута по HTTP, включая
one-click формой), дополнения в `env.schema.spec` и `profile.service.spec`.

## Открыто / зависимости

1. **Тег контрактов v0.48.0** — только по слову владельца через манор. До него `package.json` BFF держит
   `@aura/contracts#v0.46.0`, а в `node_modules` слота лежит локальная сборка ветки v0.48.0. Перед коммитом BFF
   (или сразу после тега) зависимость переводится на `#v0.48.0` + `npm install`; без этого чистая установка не
   соберётся.
2. **Четыре секрета** (`RESEND_API_KEY`, `RESEND_WEBHOOK_SECRET`, `EMAIL_LINK_SECRET`, `EMAIL_SUPPRESSION_KEY`) и
   `EMAIL_LINK_BASE_URL` в прод задаёт манор по слову владельца; в коде и `.env.example` значений нет. Вебхук Resend
   (`/webhooks/resend`, события `email.bounced`, `email.complained`) настраивается в Resend там же.
3. **Веб-страница `/email/unsubscribe#t=…`** ещё не существует — зависимость веба после AURAT-0284 (§4.3). Ссылка в
   теле письма ведёт на неё; one-click из почтового клиента (RFC 8058) работает без неё.
4. **Переводы** — сделаны агентом по глоссарию v5, проверены тестами формы, **носителем не вычитаны**. Сомнения
   переводчика: нет глоссарного термина для «free trial»; в BFF копия глоссария всё ещё v3; темы вида
   `{advisor}: …` в языках со склонением (cs, sk, pl, hr, sl, lt, lv, fi, et) — чтобы имя не склонять и не выдавать
   род; приветствия без звательного падежа (cs, pl, hr). Совет — вычитка носителем до включения выключателя.
5. Миграции, отправка и вебхук — проверка вживую только в маноре; выключатель остаётся off до слова владельца.

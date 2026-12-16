# AURAT-0287-005 — Спека исполнения: письма возврата после пробы (контракты v0.48.0 + BFF)

Status: **одобрена владельцем с правками манора** (`006`), правки внесены ниже.
Основание: `AURAT-0285-003` §3, §4.1, §4.2 с правками `AURAT-0285-004` (одобрено владельцем 2026-12-16).
Факты кода: `004-context`. Параллельно: `AURAT-0286` (slave-1, контракты `v0.47.0`).

## 0. Коротко

- Контракты **v0.48.0** поверх v0.47.0 (0286), только добавления: `MarketingConsent`, `timeZone` в
  `PATCH /v1/me`, `EmailUnsubscribeRequest`, тексты согласия `marketing-email-v1`.
- BFF: модуль `modules/email` (Resend по HTTP, шаблоны на 24 языках, токены ссылок, подавление), модуль
  `modules/winback` (последовательность), запись согласия `MARKETING_EMAIL` при каждом переключении, `users.timeZone`.
- Две миграции, одна очередь `winback`, три публичных маршрута, правка удаления аккаунта.
- Всё, что шлёт письма, — за `WINBACK_EMAIL_ENABLED=false`. Записи согласий и `timeZone` пишутся всегда — это
  доказательство согласия, оно нужно до включения.
- Секретов **четыре**, не два: `RESEND_API_KEY`, `EMAIL_LINK_SECRET`, плюс `RESEND_WEBHOOK_SECRET` (подпись svix
  вебхука Resend, без неё вебхук не проверить) и `EMAIL_SUPPRESSION_KEY` (ключ хэша адреса). Вопрос 1.

## 1. Контракты — `aura-contracts`, ветка `feature/v0.48.0-winback-email`

Ветка — от `v0.47.0` (0286), если тег уже есть к началу кода; иначе от `main`, и перед тегом мёрж `v0.47.0`
(конфликт только в README и `package.json`, согласовано с 0286). Тег — манор, по слову владельца.

Новый файл `src/email.ts` (реэкспорт в `index.ts`):

```ts
/** Тексты, на которые человек соглашается рассылкой. Версия — набор текстов; source — какой из них. */
export const MARKETING_EMAIL_CONSENT_VERSIONS = ['marketing-email-v1'] as const;
export const MarketingConsentSource = z.enum(['signup', 'profile', 'trial_end']);
export const MarketingConsent = z.object({
  version: z.enum(MARKETING_EMAIL_CONSENT_VERSIONS),
  language: z.enum(LANGUAGES),
  source: MarketingConsentSource,
});
/** Английский текст каждого места — как SESSION_CONSENT_TEXTS; переводы — у клиентов, закреплены их тестами. */
export const MARKETING_EMAIL_CONSENT_TEXTS = {
  'marketing-email-v1': {
    trial_end: 'Email me this offer — Up to 3 reminders over 3 days, then occasional offers from Aura. Unsubscribe any time.',
    signup: "Yes, I'd like email updates about special offers, exclusive promotions and personalised recommendations from Aura.",
    profile: 'Email updates about offers — Special offers, exclusive promotions and personalised recommendations from Aura, by email.',
  },
} as const;
export const EmailUnsubscribeRequest = z.object({ token: z.string().min(1).max(512) }).strict();
```

`src/profile.ts`, `ProfilePatchRequest` (+2 необязательных поля):
- `marketingConsent: MarketingConsent.optional()` — шлётся только вместе с `marketingOptIn` (без него — 400
  `consent_invalid` на сервере; `.refine` в контракт не ставлю, чтобы не менять тип схемы у клиентов);
- `timeZone: z.string().min(1).max(64).nullable().optional()` — IANA (`Europe/Tallinn`); `null` стирает. Есть ли
  такой пояс — проверяет сервер (400), потому что база поясов у клиента и сервера разная.

README — абзац v0.48.0, `package.json` 0.48.0, тесты контрактов (форма, `strict`, версии, тексты есть на каждый
`source`). Ответ профиля не меняется.

## 2. BFF — данные

### Миграция 1 `20261216120000_marketing_email_enums` (только enum, отдельно — Postgres не даёт использовать
значение в той же транзакции)
- `ConsentKind` += `MARKETING_EMAIL`; `ConsentDecision` += `WITHDRAWN`; `ConsentChannel` += `EMAIL` (отписка из
  письма и жалоба на спам пришли не с веба и не из приложения).

### Миграция 2 `20261216120100_winback_email`
- enum `ConsentSource` (`SIGNUP`, `PROFILE`, `TRIAL_END`, `APP`, `WEB_LEGACY`, `UNSUBSCRIBE`, `COMPLAINT`,
  `LEGACY`); `consents.source ConsentSource NULL`.
- CHECK заново:
  - `consents_kind_references`: + `WHEN 'MARKETING_EMAIL' THEN` ни сессии, ни журнала, ни попытки карты;
  - вместо `consents_banner_only_fields` — `consents_decision_by_kind`: `REJECTED` и `decidedAt` — только
    `AD_MEASUREMENT`; `WITHDRAWN` — только `MARKETING_EMAIL`;
  - `consents_source_by_kind`: `source IS NOT NULL` ⇔ `kind = 'MARKETING_EMAIL'`.
- `users.timeZone TEXT NULL`.
- `email_messages` — одно письмо (или его план):
  `id`, `userId` → users, `sessionId` → sessions (проба, к которой письмо), `kind` (`WINBACK`, `TRIAL_UNANSWERED`),
  `step` (1–3; 0 у `TRIAL_UNANSWERED`), `status` (`SCHEDULED`, `SENDING`, `SENT`, `SKIPPED`, `FAILED`, `BOUNCED`,
  `COMPLAINED`), `skipReason`, `template` (вариант: начало `as_you_asked` / `neutral`, шаг 2 `has_time` / `no_time`),
  `language`, `scheduledFor`, `providerId` (unique), `addressDigest` (хэш адреса, на который ушло — для отписки и
  «адрес сменился»), `sentAt`, `clickedAt`, `createdAt`, `updatedAt`. **Адреса нет.**
  `@@unique([sessionId, kind, step])` — план идемпотентен; индексы `(status, scheduledFor)`, `(userId, sentAt)`.
- `email_suppressions`: `digest` (PK, HMAC-SHA256 адреса ключом `EMAIL_SUPPRESSION_KEY`), `reason`
  (`UNSUBSCRIBED`, `BOUNCED`, `COMPLAINED`), `createdAt`, `updatedAt`. Без `userId` — переживает удаление аккаунта.
- Разовая запись для уже включивших (у манора — 95 с email и согласием): `INSERT INTO consents` строку
  `MARKETING_EMAIL` / `ACCEPTED` / `marketing-email-v0` / `source LEGACY`, язык — `chatLanguage` или `en`,
  канал — `WEB`, если `signupPlatform = WEB`, иначе `APP`; время — время миграции. Только живые аккаунты.

## 3. BFF — согласие и пояс (`PATCH /v1/me`)

`ProfileService.updateProfile` → `UsersRepository.updateProfile(userId, update, consent?)` — строка согласия
пишется **в той же транзакции**, что и `marketingOptIn`:

| Запрос | Что пишется |
|---|---|
| `marketingOptIn` меняется `false → true`, есть `marketingConsent` | `ACCEPTED`, его версия / язык / источник, канал по `Origin` |
| то же без `marketingConsent`, канал `APP` | `ACCEPTED`, `marketing-email-app-v1`, язык `chatLanguage` или `en`, `source APP` |
| то же без `marketingConsent`, канал `WEB` (старая сборка веба) | `ACCEPTED`, `marketing-email-web-v0`, `source WEB_LEGACY` |
| `true → false` | `WITHDRAWN`, источник из `marketingConsent` или `PROFILE` / `APP` по каналу |
| значение не меняется | ничего (кнопка, нажатая второй раз, — не новый акт) |
| `marketingConsent` без `marketingOptIn` | 400 `consent_invalid` |

`marketing-email-app-v1` и `marketing-email-web-v0` — версии только сервера (`modules/consents`), клиенты их не
шлют; тексты — в комментарии (переключатель приложения и два переключателя веба до v1, `AURAT-0285-002`).
При новом `ACCEPTED` снимается подавление `UNSUBSCRIBED` / `COMPLAINED` текущего адреса (человек снова сам
попросил); `BOUNCED` остаётся.

`timeZone`: `isKnownTimeZone` → иначе 400; `null` стирает. `source: trial_end` принимается в любое время — веб
шлёт его из карточки конца пробы и из окна «Continue» (10 минут после конца, правка манора 1); сервер не
проверяет, была ли проба: от источника зависит только начало первого письма.

## 4. BFF — последовательность

### Запуск
`SessionsService` при закрытии пробы (`finishEarly`, `finishIfDue`, только `transitioned` и `outcome != null`)
ставит в очередь `winback` задачу `plan` `{ sessionId }`, `jobId = winback-plan-<sessionId>-<finishedAtMs>`.
Только при `WINBACK_EMAIL_ENABLED=true`. Ошибка очереди не ломает финиш (лог, как у `enqueueNamePush`), страховка —
sweep (ниже). Время — `session.finishedAt` из возвращённой записи (у `finishEarly` это момент нажатия), не
`context.endsAt`. Ставится в конце блока `if (transitioned)`, после `pushUpdate`: 0286 меняет те же два места
(`expectedEndsAt`, `trialExtendableUntil`, ключ `announce-finished-<id>-<finishedAtMs>`) — так конфликт мёржа
будет в пару строк; разрешает тот, кто вливается вторым (договорено со слотом 1).

`WinbackService.plan` читает сессию и создаёт строки `email_messages` (`createMany skipDuplicates` по
`(sessionId, kind, step)`) и отложенные задачи `send` `{ messageId }`, `jobId = winback-send-<id>-<scheduledForMs>`:
- `USED`, `NO_SHOW` → шаги 1–3 на `finishedAt + WINBACK_EMAIL_STEPS_HOURS` (1, 24, 72 ч), сразу сдвинутые в
  окно отправки по поясу на момент плана;
- `UNANSWERED` → `TRIAL_UNANSWERED` на `finishedAt + 10 мин` и те же шаги 1–3 (в них строка о возвращённой
  пробе).

**Продление пробы в окне (AURAT-0286).** Продление — та же строка `sessions`: после него проба снова закрывается
с `USED` и новым `finishedAt`, задача `plan` с новым `jobId` приходит второй раз, но строки уже есть — план не
меняется. Письмо не уходит, потому что проверка в момент отправки видит потраченный оффер (`firstSessionOfferUsed`
учитывает продление №1 с `baseKind FIRST_SESSION`) и пишет `offer_used`. Первое письмо — через 1 ч, окно продления
(5 мин) и «Continue» (10 мин) к этому времени закрыты.

### Отправка — решение в момент отправки
`send(messageId)`: строка не `SCHEDULED` или `scheduledFor` в будущем → ничего (повтор / устаревшая задача).
Факты собирает репозиторий одним проходом, решает чистая функция `winbackVerdict(facts, now)` →
`send` / `skip(reason)` / `defer(until)`. Порядок для шагов 1–3:

| # | Условие | Итог |
|---|---|---|
| 1 | `WINBACK_EMAIL_ENABLED=false` | skip `disabled` |
| 2 | аккаунт удаляется / удалён | skip `account_deleted` |
| 3 | нет email | skip `no_email` |
| 4 | `marketingOptIn = false` | skip `no_consent` |
| 5 | адрес в `email_suppressions` | skip `suppressed` |
| 6 | адрес не тот, на который ушёл первый отправленный шаг этой пробы | skip `email_changed` |
| 7 | оффер потрачен (`firstSessionOfferUsed`, в т. ч. продление пробы) или унаследован от удалённого номера | skip `offer_used` |
| 8 | есть оплаченная сессия или продление (`costMinor > 0`, не возвращённая целиком) | skip `paid` |
| 9 | есть `SCHEDULED` / `ACTIVE` сессия | skip `session_booked` |
| 10 | после этой пробы есть новая проба (вернулась `unanswered` и взята снова) | skip `superseded` — свою последовательность ведёт новая |
| 11 | человек писал в чат за последний час | defer → час после его последнего сообщения (в окне), причина в журнале `recently_active` (правка манора 1) |
| 12 | рекламное письмо этому человеку ушло < 24 ч назад | defer → то время + 24 ч (в окне) |
| 13 | вне окна 9:00–20:00 по поясу | defer → ближайшие 9:00 |
| 14 | `WINBACK_DAILY_CAP` рекламных писем за 24 ч уже ушло | skip `daily_cap` |

Пояс: `users.timeZone`; нет — для `+1` `America/New_York` с окном 12:00–20:00, иначе `Europe/Paris` 9:00–20:00
(`AURAT-0285-003` §3.2). **Следствие п. 12:** шаг 2 стоит на 24 ч после конца пробы, шаг 1 — на 1 ч, между ними
23 ч → шаг 2 фактически уходит ~на 25-м часу (через 24 ч после шага 1). Это честное следование правилу «не больше
1 рекламного письма в 24 ч».

`TRIAL_UNANSWERED` (сервисное, без согласия): 1, 2, 3, `suppressed` только для `BOUNCED` / `COMPLAINED`,
`superseded` (уже взял новую пробу или забронировал). Окна нет: письмо о том, что только что произошло. В потолок
`WINBACK_DAILY_CAP` и в «1 в 24 ч» не входит.

Отправка: `SCHEDULED → SENDING` условным `UPDATE` (две задачи одного письма не пошлют дважды), затем Resend с
`Idempotency-Key = messageId`; успех → `SENT`, `providerId`, `sentAt`, `addressDigest`; временная ошибка
(сеть, 429, 5xx) → назад в `SCHEDULED` и повтор BullMQ; постоянная (4xx) → `FAILED`. Defer — новый
`scheduledFor` и новая задача.

Sweep `winback-sweep` каждые 10 мин: `SCHEDULED` с `scheduledFor` старше 5 мин → задача `send` (потерянная
задача); `SENDING` старше 10 мин → снова `send` (Resend отбросит дубль по ключу идемпотентности, 24 ч).

### Содержание писем
- Язык: рекламные — язык последней записи `ACCEPTED` согласия; `TRIAL_UNANSWERED` — язык коробки Terms пробы,
  иначе `chatLanguage`, иначе `en`.
- Начало шага 1: `source` последней `ACCEPTED` = `TRIAL_END` → «As you asked, here's your welcome offer…»;
  иначе нейтральное «Thanks for trying a free reading with {{advisor}}. Your welcome offer is saved: 50% off your
  next session.» (правка манора 2).
- Шаг 2: есть ли у советника свободный слот в ближайшие 24 ч — `SessionsService.getAvailability(null, …)` на
  момент отправки → `has_time` («See {{advisor}}'s times») / `no_time` («Choose an advisor»).
- Цена: самый короткий блок `SESSION_BLOCK_MINUTES` × цена советника на момент отправки; полная и −50%
  (`firstSessionDiscount`), формат `Intl.NumberFormat` языка, USD.
- Тексты — `AURAT-0285-003` §3.2–3.3 дословно (английский), подвал с адресом Silvermind OÜ, Reply-To.
  Без вопроса брони, квиза, темы; без «expires». Имя пусто → «Hi there,».
- 24 языка: разговорник `modules/email/texts/<lang>.ts` по правилам `campaigns/texts/index.ts` (глоссарий
  приложения v3, обращение языка, `avoid`-формы), перевод делаю в этой задаче; спека разговорника проверяет
  полноту, плейсхолдеры, запрещённые слова.
- HTML — простая таблица без картинок и без пикселя открытия, плюс текстовая версия. Заголовки
  `List-Unsubscribe: <https://api…/v1/email/unsubscribe?t=…>` и `List-Unsubscribe-Post: List-Unsubscribe=One-Click`
  только у рекламных.

## 5. BFF — маршруты

| Маршрут | Что делает |
|---|---|
| `GET /v1/e/:token` (публичный) | клик: первая отметка `clickedAt`, 302 на `WEB_APP_URL` + путь + `utm_source=email&utm_campaign=trial_winback&utm_content=<kind>-<step>`. Пути: `/advisors/{id}?book=1` (шаги 1, 2 `has_time`, 3, `TRIAL_UNANSWERED`; `{id}` — `Advisor.id`, его же веб ставит в `paths.advisor`), `/match` (шаг 2 `no_time`). Плохой токен → 302 на главную |
| `POST /v1/email/unsubscribe` (публичный, лимит 30/мин на IP) | токен из тела JSON (`EmailUnsubscribeRequest`, страница веба `/email/unsubscribe#t=…`) или из `?t=` (RFC 8058, тело формы `List-Unsubscribe=One-Click` от почтового клиента). В одной транзакции: `marketingOptIn=false` + `WITHDRAWN` / `UNSUBSCRIBE` / канал `EMAIL` или `WEB`, подавление `UNSUBSCRIBED` адреса письма (`addressDigest`). Идемпотентно, всегда 200 — и на неизвестный токен, чтобы не служить оракулом |
| `POST /webhooks/resend` (публичный, без лимита, `VERSION_NEUTRAL` как Stripe) | подпись svix (`svix-id`, `svix-timestamp` ±5 мин, `svix-signature`, HMAC-SHA256 по `RESEND_WEBHOOK_SECRET`) до разбора тела → задача `resend-event` `{ type, providerId }`. `email.bounced` (постоянный) → `BOUNCED` + подавление; `email.complained` → `COMPLAINED` + подавление + `WITHDRAWN` / `COMPLAINT`. Письмо не наше (Chatwoot шлёт через тот же аккаунт Resend) → пропуск. Без секрета — 503 |

Страницы веба `/email/unsubscribe` пока нет — веб-задача после `AURAT-0284` (зависимость, `006`); отписка в один
клик по RFC 8058 работает и без неё.

Токен ссылки: AES-256-GCM (ключ из `EMAIL_LINK_SECRET` через HKDF, своё назначение у клика и отписки) над
`{ id письма, назначение }` → base64url ~70 символов. Ни адреса, ни id в открытом виде, подделка не проходит,
срока нет (отписка обязана работать ≥ 30 дней).

## 6. BFF — удаление аккаунта и выключатель

- `removePersonalRows` += `emailMessage.deleteMany`. Согласия — у надгробия, как все `consents`. Подавления не
  трогаются (в них нет `userId`).
- Env (схема + `.env.example` без значений):
  `WINBACK_EMAIL_ENABLED` (false), `WINBACK_EMAIL_STEPS_HOURS` (`1,24,72`), `WINBACK_DAILY_CAP` (50),
  `WINBACK_UNANSWERED_DELAY_MINUTES` (10), `RESEND_API_KEY` (`re_…`), `RESEND_WEBHOOK_SECRET` (`whsec_…`),
  `EMAIL_FROM` (`Aura <hello@send.aura-app.cc>`), `EMAIL_REPLY_TO` (`support@aura-app.cc`),
  `EMAIL_LINK_SECRET` (≥ 32), `EMAIL_SUPPRESSION_KEY` (≥ 32), `EMAIL_LINK_BASE_URL` (публичный адрес BFF),
  `WEB_APP_URL` (`https://web.aura-app.cc` — на `aura-app.cc` только лендинг и юртексты, правка манора 2).
  `WINBACK_EMAIL_ENABLED=true` без `RESEND_API_KEY`, `EMAIL_LINK_SECRET`, `EMAIL_SUPPRESSION_KEY`,
  `EMAIL_LINK_BASE_URL`, `WEB_APP_URL` — сервис не стартует. Выключено — ключи необязательны, прод стартует как
  сейчас. Маршруты клика и отписки работают при заданном `EMAIL_LINK_SECRET` (иначе 404).
- Откат: выключатель off — новые планы не ставятся, задачи в очереди пишут `skip disabled`.

## 7. Файлы

Новые: `src/modules/email/` (`email.module.ts`, `resend-mailer.ts` + порт `mailer.port.ts`, `email-links.ts`
(токены), `email-address-digest.ts`, `email-suppressions.repository.ts` + prisma, `render/` (шаблон, HTML, текст),
`texts/` (24 языка), `unsubscribe.controller.ts`, `email-click.controller.ts`, `resend-webhook.controller.ts`,
`svix-signature.ts`), `src/modules/winback/` (`winback.module.ts`, `winback.service.ts`, `winback-verdict.ts`,
`send-window.ts`, `winback.repository.ts` + prisma), `src/jobs/winback.processor.ts`, `winback.scheduler.ts`,
`src/modules/consents/marketing-consent.ts`, две миграции.
Правки: `prisma/schema.prisma`, `jobs/queues.ts` (+ `queues.spec`), `jobs/jobs.module.ts`, `app.module.ts`,
`config/env.schema.ts` (+ spec), `.env.example`, `modules/profile/profile.service.ts`,
`modules/auth/users.repository.ts` + prisma, `modules/consents/consent.ts`, `modules/sessions/sessions.service.ts`
(+ module, очередь), `modules/account/prisma-account-erasure.repository.ts`, `contracts/openapi.ts`,
`package.json` (`@aura/contracts#v0.48.0`).

## 8. Тесты (чистые, без БД / Redis / Resend)

- `winbackVerdict`: по одному тесту на каждую строку таблицы §4 и на порядок (skip раньше defer).
- Окно: 9:00 / 20:00 края, ночь → 9:00, переход на летнее и зимнее время (`America/New_York` 14.03 и 07.11.2027,
  `Europe/Paris`), запасной пояс для `+1` и остальных.
- Токены: туда-обратно, подмена байта, чужое назначение (клик ≠ отписка), чужой ключ.
- svix: верная подпись, неверная, старый `timestamp`, несколько подписей в заголовке.
- Согласие в профиле: каждая строка таблицы §3; снятие подавления.
- План: идемпотентность (`plan` дважды, после продления), `jobId`, шаги `UNANSWERED`.
- Рендер: начало по источнику, варианты шага 2, пустое имя, цена, нет «expires», `List-Unsubscribe` только у
  рекламных; разговорник — полнота 24 языков, плейсхолдеры, глоссарий.
- Env: выключатель без ключей не стартует, выключено — стартует.
- Контроллеры (smoke через Fastify inject с фейками): 302, 200 на любой токен, 400/503 вебхука.
Плюс lint, typecheck, build. Живое письмо — только в маноре на bff-dev после мёржа.

## 9. Порядок и оценка

1. Контракты v0.48.0 (0,5 дня) → ревью → тег по слову владельца.
2. BFF: данные и согласие (1) → почтовый модуль и токены (1) → последовательность (1) → тексты 24 языков (1) →
   маршруты, вебхук, удаление, тесты (1). Итого ~4–5 дней, как в `AURAT-0285-003`.
3. Коммит в ветку, мёрж в `develop` — только по слову владельца. На bff-dev манор задаёт ключи Resend dev и
   проверяет письмами на тестовые адреса.

## 10. Вопросы

1. **Секреты.** Нужны ещё `RESEND_WEBHOOK_SECRET` (без него вебхук bounce / complaint не проверить) и
   `EMAIL_SUPPRESSION_KEY`. *Рекомендация: отдельный ключ подавления.* Выводить его из `EMAIL_LINK_SECRET` нельзя:
   смена ключа ссылок молча обнулила бы список отписавшихся. Вариант: вывести и запретить менять `EMAIL_LINK_SECRET`.
2. **Шаг 2 на ~25-м часу** из-за правила «1 рекламное письмо в 24 ч» (§4, п. 12). *Рекомендация: так и
   оставить.* Вариант: правило не применять внутри одной последовательности.
3. **Потолок `WINBACK_DAILY_CAP`** — сверх него шаг пропускается (`daily_cap`), а не переносится.
   *Рекомендация: пропуск* (при ~10 пробах в день до потолка 50 далеко; перенос копил бы хвост). Вариант: перенос на
   завтра.

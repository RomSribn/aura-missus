# AURAT-0227-005 — spec (v2)

Type: task (без нового feature-файла; источник `AURAI-0015` §4, §10, «Задачи после решений» п. 3).
Репо: `aura-contracts` (v0.36.0) + `aura-bff`. Пара на вебе — `AURAT-0228`.
Status: in-progress — одобрено владельцем 2026-12-07 (`008`), код написан (`009`), ждёт ревью в IDE.

## Цель

BFF знает, откуда пришёл человек с рекламы, и помнит его выбор в баннере cookie. Тем, кто нажал
«Accept», BFF сам отправляет в Meta три события: регистрацию, старт оплаты картой и покупку. У
пикселя веба тот же `event_id`, поэтому Meta сводит дубли. Всё за флагами, по умолчанию выключено.

## 1. Контракты — `@aura/contracts` v0.36.0

Новый файл `src/ad-attribution.ts`. Существующие формы не меняются, только добавляется
необязательное поле в `CardTopUpRequest`.

```ts
/** Версия текста баннера. Правила — как у согласий 0216: клиент берёт версию только отсюда,
 *  веб закрепляет 24 перевода тестом. До первого включения на проде текст можно править
 *  внутри ads-v1, после — только новой версией. */
export const AD_CONSENT_VERSIONS = ['ads-v1'] as const;

/** Английский текст, на который даётся согласие: тело баннера и описание категории ads.
 *  Остальные строки баннера (заголовок, кнопки) — строки веба. */
export const AD_CONSENT_TEXTS = {
  'ads-v1': { body: '…', adsCategory: { title: '…', description: '…' } },
} as const;

export const AdConsent = z.object({
  version: z.enum(AD_CONSENT_VERSIONS),
  decision: z.enum(['accepted', 'rejected']),
  language: z.enum(LANGUAGES),        // язык, на котором показан баннер
  decidedAt: z.string().datetime(),   // когда нажали, часы браузера; см. §2
});

/** Первое касание. Веб собирает его при первом визите и только после «Accept». */
export const AdFirstTouch = z.object({
  utmSource / utmMedium / utmCampaign / utmContent / utmTerm: z.string().trim().min(1).max(256).optional(),
  fbc: FbcString.optional(),          // собран из fbclid: fb.1.<ms>.<fbclid>
  landingPath: z.string().max(512).regex(/^\/[^?#]*$/),  // путь без query и hash
  firstVisitAt: z.string().datetime(),
});

/** Тело POST /v1/me/ad-attribution и поле CardTopUpRequest.adAttribution. */
export const AdAttribution = z.object({
  consent: AdConsent,
  firstTouch: AdFirstTouch.optional(),
  fbc: FbcString.optional(),             // текущие куки _fbc / _fbp — для сопоставления в Meta
  fbp: FbpString.optional(),
}).superRefine(/* при decision 'rejected' поля firstTouch, fbc и fbp запрещены */);

export const AdAttributionResponse = z.object({
  /** Не null — BFF засчитал этот вход как регистрацию и отправит CompleteRegistration
   *  с этим id. Веб шлёт пиксельный CompleteRegistration с тем же eventID. */
  completeRegistrationEventId: z.string().uuid().nullable(),
});

// CardTopUpRequest: + adAttribution: AdAttribution.optional()
```

**Форматы.**
- `FbcString` — `^fb\.\d\.\d{10,13}\..+$`, длина до 1024.
- `FbpString` — `^fb\.\d\.\d{10,13}\.\d+$`, длина до 256.
- Слишком длинный `fbclid` веб отбрасывает, а не обрезает: обрезанный Meta не сопоставит.

**Битая атрибуция не роняет оплату.**
- `CardTopUpRequest.adAttribution` терпимое. Невалидное значение сервер отбрасывает и пишет warn
  в лог; оплата идёт дальше.
- В контракте так и написано: «никогда не 400 из-за этого поля».
- В BFF схема запроса принимает поле как `unknown`, а `AdAttribution` разбирается отдельно
  через `safeParse` в сервисе атрибуции. Так тип для клиентов остаётся строгим.
- На `POST /v1/me/ad-attribution` невалидное тело — 400, как обычно.

**Комментарии контракта для веба.**
- `event_id` пикселя: у InitiateCheckout и Purchase — `paymentId` попытки, у
  CompleteRegistration — `completeRegistrationEventId` из ответа.
- Пиксель не передаёт ни телефон, ни uid, ни `external_id`, даже хэшем. Дубли сводит `event_id`,
  а `fbp` у пикселя и CAPI общий.

**Выпуск.**
- Ветка `feature/v0.36.0-ad-attribution` в aura-contracts → «да» владельца → мёрж в `main` и
  тег `v0.36.0`.
- После этого BFF и веб поднимают зависимость.

**Тексты `ads-v1`.** Черновик координатора (en) кладу в `AD_CONSENT_TEXTS`, финальные слова — по
«да» владельца:
- `body`: «We use only what the site needs to work. With your OK, we'll also use Meta's pixel to
  see which of our ads bring people to Aura — it sets cookies and tells Meta when you visit, sign
  up and pay. You can change your mind any time in Cookie settings.»
- `adsCategory`: «Ad measurement (Meta)» — «Meta's pixel sets cookies. The pixel and our server
  tell Meta about your visit, sign-up and payments, with your IP address, browser and a hashed
  copy of your phone number, so we can see which ads work.»
- «Cookies on Aura» (заголовок) — строка веба, в контракт не идёт.

## 2. Согласие — ещё один вид в `consents`

Да, это та же таблица `AURAT-0216`, append-only. Различия:

- новый `ConsentKind` `AD_MEASUREMENT`;
- новая колонка `decision` (`ACCEPTED` | `REJECTED`, default `ACCEPTED`). У старых строк будет
  `ACCEPTED`. Отказ — тоже запись: это доказательство, что мы его уважали;
- новая колонка `decidedAt` (nullable) — время нажатия по часам браузера, как прислал веб.
  - Записывается только для этого вида.
  - Это реальное свидетельство: выбор делают до входа, а сервер узнаёт о нём позже.
  - Значение из будущего (больше чем на 5 минут) или старше 400 дней не пишется.
- время записи — по часам сервера, правило 0216 не меняется. Поле в Prisma переименовывается в
  `recordedAt` с `@map("accepted_at")`: у строки `REJECTED` имя `acceptedAt` вводило бы в
  заблуждение. Миграции БД это не требует, меняются только обращения в коде;
- `channel` — по Origin, как сейчас;
- текущий выбор человека — его **последняя** строка `AD_MEASUREMENT`.
  - Новая строка пишется, только если версия или решение отличаются от последней.
  - Повторный вызов с тем же выбором ничего не пишет.

## 3. Источник и контекст браузера — новая таблица `ad_attributions`

Одна строка на пользователя (PK `userId`). Существует только у того, кто нажал «Accept».

| Колонки | Что | Когда пишется |
|---|---|---|
| `utmSource…utmTerm`, `firstFbc`, `landingPath`, `firstVisitAt` | первое касание; `firstVisitAt` — время первого визита по браузеру | **один раз**: если первого касания ещё нет (`UPDATE … WHERE first_visit_at IS NULL`); позже присланное не перезаписывает |
| `firstTouchSavedAt` | когда сервер сохранил первое касание (часы сервера) | вместе с ним |
| `fbc`, `fbp`, `ipAddress`, `userAgent`, `contextOrigin`, `contextAt` | последний контекст браузера — для сопоставления в Meta и `event_source_url` | при каждом вызове с `accepted` (вход, старт оплаты) |
| `registrationEventId`, `registrationAt` | регистрация засчитана | один раз (§4) |

**Что пишется в контекст.**
- IP — `request.ip`. Координатор проверил: `bff.aura-app.cc` резолвится прямо в Coolify, без
  Cloudflare. При `trustProxy: 1` это адрес клиента.
- UA — заголовок `User-Agent`, до 512 символов.
- `contextOrigin` — Origin запроса из `WEB_ALLOWED_ORIGINS`.

**Контекст живёт не дольше 7 дней** — это минимизация, так и будет написано в Privacy §12.
- При чтении контекст старше 7 дней не используется.
- Раз в час чистка обнуляет колонки контекста, у которых `contextAt` старше 7 дней. Это
  повторяемый job в очереди атрибуции, как у остальных sweep.
- Контекст обновляется при входе и при каждом старте оплаты, так что для событий его хватает.

**Отказ после согласия** («Reject» в «Cookie settings» или отзыв):
- колонки касания и контекста обнуляются;
- остаются только отметки о регистрации, чтобы событие не ушло повторно.

**Удаление аккаунта** (`AURAT-0042`) удаляет строку. Строки `consents` остаются, как остальные
согласия.

## 4. Маршруты и границы модулей

### Модули

- **`ad-attribution`** (новый):
  - маршрут `/me/ad-attribution`;
  - согласие, первое касание, контекст, регистрация;
  - решение «слать или нет»;
  - очередь `ad-conversions` с процессором и почасовой чисткой контекста.

  Доменный сервис `AdAttributionService` наружу отдаёт только:
  - `record(user, attribution, request context)` — для маршрута и старта оплаты;
  - `topUpStarted(user, topUp)`;
  - `topUpCredited(topUp)`.
- **`meta`** (новый): `MetaConversionsPort` и адаптер Graph API. Тип Meta и форма запроса за его
  пределы не выходят — как у Stripe и Chatwoot.
- **`wallet`** не знает ни про Meta, ни про очередь: `CardTopUpService` зовёт только
  `AdAttributionService`.

### `POST /v1/me/ad-attribution` — новый, тело `AdAttribution`, ответ 200 `AdAttributionResponse`

**Когда веб зовёт:**
- сразу после входа, если выбор в баннере уже сделан;
- при каждом выборе вошедшего: в баннере, в «Cookie settings», при отзыве.

Выбора нет — веб не зовёт.

**Что делает BFF:**
1. Флаг `AD_ATTRIBUTION_ENABLED` выключен → `{ completeRegistrationEventId: null }`, ничего не
   пишется. Ответ тот же, что при включённом флаге: вебу не нужно знать о флаге.
2. Записать согласие (§2).
3. `rejected` → обнулить источник и контекст (§3), ответ `null`.
4. `accepted` → сохранить первое касание (один раз) и контекст.
5. **Регистрация.** Строка `users` создана не раньше чем за час до вызова, и регистрация ещё не
   засчитана:
   - создать `registrationEventId` (uuid);
   - поставить `CompleteRegistration` в очередь;
   - вернуть id.

   Иначе вернуть `null`; при повторном вызове id второй раз не выдаётся.
   - Так считается только новый аккаунт. Человек из приложения, впервые вошедший на вебе, — не
     регистрация: строка `users` у него старая.
   - Кто при входе нажал «Reject», а позже «Accept», регистрацией уже не будет: окно прошло.

### `POST /v1/wallet/top-ups/card` — плюс `adAttribution`

- Учитывается только у **новой** попытки, как `termsConsent`.
- Поле терпимое (§1). Невалидное отбрасывается с warn. Ошибка в `record` тоже не роняет старт:
  warn, и оплата идёт дальше.
- После того как Stripe создал сессию, `CardTopUpService` зовёт `topUpStarted` →
  `InitiateCheckout` с `event_id` = `paymentId`.
  - Одно событие на `paymentId`.
  - Веб шлёт пиксель в той же точке.
  - Смена суммы — новая попытка и новое событие: так устроен поток Elements.

### Зачисление — `CardTopUpService.apply`, `outcome.status === 'credited'`

- После коммита — `topUpCredited` → `Purchase`:
  - `event_id` = `paymentId`;
  - `value` = `amountMinor / 100`, `currency` = `USD`;
  - `event_time` = `settledAt`.
- Это единственная точка зачисления: сюда приходят и вебхук, и status-роут, и sweep, поэтому
  событие не теряется ни на одном пути.
- Ручное зачисление из `REVIEW` события не даёт.

## 5. Conversions API

**Запрос.**
- `POST https://graph.facebook.com/{META_GRAPH_API_VERSION}/{META_DATASET_ID}/events`.
- Токен — в теле, не в URL. `test_event_code` — если задан.

**Очередь `ad-conversions`.** Job = `{ eventName, eventId, userId, eventTime, topUpId? }`.
- Только id и время: ни IP, ни UA, ни номера в Redis. Процессор читает контекст из
  `ad_attributions`.
- `jobId` = `capi:<event>:<eventId>`, повтор второй раз не ставится.
- 5 попыток с экспоненциальной паузой.

**Повторы Graph API.**
- Повтор:
  - 5xx;
  - сетевая ошибка;
  - `error.is_transient: true`;
  - коды троттлинга 4, 17, 32 и 613 (приходят с HTTP 400).
- Остальные 4xx (неверный токен, неверные данные) не повторяются: `error` в лог с кодом и
  `fbtrace_id`.

**Проверка перед отправкой** (процессор тонкий, решает `AdAttributionService`). Отправка идёт,
только если на момент отправки:
- `META_CAPI_ENABLED` включён;
- последний выбор — `accepted`;
- контекст не старше 7 дней и в нём есть `userAgent`;
- `event_time` не старше 7 дней — у Purchase это `settledAt`. Это ограничение Meta.

Не прошло — job завершается без отправки, строка `info` без персональных данных.

**Событие.**
- `event_name`, `event_time` (unix, с), `event_id`, `action_source: 'website'`.
- `event_source_url` — `contextOrigin` из контекста, у всех трёх событий.
- `user_data`:
  - `ph` — SHA-256 от E.164 без «+»;
  - `external_id` — SHA-256 от Firebase uid; только в CAPI, пиксель его не передаёт;
  - `fbc`, `fbp`, `client_ip_address`, `client_user_agent` — без хэша, как требует Meta.
- `custom_data` — `{ value, currency: 'USD' }` у InitiateCheckout и Purchase.

**Ни вход, ни оплата не зависят от Meta.** Отправка всегда идёт через очередь. Если Redis не
принял job — warn, ответ запроса тот же.

## 6. Конфиг (`env.schema.ts`, проверка при старте)

| Переменная | По умолчанию | Что |
|---|---|---|
| `AD_ATTRIBUTION_ENABLED` | `false` | хранить согласие, источник и контекст |
| `META_CAPI_ENABLED` | `false` | слать события; требует `AD_ATTRIBUTION_ENABLED` и две переменные ниже |
| `META_DATASET_ID` | — | ID датасета (пикселя), только цифры |
| `META_CAPI_ACCESS_TOKEN` | — | секрет, не логируется |
| `META_TEST_EVENT_CODE` | — | для bff-dev; на проде не задаётся |
| `META_GRAPH_API_VERSION` | `v25.0` | версию сверю с документацией Meta при написании кода |

- На проде оба флага остаются выключены, пока не опубликован Privacy §12 (координатор).
- `.env.example` и `README` — дополнить.

## 7. Логи и PII

- В логах нет номера, uid, IP, UA, fbc/fbp и токена.
- Пишется только:
  - имя события;
  - `eventId` или id попытки;
  - `events_received` и `fbtrace_id` из ответа Meta;
  - код ошибки.
- Тело ответа Meta в лог не пишется.

## 8. Решения (координатор manor-1d, 2026-12-07)

- **В1** — два флага: да.
- **В2** — при отзыве стирать источник и контекст: да.
- **В3** — хранить `decidedAt`: да.
- **В4** — окно регистрации 1 час: да.
- **В5** — английский текст `ads-v1` в v0.36.0: `body` и категория `ads` (§1). Финальные слова —
  по «да» владельца.

## 9. Проверка

**В слоте (чистые тесты):**
- нормализация и хэши;
- сборка события;
- первое касание пишется один раз;
- новая строка согласия только при смене выбора;
- `superRefine` при `rejected`;
- терпимое `adAttribution` в старте оплаты: битое поле → warn, оплата идёт;
- окно и одноразовость регистрации;
- флаги выключены → ничего не пишется и не ставится;
- ошибка `record` не роняет старт;
- классификация ответов Graph API: 5xx, `is_transient`, коды 4/17/32/613 → повтор; прочие 4xx →
  без повтора;
- отсечки 7 дней (`event_time` и возраст контекста);
- процессор не шлёт без согласия;
- чистка обнуляет только старый контекст.

Плюс lint, typecheck, build, миграция Prisma (`migrate diff`).

**В маноре после мёржа:**
- миграция;
- вызов `ad-attribution` и старт оплаты против dev-базы;
- события с `META_TEST_EVENT_CODE` видны в Test events Meta Events Manager;
- дедупликация с пикселем веба — вместе с `AURAT-0228` на web-dev.

**От владельца до живой проверки:** датасет (пиксель) в Events Manager, токен CAPI — сразу в
Coolify bff-dev, test event code.

## Не в скоупе

- баннер, пиксель, захват UTM на вебе — `AURAT-0228`;
- тексты Privacy §12 — координатор;
- Android — `AURAT-0088`;
- события шагов воронки — `AURAT-0127`;
- события Play / App Store.

# AURAT-0227-009 — execute

Date: 2026-12-07. Код по спеке 005 v2. Ничего не закоммичено; всё в staged для ревью в IDE.

## aura-contracts — ветка `feature/v0.36.0-ad-attribution` (от main `a610947`)

- `src/ad-attribution.ts` (новый):
  - `AD_CONSENT_VERSIONS` (`ads-v1`), `AD_CONSENT_TEXTS['ads-v1']` (`body` + `adsCategory`,
    черновик координатора);
  - `AdConsent`, `AdFirstTouch`, `AdFbc` (≤ 1024), `AdFbp` (≤ 256);
  - `AdAttribution` (`superRefine`: при `rejected` нельзя `firstTouch` / `fbc` / `fbp`);
  - `AdAttributionResponse`.
- `card-top-up.ts`: `CardTopUpRequest.adAttribution?` с пометкой «никогда не 400».
- `index.ts`, `README.md` (строка модуля, абзац v0.36.0), `package.json` 0.36.0.
- typecheck и build проходят. Мёржа и тега нет — с «да» владельца.

## aura-bff — ветка `feature/AURAT-0227-ad-attribution`

**Схема и миграции.**
- `prisma/schema.prisma`:
  - `ConsentKind.AD_MEASUREMENT`, enum `ConsentDecision`;
  - `Consent.decision`, `Consent.decidedAt`;
  - `acceptedAt` → `recordedAt` с `@map("acceptedAt")` (колонка и индекс не меняются);
  - модель `AdAttribution` (`ad_attributions`).
- Миграции:
  - `20261207120000_ad_consent_kind` — только `ADD VALUE`, отдельным файлом: значение
    используется в CHECK следующей миграции;
  - `20261207120100_ad_attribution` — колонки `consents`, пересобранный
    `consents_kind_references` (строка `AD_MEASUREMENT`), новый CHECK
    `consents_banner_only_fields`, таблица `ad_attributions` с CHECK «группа целиком или
    пусто».

  SQL сверен с `prisma migrate diff` от прежней схемы.

**Модули.**
- `modules/meta/` (новый, sealed):
  - `ConversionsPort` — доменные типы `registration` / `checkout` / `purchase`; ошибки
    `ConversionsUnavailableError` (повтор) и `ConversionsRejectedError` (без повтора);
  - `MetaConversionsClient`: имена событий Meta, нормализация и SHA-256 номера, SHA-256 uid.
    Токен — в теле. Повтор при 5xx, 429, `is_transient` и кодах 4/17/32/613;
  - `MetaModule` — `null` при выключенном `META_CAPI_ENABLED`.
- `modules/ad-attribution/` (новый):
  - контроллер `POST /v1/me/ad-attribution`;
  - `AdAttributionService`: `record`, `recordForTopUp` (`safeParse` + warn, не бросает),
    `topUpStarted`, `topUpCredited`, `deliver`, `sweepContexts`;
  - репозиторий: согласие пишется только при смене выбора; первое касание — один раз;
    контекст; отказ обнуляет касание и контекст; регистрация — `updateMany` с окном по
    `users.createdAt`.
- `jobs/`:
  - очередь `ad-conversions` (5 попыток с 30 с, в job только id и время);
  - `AdConversionsProcessor` — тонкий: отказ Meta → `UnrecoverableError`;
  - `AdConversionsScheduler` — почасовая чистка контекста. Работает и при выключенных флагах:
    собранное раньше всё равно должно стереться.
- `wallet`:
  - `CardTopUpService.start` — `recordForTopUp` для новой попытки, `topUpStarted` после
    созданной сессии Stripe;
  - `apply` — `topUpCredited` после зачисления;
  - схема запроса BFF принимает `adAttribution` как `unknown`;
  - контроллер передаёт IP и User-Agent;
  - `WalletModule` импортирует `AdAttributionModule`.
- `account`: удаление аккаунта удаляет строку `ad_attributions`.

**Конфиг и документация.**
- `config/env.schema.ts`:
  - `AD_ATTRIBUTION_ENABLED`, `META_CAPI_ENABLED`, `META_DATASET_ID`, `META_CAPI_ACCESS_TOKEN`,
    `META_TEST_EVENT_CODE`, `META_GRAPH_API_VERSION` (`v25.0`);
  - `requireMetaCapiConfig`;
  - `.env.example`.
- `contracts/ad-attribution.ts`, `openapi.ts` (схемы маршрута и поля в старте оплаты),
  README (модули и абзац API).

**Тесты.**
- `ad-attribution.service.spec` — 25;
- `meta-conversions.client.spec` — 18;
- `ad-conversions.processor.spec` — 4;
- env — 6;
- оплата картой — 6;
- удаление аккаунта — дополнен мок.

Всего 3249 / 3249, lint, typecheck, build — зелёные.

## Отклонения от спеки

- Процессор и планировщик лежат в `src/jobs/`, как все процессоры репо (правило TECH-DEBT #3 —
  jobs отделимы в отдельный worker). Решения «слать или нет» в них нет, оно в
  `AdAttributionService`.
- Если `_fbc` в текущем контексте нет, CAPI берёт `fbc` первого касания (то же значение клика).
- Purchase и для зачисления, пришедшего через status / cancel / sweep, — одна точка `apply`.

## Открыто / до мёржа

1. **Выпуск контрактов v0.36.0** (с «да» владельца). Затем `npm install` в BFF: обновить
   `package-lock.json`. Сейчас `package.json` указывает `#v0.36.0`, а lock ещё на v0.35.0 —
   `npm ci` до выпуска не пройдёт. Локально контракты подложены в `node_modules` вручную.
2. Финальные слова `ads-v1` — подтверждение владельца при выпуске контрактов.
3. В маноре после мёржа:
   - миграции;
   - ручная проверка маршрута и старта оплаты;
   - Test events в Meta (нужны датасет, токен, test event code от владельца);
   - дедуп с пикселем — вместе с `AURAT-0228`.
4. `AURAI-0015` §3 (строка «Пиксель, UTM… — нет ничего; BFF не хранит источник») поправить при
   закрытии.

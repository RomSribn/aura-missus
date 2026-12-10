# AURAT-0230-010 — Execute

Date: 2026-12-09 · slot slave-2 · branch `feature/AURAT-0230-app-ota-updates` (app), по спеке `007` с замечаниями `008`.

## Что сделано

### Приложение (Android)
- `@hot-updater/react-native` 1.2.0; CLI `hot-updater`, `@hot-updater/aws`, `@hot-updater/standalone` 1.2.0 (dev).
- `MainApplication.kt`: `jsBundleFilePath = HotUpdater.getJSBundleFile(...)` в release, в debug — Metro.
- Манифест: `com.hotupdater.CHANNEL` = `${auraOtaChannel}` (из `node env/value.js AURA_OTA_CHANNEL`).
  `com.hotupdater.PUBLIC_KEY` **ещё нет** — его вписывает манор (`npx hot-updater keys export-public`) после выпуска ключа.
- Версия переехала в `android/app/version.properties` (40 / 1.3.0): `build.gradle` входит в fingerprint, и версия в нём
  меняла бы отпечаток на каждой сборке.
- `BuildConfig.AURA_ENV_FINGERPRINT` — для диагностики, какой набор флагов в бинарнике.
- Гейт `checkOtaRelease` (`scripts/ota/check-release.js`) перед каждым `assembleRelease` / `bundleRelease`:
  prod-сборка без `AURA_OTA_ORIGIN` + ключа, без `PUBLIC_KEY` в манифесте (RSA ≥ 2048, SPKI) или без `fingerprint.json` —
  не собирается. Staging с OTA тоже требует ключ. **Сейчас `aab:prod` / `apk:prod` намеренно падают** до настройки.
- `hot-updater.config.ts`: fingerprint-стратегия, `extraSources` (наш нативный код, манифесты, ресурсы, gradle, wrapper,
  `env/flag.js`, `env/value.js`, `react-native.config.js`), `nativeVersion: 1`, подпись `secret('bundle-signing-key')`,
  секреты `localSecrets({ path: '~/.aura-ota' })` — общий каталог манора и слотов; база — `standaloneRepository` на
  `/hot-updater/admin` с `Authorization: Bearer <admin-token>`; хранилище — Garage по S3 API.
- `fingerprint.json` создан и закоммичен; Jest-тест падает, если он устарел относительно нативной части.
- iOS не тронут: `react-native.config.js` отключает автолинковку `@hot-updater/react-native` на iOS (pod не ставится),
  JS-клиент — `app/ota/model/hot-updater.android.ts`, на iOS и в Jest — заглушка `hot-updater.ts` (`null`). Иначе
  импорт SDK на iOS падал бы на старте (`TurboModuleRegistry.getEnforcing("HotUpdater")`).

### env
- `AURA_OTA_ORIGIN`, `AURA_OTA_CLIENT_KEY` (пара: оба или ни одного, только https), `AURA_OTA_CHANNEL`
  (по умолчанию = target; prod всегда `prod`, staging — `staging` или тестовый канал). В `.env.prod` / `.env.staging`
  пустые — сборки без них никогда не спрашивают обновления.
- `env/release-commands.js` (общий разбор команд сборки), `env/value.js` (значение для Gradle).

### JS (FSD)
- `shared/model/ota-busy.ts` — `useOtaBusy(active)` / `isOtaBusy()`; экспорт из `@/shared`.
- `app/ota/` — `config/constants.ts` (окно 15 мин, таймаут 8 с, корни табов), `model/ota-controller.ts` (чистая логика,
  зависимости внедряются), `model/hot-updater.android.ts` (клиент; `null` без сервера и в `__DEV__`), `model/use-ota.ts`
  (запуск + возврат из background); `useOta()` смонтирован в `App`.
- Правила: проверка на старте и при возврате из фона, не чаще раза в окно, один запрос за раз; ошибка (429/5xx/таймаут)
  = «обновления нет»; скачанное применяется при следующем запуске; «срочно» (`shouldForceUpdate`) — перезапуск только при
  следующем возврате из фона, на корне таба и когда никто не держит `useOtaBusy`. Холодный старт не блокируется никогда.
- Метки «занято»: `useCheckout` (`phase !== 'idle'`), `useStoreRailSync` (покупка в сторе), `useBookingConfirm`
  (`submitting`), `usePaidSession` (`live`), `useActiveSessions` (идёт сессия у любого советника), `ChatProvider`
  (сообщения `pending` — отправка и загрузка файлов), `useChatThread` (неотправленный текст или вложение).

### Публикация
- `npm run ota:record -- <target> [test-channel]` → `ota/builds/android-<versionCode>-<channel>.json` (версия, target,
  канал, env-fingerprint, native fingerprint, коммит). Пишется вместе с бампом версии.
- `npm run ota:staging|ota:prod -- --build <code> [--rollout N] [--urgent] [--message …] [--yes]`: отказ, если нет записи
  сборки, грязное дерево, HEAD не в `origin/develop`, не тот канал, другие флаги, другой native fingerprint, устаревший
  `fingerprint.json`, у target нет сервера. Prod — только с `--yes` (= «да» владельца). Бандл собирается с флагами той же
  команды `aab:<target>`.

### Сервер `ota-server/`
- Отдельный Node-пакет: Hono 4 + `@hot-updater/server` 1.2.0 + Drizzle/Postgres + `@hot-updater/aws` (Garage).
  `/hot-updater/*` — телефоны (плагин `apiKeys`, заголовок `x-api-key`); `/hot-updater/admin/*` — CLI, Bearer-токен
  (≥ 32 символов, проверка при старте); `/healthz`.
- Миграции: схема сгенерирована (`hot-updater db generate`), SQL — `drizzle/0000_hot_updater_1_2_0.sql`; контейнер
  при старте делает `drizzle-kit migrate` + `hot-updater db migrate` (без `push`).
- Dockerfile (node 22, healthcheck), README для манора: Garage, Postgres, env, домены `ota.aura-app.cc` /
  `ota-files.aura-app.cc`, Traefik rate limit (average 20 / burst 60), выпуск клиентского ключа.
- Исключён из Metro (`blockList`), Jest, tsconfig и eslint приложения. Тест сверяет версии hot-updater в приложении и
  сервере.

### Документация
- `env/README.md` (ключи, OTA-команды, что валит сборку), воркспейс `.claude/aura-build-rules.md` (раздел OTA: что идёт
  OTA, что — сторовой сборкой, правило данных, `useOtaBusy`), скилл `aura-release` (§2 версия и записи сборок, §4 OTA),
  `AURAS-0005` (строка на каждый OTA).

## Проверки (слот)
- `npx tsc --noEmit` — чисто; `npm run lint` — чисто.
- Jest: 286 наборов, 3610 тестов — зелёные (в т.ч. `env` 47, `scripts/ota` 30, `app/ota` 12, `shared/model` 4).
- `ota-server`: `npm test` — 8/8, `tsc --noEmit` — чисто, `npm run build` — ок. `npm audit --omit=dev` — 0.
- `npm run apk:staging` (R8): гейт `checkOtaRelease` пропустил staging, `generateHotUpdaterFingerprintHashRelease` и
  `minifyReleaseWithR8` прошли, `app-release-unsigned.apk` собран; упала только финальная проверка подписи — в слоте нет
  `keystore.properties` (так и задумано). В dex после R8: `HotUpdaterModule`, `HotUpdaterRecoveryReceiver`,
  `HotUpdaterRestartActivity` под своими именами (consumer-rules библиотеки). Поведение на устройстве — в маноре.
- `fingerprint.json` пересоздан после отключения iOS-линковки (`react-native.config.js` входит в отпечаток): android
  `4d6e27b0…`; тест на актуальность это и поймал.

## Заметки
- `package-lock.json`: +547 пакетов (CLI hot-updater — dev); переустановка подняла патчи babel, `@types/react`
  19.2.16 → 19.3.3, `use-sync-external-store` 1.6 → 1.7 — tsc и все тесты зелёные.
- `npm audit` (dev): `fast-xml-parser` (ReDoS) внутри CLI hot-updater 1.2.0 — только на машине публикующего, в APK не
  попадает; фикс только откатом до 1.1.1 — не делаем.
- Без `PUBLIC_KEY` нативная часть принимает неподписанные бандлы — поэтому гейт сборки, а не надежда.

## Что дальше (манор, после мёржа)
1. Garage + Postgres + `ota-server` в Coolify (`ota-server/README.md`), Traefik rate limit.
2. `npm run api-key -- aura-android` в контейнере → `AURA_OTA_CLIENT_KEY`; `AURA_OTA_ORIGIN=https://ota.aura-app.cc` в
   `env/.env.prod` и `.env.staging`.
3. Ключ подписи: `npx hot-updater secrets issue bundle-signing-key` (в `~/.aura-ota`, 0600) → резервная копия у
   владельца офлайн → `npx hot-updater keys export-public` в манифест → `fingerprint create` (манифест в fingerprint).
4. Секреты публикации: `admin-token`, `s3-access-key-id`, `s3-secret-access-key` — в `~/.aura-ota/hotupdater.env`
   (0600), симлинк `.env.hotupdater` в корне приложения манора; в `~/.aura-ota/` CLI читает только ключ подписи
   (исправлено по ревью `011`, SV-1).
5. Следующая сторовая сборка (1.4.0 / 41) — первая с OTA: бамп `version.properties`, `ota:record`, R8-проверка на
   устройстве (`am kill` + `am start`), затем пробный бандл в `staging` и откат.

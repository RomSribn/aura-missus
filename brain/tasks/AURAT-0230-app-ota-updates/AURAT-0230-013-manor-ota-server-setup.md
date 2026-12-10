# AURAT-0230-013 — Манор: сервер OTA поднят, приложение подключено

Date: 2026-12-10 · манор `manor-1d`

## Слова владельца

- Мёрж: «Да: коммит, мёрж, push».
- Настройка: «а настроить все? там гараж какой-то, это бакет я так понимаю из кулифай?».
- Ресурсы в Coolify: «Через API, токен в файле». Токен: «выпускай».
- Владелец сам: включил API Coolify, дал GitHub App доступ к `aura-app`, завёл DNS, вставил env сервера, выпустил
  ключ подписи.
- Push настройки в develop: «Да, коммит и push».

## Coolify (проект `aura`, окружение production)

- **API-токен `manor-ota`.** Права read, write, deploy, срок до 2027-01-09. Выпущен манором на сервере, хранится в
  `~/.aura-ota/coolify-api-token` (0600). Виден в Coolify → Keys & Tokens, отзывается там же.
- **`aura-ota-postgres`** (`wuqzxv8kwlogtasoimjq80u3`).
  - `postgres:17-alpine`, база `aura_ota`; отдельный ресурс, не `aura-postgres` (AURAD-0026).
  - Бэкап 03:45 в R2 (`r2-backups`), хранение 3/7 локально и 14/30 в R2, как у прода.
- **`aura-ota-garage`** (`johcznfhhlfpquykvaa6ixgj`).
  - Шаблон Coolify, Garage v2.5.0, один узел. Бакет `aura-ota`.
  - Ключ по умолчанию (RWO) — для публикации с Mac. Ключ `aura-ota-server` (только чтение) — для сервера.
  - Особенность шаблона: Coolify всегда публикует три порта Garage из переменных `GARAGE_S3_API_URL`,
    `GARAGE_WEB_URL`, `GARAGE_ADMIN_URL` (`bootstrap/helpers/docker.php`). Пустое значение он заменяет адресом на
    sslip.io.
  - Выставлено:
    - S3 → `https://ota-files.aura-app.cc` (сертификат Let's Encrypt);
    - web и admin → `http://garage-web.invalid` и `http://garage-admin.invalid`. Без ACME и без записи в CT-логах.
  - Админ-API Garage закрыт его токеном. Чище — свой compose только с портом S3: кандидат в `AURAT-0231`.
- **`aura-ota-server`** (`6hlhzqn0lnossqmmfe7juqh6`).
  - Dockerfile из `RomSribn/aura-app` develop, папка `/ota-server`, порт 3000, домен `https://ota.aura-app.cc`.
  - **Auto Deploy выключен.** Health check — `/healthz`.
  - Env вставил владелец, пять ключей, все только runtime: `DATABASE_URL`, `AURA_OTA_ADMIN_TOKEN`,
    `AURA_OTA_S3_ENDPOINT`, `AURA_OTA_S3_ACCESS_KEY_ID`, `AURA_OTA_S3_SECRET_ACCESS_KEY`.
  - Rate limit Traefik 20/1s/60 на IP — через custom labels: сгенерированные метки плюс middleware `ota-ratelimit`
    на https-роутере. Если в Coolify сменить домен, метки надо пересобрать.

## Проверки снаружи

- Деплой: миграции drizzle и hot-updater 1.2.0 применены, контейнер healthy.
- `https://ota.aura-app.cc/healthz` и `/hot-updater/version` отвечают 200.
- `/hot-updater/admin/*`: без токена 401, с токеном Mac 200 — env вставлен верно.
- Rate limit: 120 запросов разом — 77 ответов 200 и 43 ответа 429.
- Каталог: без `x-api-key` 401, с ключом клиента 404 на несуществующий отпечаток (авторизован).
- CLI с Mac на Node 22.24.0 (`bundle list`) видит админку.

## Секреты (только где лежат)

- **`~/.aura-ota/hotupdater.env`** (0600) — админ-токен и RW-ключ Garage для CLI. В чекауте манора ссылка на него
  `.env.hotupdater` (в .gitignore).
- **`~/.aura-ota/ota-server.env`** (0600) — то, что владелец вставил в Coolify.
- **`~/.aura-ota/ota-client-key`** — ключ клиента `aura-android-v1`, он же в `env/.env.*`; публичный по замыслу.
  - Первый ключ `aura-android` потерян: манор неверно разобрал вывод CLI, а ключ показывается один раз. Ключ отозван.
  - `api-key create` не завершается сам: его держит пул БД. Запускать через `timeout 60`.
- **`~/.aura-ota/bundle-signing-key.json`** (0600) — ключ подписи. Выпустил владелец: без TTY CLI его не создаёт.
  - При первом выпуске владелец случайно ответил «да» на предложение CLI сохранить ключ в GitHub Actions. В
    репозитории `aura-app` появился секрет `HOT_UPDATER_BUNDLE_SIGNING_KEY`.
  - Workflow и окружений в репозитории нет, доступ только у владельца. Манор удалил секрет, владелец перевыпустил
    ключ (`--replace`) до того, как публичная половина попала в манифест. Секретов в GitHub больше нет.
  - **Офлайн-копию нового ключа владелец ещё не сделал** — напомнить до 1.4.0.

## Коммит

- develop `9c05657`, push. В коммите:
  - публичный ключ в `AndroidManifest.xml`;
  - `AURA_OTA_ORIGIN` и `AURA_OTA_CLIENT_KEY` в `env/.env.prod` и `env/.env.staging`;
  - `fingerprint.json` пересоздан (сменился только манифест).
- Перед коммитом: jest — 290 наборов, 3691 прошёл и 1 пропущен. Гейт для staging с OTA проходит. Гейт для prod
  ждёт `ota/builds/android-<versionCode>-prod.json` — запись пишется при бампе 1.4.0 (aura-release §2).
- Node 22.24.0 стоит рядом с 22.23.0, default не менялся: в старой версии глобальные CLI, в том числе claude-code.
  OTA-команды манор запускает с `PATH=~/.nvm/versions/node/v22.24.0/bin:$PATH`.

## Дальше

1. Офлайн-копия ключа подписи — владелец.
2. Проверка на телефоне: staging-сборка с каналом `ota-test`, пробный бандл, применение, откат.
3. 1.4.0 — первая сборка для стора с OTA (aura-release, по слову владельца).
4. `wts-release slave-2` — по слову владельца.
5. Попутно, не OTA: у chatwoot (prod и dev) домен `www.chat.aura-app.cc` без DNS. Traefik бьётся в Let's Encrypt
   (429). Ждёт решения владельца.

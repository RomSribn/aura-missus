# AURAT-0224-004 — Context (замеры 2026-11-29, только чтение)

## Снаружи

- DNS: зона на Cloudflare (`rayne`/`jasper`), записи `web` нет; `web-dev`, `bff` → `37.27.199.90`.
  Регистратор (Spaceship) не трогаем — записи заводятся в Cloudflare (`AURAS-0004`, «Never press
  Change nameservers»).
- `https://web-dev.aura-app.cc/` — 200, CSP со Stripe, HSTS, `X-Robots-Tag: noindex, nofollow`.
- Прод-BFF `/health` 200. Preflight с `Origin: https://web.aura-app.cc` → **404 без CORS**; тот же
  запрос к dev с `https://web-dev.aura-app.cc` → 204 + `access-control-allow-origin`.
- `GET /v1/app-config` прода — отвечает (сезон Black Friday, скидка 30 %, `promo: null`,
  `disabledLanguages: []`), форма как на dev.
- Firebase (публичный `getProjectConfig` по web-ключу из бандла web-dev): authorized domains уже
  `localhost, aura-2781b.firebaseapp.com, aura-2781b.web.app, web-dev.aura-app.cc,
  web.aura-app.cc`; ключ принимает referer `https://web.aura-app.cc/`. Проект один на dev и прод
  (`aura-2781b`, в обоих BFF `FIREBASE_PROJECT_ID=aura-2781b`).

## Хост (ssh, read-only)

- Coolify **4.7.10** (в `AURAS-0004` — 4.4.7, устарело). API выключен, токенов нет — ресурс
  создаётся в панели.
- Приложения: prod `aura-bff` (#3, `main`, `5b0b46b`), prod `aura-chatwoot` (#4), dev `aura-bff`
  (#2, `develop`, `ffa420f`), dev `aura-web` (#5, `develop`, `5fde55d`, Dockerfile, порт 80,
  `/Dockerfile`, `/`, auto-deploy on, force-https on, `use_build_secrets` off). В `production`
  веба нет.
- Переменные dev `aura-web` (имена, значения не читались): `VITE_BFF_ORIGIN`, `VITE_BFF_WS_PATH`,
  `VITE_FIREBASE_API_KEY`, `VITE_FIREBASE_APP_ID`, `VITE_FIREBASE_AUTH_DOMAIN`,
  `VITE_FIREBASE_PROJECT_ID`, `VITE_PSP_ENABLED`.
- Прод-BFF (контейнер): `WEB_ALLOWED_ORIGINS` пусто → CORS-плагин не регистрируется;
  `CARD_TOP_UP_ENABLED` пусто (= false), `WEB_CONSENT_REQUIRED` пусто (= false), Stripe-ключей
  нет, `BILLING_ENABLED=true`.
- Память: доступно 4,5 ГБ из 7,6; диск 18 / 75 ГБ — на вторую сборку веба хватает (пик ~0,75 ГБ,
  `AURAD-0020`).

## Репозитории

- aura-web: `main` = `7296499` (seed), предок `develop` → fast-forward возможен, 136 коммитов.
  Защиты ветки `main` нет, репо приватный, default branch `develop`.
- `develop` `5fde55d` = … `b57575f` (0217) → `5d78c37`/`8dd7817` (0218) → `5fde55d` (0216 веб).
- BFF: `main` `5b0b46b` (PR #13 develop → main, 18.11), `develop` впереди только на `AURAT-0221`
  (`now`-слот, веб от него не зависит). Контракты у веба и обоих BFF — `v0.35.0`. Значит, правило
  `AURAD-0020` «сначала релиз BFF» выполнено: всё, на что опирается веб `develop`, в `main` BFF есть.
- Код веба под прод готов: `Dockerfile` / `build.sh` не знают окружения, CSP рендерится из
  `VITE_BFF_ORIGIN`, `aura.fake-psp` в бандле роняет сборку. В `src` нет `web-dev` / `bff-dev`;
  `LEGAL_URLS` — на apex. Изменений кода в задаче не ожидается.

## Инцидент при сборе контекста

Проверяя «задан / не задан» для Stripe-ключей dev-BFF, команда вывела в лог сессии значение
`STRIPE_WEBHOOK_SECRET` **dev**-окружения (тестовый режим, `whsec_…`) — ошибка в `cut`. Прод не
затронут (там ключей нет). Рекомендация владельцу — перевыпустить секрет вебхука dev в Stripe
(test) и обновить в dev `aura-bff`. Дальше на секреты — только `[ -n ]`, без фрагментов значения.

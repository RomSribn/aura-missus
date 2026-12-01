# AURAT-0224-005 — Spec: первый выкат прод-веба на `web.aura-app.cc`

Date: 2026-11-29
Status: draft — ждёт одобрения владельца
Тип: задача (рамка — `AURAD-0020`, образец — `AURAT-0124`; нового feature-файла нет).

## Итог одной строкой

Кода веба задача не меняет: сборка уже знает два окружения. Нужны четыре вещи на проде — DNS,
origin в прод-BFF, ресурс `aura-web` в `production`, релиз `develop` → `main` — и проверка.
Три первых — в панелях владельца (у Coolify API выключен, у Cloudflare доступа у меня нет), релиз
и все проверки — мои, после «да».

## Что уже готово (замер 004)

| | Состояние |
|---|---|
| Firebase Authorized domains | ✓ `web.aura-app.cc` уже в списке; web-ключ принимает этот referer |
| Firebase-проект | один на dev и прод (`aura-2781b`) — web-ключи те же, что у dev `aura-web` |
| BFF `main` | ✓ всё, на что опирается веб `develop`: контракты `v0.35.0`, `0207`/`0213`/`0216` BFF; впереди в `develop` только `0221` — веб от него не зависит |
| `app-config` прода | ✓ отвечает, форма как на dev |
| Карта на проде | выключена в BFF (`CARD_TOP_UP_ENABLED` пусто, Stripe-ключей нет); веб соберём с `VITE_PSP_ENABLED=false` |
| Хост | 4,5 ГБ свободной памяти, 55 ГБ диска — вторая сборка веба помещается |

## Шаги

### Руками владельца

**В1. DNS (Cloudflare, не Spaceship).** Запись `A web → 37.27.199.90`, **DNS-only** (серое облако),
как `web-dev`, `bff`, `chat`. Через прокси Cloudflare нельзя: сертификат выдаёт Traefik / Let's
Encrypt по HTTP-вызову на нашу ВМ.

**В2. Origin в прод-BFF (Coolify → production → `aura-bff` → Environment Variables).**
`WEB_ALLOWED_ORIGINS=https://web.aura-app.cc` — ровно один origin: без `localhost`, без
`https://aura-app.cc` (`AURAD-0020`). Только runtime, галочку build-time снять. Затем **Redeploy**
`aura-bff`: код тот же (`5b0b46b`), ~4 с 502 на время старта (`AURAS-0004`); Chatwoot не
перезапускается — его трогает только push в `main` BFF.
Побочное: с непустым списком в проде появляются CORS-заголовки, проверка `Origin` на `/ws` и
`consent-policy` начинает узнавать веб; `WEB_CONSENT_REQUIRED` остаётся пустым (= false) — это
следующий шаг `0216` (см. «Не в задаче»).

**В3. Ресурс `aura-web` в production (Coolify → aura → production → + New).**
Повторить настройки dev `aura-web` (#5), кроме ветки, домена и `VITE_BFF_ORIGIN`:

| Поле | Значение |
|---|---|
| Источник | Private Repository (GitHub App) → `RomSribn/aura-web` |
| Branch | `main` |
| Build Pack | **Dockerfile** (не Railpack — дефолт панели, ловушка `AURAS-0004`) |
| Dockerfile / Base directory | `/Dockerfile` / `/` |
| Ports Exposes | `80` |
| Domains | `https://web.aura-app.cc` (сгенерированный `sslip.io` удалить) |
| Auto Deploy | on · Force HTTPS on · Use build secrets **off** |
| `VITE_BFF_ORIGIN` | `https://bff.aura-app.cc` |
| `VITE_FIREBASE_AUTH_DOMAIN` / `_PROJECT_ID` | `aura-2781b.firebaseapp.com` / `aura-2781b` |
| `VITE_FIREBASE_API_KEY` / `_APP_ID` | скопировать из dev `aura-web` (тот же Web App, значения публичны) |
| `VITE_PSP_ENABLED` | `false` |
| `VITE_BFF_WS_PATH`, `VITE_FIREBASE_AUTH_TEST_MODE`, `VITE_PSP_FAKE` | не заводить (дефолты `/ws`, false) |

Все `VITE_*` — build-time. **Deploy не нажимать**: сейчас `main` = seed без `Dockerfile`, сборка
упадёт (вреда нет, но лишний шум). Первый деплой сделает релиз (И3).

**В4 (рекомендую). Секрет вебхука Stripe dev.** Перевыпустить в Stripe (test) endpoint-секрет dev и
обновить `STRIPE_WEBHOOK_SECRET` в dev `aura-bff` — см. инцидент в `004`. Прод не затронут.

### Мои (исполнитель)

**И1. Проверка после каждого шага владельца — только чтение.**
- В1: `dig +short web.aura-app.cc` = `37.27.199.90`, не адрес Cloudflare.
- В2: в контейнере прод-BFF `WEB_ALLOWED_ORIGINS` (значение публично); preflight с
  `Origin: https://web.aura-app.cc` → 204 + `access-control-allow-origin`; с чужого origin —
  без заголовка; `/health` 200.
- В3: в БД Coolify — build pack, ветка, домен, порт, auto-deploy, `use_build_secrets`; переменные —
  только имена, build-time-флаг и «пусто / не пусто».

**И2. Релиз `develop` → `main`** — как у BFF (PR #13): PR `develop` → `main` в `RomSribn/aura-web`,
в описании — что входит (с `7296499`: весь веб, `0217`, `0218`, веб `0216`, PSP выключен).
**Мёрж — только после твоего «да» в AskUserQuestion** (merge gate), `gh pr merge --merge`. Push в
`main` → webhook → первая сборка прода.

**И3. Деплой.** Читаю лог сборки (`build.sh` проверки, `nginx -t`), контейнер поднялся, сертификат
выдан.

**И4. Живая проверка на `https://web.aura-app.cc`** (по правилам — манор; curl-часть могу сделать
сам, браузерную — манор или ты):
- `/`, `/advisors/<id>` прямым заходом и reload — 200, SPA-fallback;
- заголовки: CSP с `https://bff.aura-app.cc` / `wss://bff.aura-app.cc` (не `bff-dev`), HSTS,
  `nosniff`, `Permissions-Policy`; `index.html` `no-cache`, `/assets/*` `immutable`,
  `/assets/nope.js` → 404; `X-Robots-Tag` — по решению Р2;
- бандл: `bff.aura-app.cc`, нет `bff-dev`, нет `aura.fake-psp`;
- каталог и `app-config` грузятся (CORS), сезон Black Friday виден;
- в сети ни одного запроса к `fonts.googleapis.com` / `fonts.gstatic.com` (`0217` на проде);
- вход по SMS настоящим номером (reCAPTCHA под CSP) — **владелец**, это прод-аккаунт;
- сокет `/ws` открывается (Origin принят); баланс короче цены → «top up in the Aura app», кнопки
  карты нет.

**И5. Брейн.**
- `AURAS-0004`: строка `production / aura-web` в Services; «The web client» — прод есть, релиз = PR
  `develop` → `main` с «да» владельца, `VITE_PSP_ENABLED=false` до `AURAD-0023`; Coolify 4.7.10.
- `AURAF-0020`: отметка «прод работает».
- Ворота `AURAT-0209-020` (п. 1, п. 2) — шаг в `0209` пишет манор `aura-app-manor`; я передаю
  итог (SHA, дата, проверки).

## Решения владельца

**Р1. Что входит в первый `main`** (веб `0216` ещё без «принято» на web-dev):
1. **(рекомендую)** Сначала «принято» `0216` на web-dev, затем `main` = `develop` (`5fde55d` или
   новее, если что-то вольётся). Порядок `0209-015` п. 5 соблюдён: прод-веб и `0217` выходят
   первыми, `0216` в проде включается флагом `WEB_CONSENT_REQUIRED` уже отдельным шагом.
2. Сейчас `main` = `5fde55d` без «принято» `0216` — быстрее, но в прод уходит непроверенная галочка
   (безвредна при выключенном флаге, но её видят люди).
3. `main` = `8dd7817` (без веба `0216`) — `0216` вторым релизом позже.

**Р2. Индексация прода.** Рекомендую оставить **закрытой** (`X-Robots-Tag: noindex` — тумблер
Search indexing в Coolify) до публикации `0209`: в поиск не должен попасть веб с бронями раньше
новых Terms / Privacy. Открыть — одним тумблером и Redeploy после публикации.

## Откат

- Сборка упала → прод не появился (Coolify отвечает 503 на домене), чинить и повторить.
- Сломанный, но запущенный прод: Coolify → Rollback на предыдущий образ (после первого деплоя
  такого нет — тогда Stop ресурса); `main` — revert-PR через тот же gate.
- В2 откатывается очисткой `WEB_ALLOWED_ORIGINS` и Redeploy BFF.

## Не в задаче

- Карта на проде: `VITE_PSP_ENABLED`, `CARD_TOP_UP_ENABLED`, Stripe-ключи — ворота live `AURAD-0023`.
- `WEB_CONSENT_REQUIRED=true` в прод-BFF — ворота 3 (`0216` в проде), после этого деплоя.
- Apple Pay домен / `.well-known`, лендинг в git (`AURAT-0126`), CDN.
- Код aura-web: правок не ожидается; если проверка найдёт поломку — фикс отдельным шагом через
  `develop` и тот же gate.

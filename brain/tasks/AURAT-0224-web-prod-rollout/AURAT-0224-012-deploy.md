# AURAT-0224-012 — Релиз и первый деплой прода

Date: 2026-11-30 (UTC 2026-11-29 23:14)

## Релиз

- Владелец принял веб-часть `AURAT-0216` на web-dev («апрувнул, делай деплой») и сам смёржил PR #1
  на GitHub: `main` = `cfe928f` («Merge pull request #1 from RomSribn/develop», 23:14:16Z) поверх
  `develop` `5fde55d`. Мёрж сделан владельцем — исполнитель в `main` не пушил.
- Coolify: deployment #233 (`cfe928f`) `finished`, контейнер
  `tr5bawmmjy4ymscgl3ahtddw-20261129T231422`.

## Проверка curl (И4, часть без браузера)

- Сертификат Let's Encrypt `CN=web.aura-app.cc` до 2027-02-27; `http://` → 302 на `https://`.
- `/` 200: `no-cache`, CSP (`connect-src … https://bff.aura-app.cc wss://bff.aura-app.cc …`, без
  `bff-dev`), HSTS, `nosniff`, `Referrer-Policy`, `Permissions-Policy`; **`X-Robots-Tag` нет** (Р2).
- `/advisors/some-id`, `/chats` — 200 `text/html` (SPA-fallback).
- `/assets/index-*.js` — 200 `immutable`; `/assets/nope.js` — 404.
- Бандл (entry + 10 чанков): `bff.aura-app.cc` есть; `bff-dev`, `aura.fake-psp`,
  `fonts.googleapis`, `fonts.gstatic` — 0. `/fonts/fonts.css` 200 без Google.
- Прод-BFF: `GET /v1/advisors` с web-origin 200; preflight 204 + ACAO.
- WS: апгрейд `wss://bff.aura-app.cc/ws` отвечает 101 и для чужого origin — проверка origin /
  токена в BFF после рукопожатия; итог — по браузеру.

## Дальше

Браузерная проверка владельцем: вход по SMS, каталог / сезон, сокет, нет запросов к Google Fonts,
короткий баланс → «top up in the Aura app» без карты, галочка `0216` перед бронью.

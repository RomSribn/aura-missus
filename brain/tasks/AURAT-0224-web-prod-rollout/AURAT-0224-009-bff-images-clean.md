# AURAT-0224-009 — Образы BFF пересобраны без ключей в истории

Date: 2026-11-29 / 30

- Первый Redeploy владельца (#229 prod, #230 dev) не пересобрал образы: «No build configuration
  changed & image found … Build step skipped» — Coolify берёт готовый образ того же коммита.
  Сервисы при этом поднялись, `/health` 200, runtime-переменные те же (в dev пусты только
  `TELEGRAM_*` — Telegram там не настроен и раньше).
- Удалены 4 старых неиспользуемых образа BFF с `ARG` ключей: prod `f003809…`, `b667fe4…`; dev
  `ffb3c58…`, `4968c3e…`.
- Владелец: «Force deploy (without cache)» — #231 prod, #232 dev, оба `finished`.
- Новые образы: prod `ce44c85670dd`, dev `7b337466d278` — в `docker history` только `ARG COOLIFY_*`
  (служебные Coolify), ни одной переменной приложения. Предыдущие образы (`8caceb64fd3b`,
  `7bc73863fda9`) Coolify удалил сам.
- `/health` prod и dev 200, ошибок (level 50/60) в логах нет, CORS прода для
  `https://web.aura-app.cc` на месте.
- Кэш BuildKit (7,1 ГБ) `docker builder prune --filter until=30m` ничего не снял — оставлен как есть;
  в `docker history` он не виден.

## Для брейна (И5)

`AURAS-0004`, «Three traps»: build-time флаг снова оказался на 23 / 29 переменных BFF; проверка —
`docker history --no-trunc <image> | grep -o 'ARG [A-Z_]*'`; Redeploy того же коммита образ не
пересобирает — нужен «Force deploy (without cache)».

## Дальше

В3 — ресурс `aura-web` в production (без Deploy).

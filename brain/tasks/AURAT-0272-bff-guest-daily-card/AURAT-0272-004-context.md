# AURAT-0272-004 — Контекст

Date: 2026-12-14. Код — `slave-1/master` на develop `62356d9`.

## Карта дня сейчас (`src/modules/tarot/`)

- `GET /v1/tarot/daily?tz=&lang=` — за Firebase-гардом. День решает сервер: свои часы в зоне `tz`, без `tz` или с
  неизвестной — UTC. Карта сдаётся при первом чтении (`pickDailyCard`: случайная, без карт последних 14 дней) и
  пишется в `user_daily_cards` с ключом `(userId, localDate)`. Гонку решает PK: create, при P2002 — читаем строку.
- `POST /v1/tarot/daily/drawn { tz }` — ставит `drawnAt` один раз. Ответ `DailyCardResponse { card, localDate,
  drawn }`.
- Карта переводится при ответе (`toTarotCardDto`, 24 языка, `?lang`), картинка — URL из `TAROT_ASSETS_BASE_URL`.
- Колода пуста (не засеяна) → 503.
- Схема `user_daily_cards` уже держит всё нужное (`drawnAt` nullable) — **миграция не нужна**.
- Карту дня человека чаттер **не видит**: вне модуля tarot её читает только удаление аккаунта.

## Публичные маршруты и лимиты

- `@Public()` — вне Firebase-гарда (каталог советников `AURAT-0102`, вебхуки, health, app-config).
  `@OptionalAuth()` — гость или вошедший (цены и слоты).
- Лимит (`AURAT-0236`, `common/web/rate-limit.ts`): `@fastify/rate-limit` 10.3.0, глобально. Ключ — uid
  проверенного токена, иначе IP. `RATE_LIMIT_USER_PER_MINUTE=300`, `RATE_LIMIT_IP_PER_MINUTE=600`.
  `@RouteConfig({ rateLimit: {...} })` на маршруте сливается с глобальными параметрами (ключ тот же), у маршрута свой
  счётчик (`store.child`). Проверено по `node_modules/@fastify/rate-limit/index.js` (`onRoute`). Так уже сделан
  `@NoRateLimit()`.
- Хранилище счётчиков — в памяти процесса (Redis не передан).

## Ключи и подписи

- HMAC уже есть: подпись вебхука Chatwoot (`webhook-verifier.ts`, `timingSafeEqual`), отпечаток номера
  (`ERASED_PHONE_HMAC_KEY`, `AURAT-0244`). Ключ отпечатка необязателен даже в production: без него защита выключена,
  сервис стартует и говорит об этом при старте. Длина ≥ 32. Есть в `.env.example`, `deploy/env/bff.env.example`,
  README и `env.schema.spec.ts`.
- Время: `zonedDateKey`, `startOfZonedDay`, `shiftDateKey` (`common/time/zoned-date.ts`) — конец локального дня
  считается через `startOfZonedDay(shiftDateKey(day, 1), zone)`.

## Логи

- Access-лог пишет URL (с `?tz=`), тело запроса — нет. Строка 429 — только вид ключа и шаблон маршрута.

## Веб (`AURAT-0238-004` §5, экран 7) — advisory

- Ждёт `GET /v1/tarot/daily/guest?tz=` → `{ card, localDate, claim }` и `POST /v1/tarot/daily/claim { claim }`.
- Подпись под картой: «Ваш советник посмотрит на неё вместе с вами». **Сейчас это неправда**: карту дня чаттер не
  видит — ни в Chatwoot, ни в атрибутах контакта. Вопрос в спеку.

## Контракты

- `aura-contracts` `main` `bc9eb1c`, тег `v0.43.0`. `src/tarot.ts`: `TarotCard`, `LocalDate`, `DailyCardQuery`,
  `DailyCardResponse`, `MarkDailyCardDrawnRequest`.

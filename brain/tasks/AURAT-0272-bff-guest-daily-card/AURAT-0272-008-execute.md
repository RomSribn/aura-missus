# AURAT-0272-008 — Код и тесты

Date: 2026-12-14. Слот `slave-1`, ветка `feature/AURAT-0272-bff-guest-daily-card`. **Ничего не закоммичено, в BFF всё
застейджено** (`git add -A`). Контракты не опубликованы.

## Контракты — `aura-contracts`, ветка `feature/v0.44.0-guest-daily-card` от `main` `bc9eb1c` (без коммита)

- `src/tarot.ts` — `DailyCardClaim` (строка 1–512, непрозрачна для клиентов), `GuestDailyCardResponse
  { card, localDate, claim }`, `ClaimDailyCardRequest { claim }`. Только добавления.
- `package.json` → `0.44.0`. README: строка модуля `tarot` и абзац `v0.44.0`.
- `npm run typecheck && npm run build` — зелёные. Собранный `dist/` подложен в `node_modules/@aura/contracts` слота.
  Пин в `package.json` BFF **остаётся `#v0.43.0`**. Его поднимает `npm install …#v0.44.0` после тега. До этого BFF
  собирается только на подложенном пакете (`npm ci` с нуля не пройдёт).

## BFF (19 файлов, +1122 −38)

Новые:

- `src/modules/tarot/daily-claim.ts` — подпись `claim`.
  - Формат `base64url({c,d,e}).base64url(HMAC-SHA256(key, "aura.daily-claim.v1." + payload))`.
  - `readDailyClaim` → `null` на любую ошибку: `timingSafeEqual`, проверка срока, форма `c` и `d` под верной
    подписью.
  - `DailyClaims` (injectable): ключ в замыкании, `enabled`. `sign` и `read` при выключенном ключе бросают
    исключение — это баг вызывающего, а не тихий `null`.
- `src/common/decorators/route-rate-limit.decorator.ts` — `@RouteRateLimit(n)` = `RouteConfig({ rateLimit: { max } })`.
  Ключ, окно и 429 — глобальные, счётчик у маршрута свой.

Изменены:

- `tarot.controller.ts`:
  - `GET daily/guest` — `@Public`, `@RouteRateLimit(30)`, константа `GUEST_CARD_PER_MINUTE`;
  - `POST daily/claim` — за гардом, 200;
  - `@ApiBearerAuth` перенесён с класса на маршруты.
- `tarot.service.ts`:
  - `getGuestDailyCard`: нет ключа → 404 до чтения колоды; колода пуста → 503; срок `claim` —
    `startOfZonedDay(следующий день, зона)`;
  - `claimDailyCard`: нет ключа → 404; битый `claim` или неизвестная карта → 400 «The claim is invalid or expired»,
    до `ensureUser`; запись с `drawnAt = now`; лог `{ outcome: stored | kept-own } daily card claimed`;
  - `onApplicationBootstrap`: одна строка info, если ключа нет;
  - `zoneOf` вынесен из `today`.
- `tarot.repository.ts` / `prisma-tarot.repository.ts` — `claimDailyCard(userId, localDate, cardId, drawnAt)` →
  `{ dailyCard, stored }`. Общий `createOrYield` с `dealDailyCard`: create, при P2002 читается строка, `dealDailyCard`
  пишет `drawnAt: null`, как раньше. Миграции нет.
- `tarot.module.ts` — провайдер `DailyClaims`.
- `env.schema.ts` — `TAROT_GUEST_CLAIM_KEY`: ≥ 32 символов, необязателен и в production.
- `contracts/tarot.ts`, `contracts/openapi.ts` — реэкспорт и схемы OpenAPI.
- `.env.example`, `deploy/env/bff.env.example`, README:
  - API: два маршрута, формат `claim`, ключ-выключатель;
  - бюджет запросов: `@RouteRateLimit`;
  - Develop: ключ необязателен;
  - дерево модулей.

## Тесты

- `daily-claim.spec.ts` (26):
  - туда-обратно;
  - чужой ключ, подмена карты или дня, 7 видов битого токена;
  - срок: последняя секунда — открыт, полночь и позже — нет;
  - 7 неверных форм полей под верной подписью;
  - `DailyClaims` вкл/выкл;
  - ключ не попадает в `JSON.stringify`.
- `tarot.service.spec.ts` (+15):
  - гость: язык, ничего не пишет, зона, срок до полуночи Мадрида, день перевода часов 25.10 (конец в 23:00 UTC),
    503, 404 без ключа до колоды;
  - `claim`: запись с `drawn`, своя карта, язык, лог без uid, карты и `claim`; 400 на чужой ключ, мусор,
    просроченный, неизвестную карту — без `ensureUser` и записи; 404 без ключа;
  - строка при старте.
- `tarot.smoke.spec.ts` (+7, настоящий гард и `inject`):
  - гость без токена — 200, ничего не записано; протухший токен на гостевом — 200;
  - `claim` без токена — 401;
  - закреплённая карта = карта дня, `drawn: true`;
  - своя карта побеждает;
  - изменённый, мусорный, пустой и длиннее 512 `claim` — 400;
  - пустая колода — 503.
- `rate-limit.smoke.spec.ts` (+3, продовая обвязка `configureApp`):
  - `@RouteRateLimit(2)`: третий запрос — 429 тем же `HttpException` (тело, Retry-After, CORS, `x-ratelimit-limit: 2`);
    ни одной строки ERROR; одна строка warn `{ bucket: 'ip', route }`. Проверка манора выполнена;
  - счётчики маршрута и адреса не смешиваются;
  - гость — по адресу, вошедший — по uid.
- `request-language.routes.spec.ts` (+2): `?lang` доходит до гостевой карты и `claim`.
- `env.schema.spec.ts` (+4): без ключа в production стартует, пусто = нет ключа, ≥ 32 принимается, короткий — ошибка
  без эха значения.

Прогоны: `npm test` — 239 наборов, 3696 тестов, зелёные. `npm run lint`, `npm run typecheck`, `npm run build` —
зелёные. Prettier — только на изменённых файлах, все чистые.

## Отличия от спеки

- Smoke гостевого доступа — в `tarot.smoke.spec.ts`, а не в `guest-access.smoke.spec.ts`: там настоящий гард и
  настоящие маршруты tarot, а `guest-access` — про каталог и сессии `AURAT-0102`.
- Строка при старте без ключа — info, не error (как у `ERASED_PHONE_HMAC_KEY`): выключенная гостевая карта — штатное
  состояние до выкатки.

## Не проверено в слоте (манор, bff-dev)

- Живой Postgres: `drawnAt` при `create`, гонка двух `claim` (P2002), колонка `date`.
- DI целиком: `DailyClaims` в `TarotModule` (сборка и unit на месте, запуск — в маноре).

Дальше: ревью манора → слово владельца на публикацию контрактов `v0.44.0` → пин → коммит → мёрж.

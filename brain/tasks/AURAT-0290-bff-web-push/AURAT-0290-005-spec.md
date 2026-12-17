# AURAT-0290-005 — Спека: контракты v0.49.0 + BFF — пуши в браузер

Type: task (контракты minor + BFF). Status: **по одобренной `AURAT-0289-005` §3.3–3.4** (`AURAT-0289-006`).
Здесь — только что именно меняется. Веб-часть — `AURAT-0289` (aura-web-manor slave-2).

## 1. Контракты `@aura/contracts` v0.49.0 (аддитивно)

Ветка `feature/v0.49.0-web-push` от `main 9ee2c04` (v0.48.0), worktree `project/slave-2/contracts`.

- `device.ts`:
  - `DevicePlatform = z.enum(['ios', 'android', 'web'])`; `RegisterDeviceRequest.platform: DevicePlatform.optional()`.
    `AppPlatform` (заголовок `X-Aura-Platform`) не меняется — веб его не шлёт.
  - Комментарий: что получает каждая платформа. `web` — A `MessagePushData`, D `SessionEndingPushData`,
    B `AnnouncementWebPushData` (SERVICE и OFFER); **не** C `WalletChangedPushData`. Всё — data-only:
    уведомление рисует service worker сайта, тап ведёт по данным.
- `chat.ts`:
  - `ANNOUNCEMENT_PUSH_TYPE = 'announcement'`;
  - `AnnouncementWebPushData` — те же пять строгих вариантов, что `AnnouncementPushData`, у каждого плюс
    `type: 'announcement'`, `title` (1–100), `body` (1–400) — пределы провода с запасом, редакторские 50/200 —
    правило BFF;
  - `toAnnouncementWebPushWire({ title, body, data })` — одна кодировка для обеих сторон.
- `index.ts`, `README.md` (строки таблицы + абзац v0.49.0), `package.json` 0.49.0.
- Старые клиенты не затронуты; старый BFF ответит 400 на `platform: 'web'` — веб включает пуши только после BFF.

## 2. BFF

**Регистрация.** `PUT /v1/devices/:token` с `platform: 'web'` (схема из контрактов); `devicePlatform('web')` → `WEB`
(`users.platforms` / `lastPlatform`, как у app-токенов); OpenAPI enum += `web`. Миграции нет (`platform String?`).

**Отправка (`delivery/fcm.sender.ts`).** Для веба — блок `webpush.headers { Urgency: 'high' }`:
- **A** `message.new` — в тот же data-only multicast (FCM применяет `webpush` только к web-токенам, `apns` — только к
  iOS; уведомления (`notification`) в нём нет, поэтому отдельный вызов не нужен). TTL — по умолчанию, как у
  приложения. Ретрай по `tokens` — как сейчас.
- **D** `session.ending` — Android **и web**; `android.ttl` и `webpush.headers.TTL` = время до конца (≥ 1 с).
- **B** пуш оператора — web-токенам **отдельный** multicast: data-only `AnnouncementWebPushData`, без `notification`
  и Android-канала. Исходы склеиваются в порядке устройств; если FCM отказал целиком одной из двух отправок,
  `failed` — только её устройства (вторая записывается как была).
- **C** `wallet.changed` — без изменений, только Android.
- Классификация ошибок, чистка мёртвых токенов, логи (код / платформа / число, без токенов и текста) — общие.

**Пуши оператора (`operator-push`).** OFFER → Android **и web** (iOS — `skipped-ios`, неизвестная — `skipped-unknown`);
возражение, лимит 2/24 ч, `sendKey`, журнал — как есть. Отказ `no-android-for-offer` → `no-offer-device`.
Бэкофис: платформа `web` → «Браузер» (заодно чинит «неизвестно» у веб-клиентов в столбце «Платформы»), тексты
«веб пушей не получает» / «Предложение — только на Android» / подтверждение «Уйдёт на» — с браузером.

**Без изменений:** env, firebase-admin, миграции, `modules/winback`, `modules/email`.

**Тесты (чистые):** регистрация `web` → WEB; A с `webpush` для web-токена; D — Android + web, TTL в обоих блоках,
iOS нет; B — два вызова, данные web проходят `AnnouncementWebPushData`, склейка исходов, отказ одного вызова;
C — web нет; `pushTargets` OFFER с web; виды бэкофиса.

## 3. Порядок

1. Контракты → ревью манора → **тег v0.49.0 по слову владельца через манор** → веб-слот 0289 берёт тег.
2. BFF на локальной сборке контрактов → ревью в IDE/манор → пин `#v0.49.0` → мёрж манором → bff-dev.
3. Прод BFF — после проверки веба на web-dev против bff-dev и блока W Privacy (§3.6 спеки 0289).

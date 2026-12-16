# AURAT-0290-007 — Исполнение: контракты v0.49.0 (опубликованы) + BFF

Дата: 2026-12-16. Слот `slave-2`, ветка BFF `feature/AURAT-0290-bff-web-push`. BFF **не закоммичен** — всё
проиндексировано для ревью.

## Контракты v0.49.0 — опубликованы

- Ревью манора — принято (A/D тем же multicast + `webpush`, B вебу отдельным; переименование отказа).
- Тег по слову владельца через манор («Опубликовать сейчас (Recommended)»): коммит `65db28c` на
  `feature/v0.49.0-web-push` → `main f8109aa` (merge `--no-ff`, как v0.48.0) → аннотированный тег `v0.49.0`
  (`712d75f` → `f8109aa`); main и тег запушены, `git ls-remote` видит тег. Манору отправлено для веб-слота.
- Состав: `DevicePlatform` (`ios`/`android`/`web`) в `RegisterDeviceRequest.platform`; таблица «что получает каждая
  платформа» в `device.ts`; `AnnouncementWebPushData` (5 строгих вариантов + `type: 'announcement'`, `title` ≤ 100,
  `body` ≤ 400), `toAnnouncementWebPushWire`, `ANNOUNCEMENT_PUSH_TYPE`, `ANNOUNCEMENT_WEB_TITLE_MAX/BODY_MAX`;
  README, `package.json` 0.49.0. Worktree `project/slave-2/contracts` ещё стоит — убрать при закрытии.

## BFF

- Пин `@aura/contracts#v0.49.0` (lock `#f8109aa…`), `npm ci` с нуля.
- Регистрация: `contracts/device.ts` → `devicePlatformSchema`; `devicePlatform('web')` → `WEB`
  (`common/web/client-platform.ts`); OpenAPI enum += `web`.
- `delivery/fcm.sender.ts`: A — `webpush.headers {Urgency: high}` в общем data-only multicast; D — Android + web,
  `android.ttl` и `webpush.headers.TTL` (секунды, ≥ 1); B — app и web двумя multicast (`Promise.allSettled`), web —
  data-only `webData`; отказ одного запроса → `failed` только его устройства (лог: класс/код ошибки, число по
  платформам), обоих — ошибка наружу (как было); C — без изменений (только Android).
- `operator-push`: `announcementWebData()` (проверка `AnnouncementWebPushData`), `CheckedPush.webData`;
  `pushTargets` OFFER → Android и web; отказ `no-android-for-offer` → `no-offer-device` (нигде не хранится и не
  логируется — проверено).
- Бэкофис `push.view.ts`: платформа `web` → «Браузер» (заодно столбец «Платформы» клиентов), тексты `no-devices`,
  `no-offer-device`, подсказка формы и «Предложение — на Android и в браузер», подсчёт «Уйдёт на» с браузером.
- Комментарии `jobs/queues.ts`, `sessions.service.ts` (ending-push — Android и web).
- Миграции нет (`device_tokens.platform String?`), env нет, `modules/winback` / `modules/email` не тронуты.

## Проверки (слот, без стека)

lint, typecheck, build — чисто; prettier по изменённым — чисто; jest — **255 наборов, 4123 теста**, все зелёные.
Новые тесты: A с `webpush`, D в браузер с TTL и ретраем, C не в браузер, B двумя multicast (данные, порядок
исходов, чистка мёртвого web-токена, отказ одного запроса, отказ обоих), `pushTargets` с web, `announcementWebData`,
`devicePlatform('web')`, регистрация web → WEB, вид подтверждения «Android × 1, Браузер × 1».

## Дальше

Ревью (манор) → коммит в ветку → мёрж в develop манором по слову владельца → bff-dev: регистрация web-токена с
web-dev и доставка A/B/D в Chrome — вместе с веб-частью `AURAT-0289`. Прод — после блока W Privacy.

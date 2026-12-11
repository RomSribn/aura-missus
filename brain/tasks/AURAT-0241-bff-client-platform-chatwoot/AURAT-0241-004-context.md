# AURAT-0241-004 — Context

Date: 2026-12-11. Код — develop `52d0eca` (slave-2).

## Код (ground truth)

- **Веб по `Origin`** — `common/web/web-origins.ts`: `requestChannel(origin, WEB_ALLOWED_ORIGINS)` → `WEB | APP`
  (точное совпадение, как CORS); им пользуются согласия (`ConsentPolicy`) и `ad-attribution`. Приложение
  `Origin` в REST не шлёт. Заголовка платформы от приложения нет.
- **Пользователь** — `UsersService.ensureUser(auth)` → `upsertByFirebaseUid` (upsert на каждый вызов, гонка
  решается уникальным UID, AURAT-0050). 32 вызова в сервисах. `AuthUser` (`firebaseUid`, `phoneE164`) кладёт на
  запрос только `FirebaseAuthGuard`.
- **`users`** — признака платформы нет. `device_tokens.platform` — строка `ios | android | null`
  (`RegisterDeviceRequest.platform` в контракте, `PUT /v1/devices/:token`).
- **Следы веба в базе**: `consents.channel = WEB` (любой вид, в том числе `AD_MEASUREMENT` с `REJECTED` — отказ в
  баннере тоже пишется, после входа); `ad_attributions` — только веб (AURAT-0227), только при «Accept».
- **Атрибуты контакта** — `desk-attributes.ts`: `client_language` (`list`, AURAT-0196); определения создаёт
  `desk:setup` (`DeskSetupService.ensureDeskSchema`), он же ставит в очередь синк разговоров. Запись —
  `ChatwootContactPort.setClientLanguage` → `PUT /contacts/:id` с `custom_attributes` (у контакта Chatwoot
  **сливает**, не заменяет). Очередь `contact-attributes`, задание несёт только `userId`, читает строку при
  выполнении (`ChatSettingsService.pushLanguageToDesk`). Ставится только при смене языка.
- **Создание контакта** — `ProvisioningService.ensureChatwootIdentity` (первое сообщение / разговор): после
  `rememberChatwootIdentity` ставит задания фото и имени — образец «довезти то, что было до контакта».
- **Контракты** — `@aura/contracts` `v0.37.0`; имена на проводе там уже живут (`LANGUAGE_QUERY_PARAM = 'lang'`).

## Chatwoot (v4.15.1, исходник `chatwoot-manor`)

- `list` — фильтр только `equal_to / not_equal_to`, одно значение.
- `text` — `equal_to / not_equal_to / contains / does_not_contain`; `contains` — `ILIKE` (`filter_service.rb`,
  `operators.js`). Значит «Platforms» текстом «Android, Web» фильтруется «contains web».

## Выводы

- Одна точка определения — гард (там и `Origin`, и заголовки) → `AuthUser.platform`; одна точка записи —
  `ensureUser` (уже на каждом пути). Лишний запрос в базу — только когда платформа новая.
- Регистрация токена устройства — вторая точка для старых сборок без заголовка (`platform` в теле).
- Атрибуты контакта — та же очередь и то же задание: «положи все наши атрибуты контакта из строки».
- Бэкфилл веба — по `consents.channel = WEB` и `ad_attributions`; отсечка — первая веб-запись в базе вообще.

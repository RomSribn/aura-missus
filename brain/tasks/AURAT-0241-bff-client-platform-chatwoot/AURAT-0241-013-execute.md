# AURAT-0241-013 — Execute

Date: 2026-12-11. Slave: `slave-2`, branch `feature/AURAT-0241-bff-client-platform-chatwoot`. По спеке `007`
(v2) с решением `011` / одобрением `012`. **Ничего не закоммичено** — всё застейджено для ревью в IDE.

## Где изменения

| Репо | Что | Состояние |
|---|---|---|
| `aura-bff` (slave-2/master) | 77 файлов, +2316 / −203 | staged, не закоммичено |
| `aura-contracts` | ветка `feature/v0.38.0-client-platform` от `main`: `src/device.ts`, `README.md`, `package.json` (0.38.0) | не закоммичено; публикация (main + тег `v0.38.0`) — только после «да» владельца |
| Chatwoot | кода нет; после мёржа — прогон `desk:setup` на dev, потом на prod | — |
| Приложение | `AURAT-0242` (свой слот): шлёт `X-Aura-Platform: android\|ios` | — |
| Privacy | текст в `007` §8; публикует владелец до прода | — |

## Контракт (`@aura/contracts` 0.38.0)

`APP_PLATFORM_HEADER = 'X-Aura-Platform'`, `AppPlatform = z.enum(['android','ios'])`. BFF пока собирается против
локально подложенного `dist` 0.38.0 в `node_modules` (прецедент `AURAT-0236`); `package.json` / lock BFF всё ещё на
`v0.37.0` — **перепин на `v0.38.0` — после публикации контрактов**, до коммита BFF (иначе CI не соберёт).

## BFF — что сделано

- **Определение платформы** — `common/web/client-platform.ts`: `Origin` из `WEB_ALLOWED_ORIGINS` → `WEB`; иначе
  заголовок (`android`/`ios`, любой регистр, повтор заголовка → null); иначе null. `FirebaseAuthGuard` кладёт
  `authUser.platform`. Фолбэк — платформа device-токена в `DevicesService.register`.
- **БД** — `enum ClientPlatform`; `users.signupPlatform` / `platforms[]` / `lastPlatform`;
  `conversations.clientPlatform`. Миграция `20261211120000_client_platform`: DDL из `prisma migrate diff` +
  бэкфилл-оценка (device_tokens, consents WEB, ad_attributions; без удалённых аккаунтов; WEB как платформа
  регистрации — только для аккаунтов не старше первого веб-следа). **Против живой БД не запускалась** — проверка
  в маноре.
- **Запись** — `UsersService.ensureUser` → новый ряд получает платформу в том же upsert; существующий —
  `recordPlatform`: тот же `lastPlatform` → ноль записей; иначе один `UPDATE … IS DISTINCT FROM … RETURNING`, и при
  изменении + наличии контакта — job в `contact-attributes`.
- **Карточка контакта** — `setClientLanguage` → `setDeskFacts` (язык + 3 платформенных атрибута, merge).
  Пуш вынесен в `DeskContactFactsService` (profile), job несёт только `userId` и читает ряд при выполнении.
  Новый контакт создаётся уже с атрибутами (`createContact` → `custom_attributes`). Лимитер воркера 5/с
  (`CONTACT_ATTRIBUTES_RATE`).
- **`desk:setup`** — +3 определения контакта (Signed up via / Last active on — list; Platforms — text);
  изменённый список обновляется по id, без дублей; потом ставит пуш атрибутов всем с контактом и известной
  платформой, `jobId contact-facts-<userId>-<runAt>`.
- **Тред** — `ChatService.sendMessage`: после раннего возврата по idempotency-ключу, до поста —
  `recordClientPlatform`; сменилась и `DESK_PLATFORM_LINE` → серая activity-строка «Client writes via Web». Сбой
  строки — один warn (conversationId + reason), сообщение уходит. Каждое входящее сообщение несёт
  `content_attributes.client_platform` (`web`/`android`/`ios`) рядом с `translations`.
- **Бэкофис** — вкладка «Регистрации» `/backoffice/signups?days=7|30|90` (мусор → 30): карточки
  Web/Android/iOS/Неизвестно/Всего, таблица по дням (UTC, новые сверху), удалённые аккаунты исключены, плашка
  «до <дата миграции> — это оценка» из `_prisma_migrations`.
- **Удаление аккаунта** — `CLEARED_PROFILE` обнуляет три новых поля.
- **Env** — `DESK_PLATFORM_LINE` (по умолчанию `true`), в `.env.example` и `deploy/env/bff.env.example`.
- **Docs** — README: раздел *Client platform*, атрибуты контакта, вкладка «Регистрации», `desk:setup`.

## Проверки (в слоте, без стека)

- `tsc --noEmit` — чисто; `nest build` — чисто; `eslint` по изменённым файлам — чисто; prettier — чисто
  (кроме давнего форматирования `prisma-conversations.repository.ts`, оно было до задачи — не трогал).
- `jest` — **219 наборов, 3371 тест, всё зелёное**. Новые/расширенные тесты: `client-platform`, гард
  (Origin/заголовок/неизвестно), `UsersService` (без записи при той же платформе, одна запись + job только с
  контактом, сбой очереди не роняет запрос, отчёт), репозиторий (параметры raw SQL, create с платформой,
  `countSignupsByDay`, список для бэкфилла), `signups-report`, `DevicesService`, `deskContactAttributes` /
  строка, `desk-setup` (создание, повтор без изменений, обновление списка без дубля, отчёт CLI),
  `DeskContactFactsService` (push, `queueForEveryone` jobId), лимитер, provisioning (атрибуты в createContact +
  job), `ChatService` (строка перед первым сообщением, без строки при той же/неизвестной платформе, на ретрае и
  при выключенном флаге, сбой строки не роняет отправку, метка сообщения), клиент Chatwoot
  (`custom_attributes`, `client_platform`), messaging-сервис, репозиторий диалогов, env, smoke бэкофиса.

## Правки по ходу

- Спека `007`: ключ в `content_attributes` — `client_platform` (snake_case, как остальные ключи десков), не
  `clientPlatform`; текст спеки поправлен.

## Что остаётся (каждое — по отдельному «да» владельца)

1. Ревью диффа владельцем в IDE.
2. Публикация контрактов `v0.38.0` (main + тег) → перепин BFF `package.json` / lock.
3. Коммит BFF на ветку → ревью кода манором («Ответ Apple на апелляцию (2)»).
4. `wts-finish` в `develop` → в маноре: миграция на dev-БД, `desk:setup` на dev, проверка карточки / строки /
   страницы «Регистрации».
5. Privacy §02 опубликован → прод.
6. Сообщить `AURAT-0242` имя и значения заголовка.

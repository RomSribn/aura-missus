# AURAT-0221-007 — execute (B: память онлайна)

Дата: 2026-11-20. Слот slave-1, ветка `feature/AURAT-0221-now-slot-prod`. Не закоммичено — в stage
на ревью владельца.

## Что сделано (aura-bff)

- `src/modules/working-hours/inbox-roster.ts`:
  - ростер помнит, когда каждый чаттер последний раз был online (в памяти процесса);
  - `anyoneOnline()` = кто-то из текущего ростера online **или** был online меньше
    `SESSION_ONLINE_GRACE_SECONDS` назад;
  - чаттер, выпавший из inbox, теряет память;
  - новый `refresh()` читает мимо кеша и пробрасывает ошибку; общий in-flight чтения сохранён;
  - падение ленивого чтения — как раньше: прошлый список, без прошлого — `[]`.
- `src/modules/presence/presence.service.ts`: опрос presence (`PRESENCE_POLL_SECONDS`, 30 с) идёт
  через `InboxRoster.refresh()` + `anyoneOnline()`. Ростер свеж без запросов клиентов, точка персоны
  и «сейчас» читают один источник; точка тоже не мигает. Падение чтения — как было: значение не
  меняется, лог не чаще раза в 5 мин.
- Модули: `WorkingHoursModule` экспортирует `InboxRoster`, `PresenceModule` импортирует
  `WorkingHoursModule` (цикла нет).
- Env `SESSION_ONLINE_GRACE_SECONDS` (0–900, по умолчанию 180) — `env.schema.ts`,
  `deploy/env/bff.env.example`.
- Мёртвый код убран (правило 8): `fetchInboxAvailability` / `InboxAvailability` (порт, сервис,
  клиент). Их тесты на сервисного пользователя, кеш `/profile`, заданный id и ошибку перенесены на
  `fetchInboxAgents`.
- README: абзац «Online» в разделе рабочих часов (grace, опрос, `PRESENCE_DURATION`, админы).

## Тесты

- Новый `inbox-roster.spec.ts`, 8 тестов:
  - мигание внутри grace держит онлайн;
  - после grace — нет;
  - grace 0 = как есть;
  - не виденный online не считается (рестарт);
  - удалённый из inbox забыт;
  - `refresh` читает мимо кеша;
  - `refresh` пробрасывает ошибку и хранит прошлый список;
  - одно чтение на одновременные вызовы.
- `presence.service.spec.ts` переведён на ростер (+ тест «refresh до anyoneOnline»).
- Конфиги в `working-hours.service.spec`, `sessions.service.spec`, двух smoke-спеках дополнены.
- `tsc` ✓, `eslint` ✓, `npm run build` ✓.
- Полный `jest`: 206 наборов, 3184 теста — ✓.

## Не в коде (решения 006)

- A: `PRESENCE_DURATION=90` в env прод-Chatwoot — делает владелец. Chatwoot общий для обоих
  окружений, значение подействует и на dev.
- D: админы считаются онлайн, как и раньше. Владелец на Online вручную открывает «сейчас» в часах.
- Флаг `SESSION_WORKING_HOURS_ENABLED` на проде — владелец, после выката.

## Дальше

Ревью в IDE → коммит в ветку → мёрж через манора с одобрения владельца → проверка на bff-dev
(чаттер с `auto_offline`, фоновая вкладка) → решение о флаге на проде.

## Правка по ревью манора (2026-11-20)

- `anyoneOnline` больше не верит `online` из устаревшего чтения. Если Chatwoot падает, `agents()`
  отдаёт прошлый список сколько угодно — для часов (`includes`) это верно, для онлайна нет: чаттер,
  увиденный час назад, держал бы «сейчас» открытым весь сбой.
- Правило: онлайн = (чтение свежее, моложе `ROSTER_TTL_MS`, и агент в нём online) **или** с
  последнего online прошло меньше grace. От формулы манора `now − onlineAt < max(grace, TTL)`
  отличается одним: при grace 0 свежее чтение «offline» сразу офлайн (иначе `refresh` с офлайном
  ещё до 30 с держал бы прошлый online).
- Тесты: чтения падают дольше grace → `anyoneOnline() = false`, `includes(5) = true`; grace 0 и
  устаревшее чтение → офлайн.
- tsc ✓, eslint (`--max-warnings 0`) ✓, jest 206 наборов / 3186 тестов ✓.

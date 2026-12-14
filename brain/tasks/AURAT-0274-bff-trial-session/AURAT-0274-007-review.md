# AURAT-0274-007 — ревью манора, слова владельца, пин v0.45.0, коммит

Дата: 2026-12-14.

## Ревью манора (`review-backend`)

Блокирующих замечаний по коду нет. Прогоны манора в слоте: typecheck, eslint изменённых файлов, jest 69 наборов /
1701 тест — зелёные.

## Владелец (AskUserQuestion манора, дословно)

- «Поправить до коммита (Recommended)» — на три мелочи ниже.
- «Все шаги до dev (Recommended)». Текст варианта: «Манор публикует контракты; слот поднимает пин, npm ci, тесты,
  коммитит; манор вливает, настраивает Chatwoot dev, включает пробу на bff-dev и проверяет через API: проба на 0 $,
  отсчёт с ответа советника, продление до ответа — 409, первое продление с −50%, молчание советника и неявка.»

## Правки (мелочи ревью)

1. Вложенный тернарник выбора исхода в `finishIfDue` → `trialOutcomeAtEnd(trial)` в `trial-policy.ts`, с тестом.
2. Над `bookedFrom` — один комментарий вместо двух.
3. `TrialUnavailableError('')` → id человека (`requireTrialBookable(user.id, …)`).

Сверх ревью: абзац о пробе в README и метка `free-trial` в описании `desk:setup` — прежние задачи README
обновляли, а пробы в нём не было.

## Пин и проверки

- Манор опубликовал контракты: коммит `7d2612b`, merge в main `bd1be39`, тег `v0.45.0`.
- `npm install github:RomSribn/aura-contracts#v0.45.0` (lock → `bd1be39`), `rm -rf node_modules`, `npm ci`.
- `npm test` — 241 набор, 3790 тестов; `npm run lint`, `npm run typecheck` (сервер и клиент agent-desk),
  `npm run build` — чисто.

## Коммит

- Код: ветка `feature/AURAT-0274-bff-trial-session`, `d7d958e`.
- Брейн: шаги 001–007, поправка `AURAD-0027`, запись `AURAF-0017` — этим коммитом.

Дальше — шаги манора: мёрж, миграция, `desk:setup` на dev (в контейнере: `node dist/desk-setup.js`), env
`TRIAL_SESSION_ENABLED=true` на bff-dev и проверка через API по списку владельца выше.

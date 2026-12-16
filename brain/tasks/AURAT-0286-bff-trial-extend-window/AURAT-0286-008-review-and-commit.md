# AURAT-0286-008 — Ревью манора, правки, коммиты

Дата: 2026-12-16. Ревью манора пройдено. Слово владельца (через манора): «Правки → тег → develop → dev
(Recommended)» — слот правит две мелочи и коммитит, манор публикует тег `v0.47.0`, слот переводит пин, манор
вливает в develop и принимает на bff-dev.

## Правки по ревью

1. `trialExtendWindowEnd` — убран мёртвый параметр `reason`: все вызовы передавали `'EXHAUSTED'`. Doc: окно только у
   истёкшей пробы, `finishEarly` функцию не зовёт и окна не пишет. Тест `ENDED_EARLY` перенесён в сервис:
   `finishEarly` у отсчитанной непродлённой пробы зовёт `finish` без опций окна (репозиторий пишет `null`).
2. `isOneActiveViolation` — без широкой проверки `conversationId`: имя индекса, иначе колонки нарушения ровно
   `['conversationId']` (`meta.target` или `driverAdapterError.cause.constraint.fields`). Тесты: оба вида meta;
   индекс `(conversationId, idempotencyKey)` за него не принимается.

Принято манором без замечаний: охрана финиша по `expectedEndsAt`, ключ announce с `finishedAt`, `resumed` с
упоминанием и staff-чат, закрытие окна бронью с `session.updated`, `trialConsentState`, контракты `v0.47.0`.

## Проверки

typecheck (сервер + agent-desk), lint, build — чисто; jest — 243 набора, 3932 теста, все зелёные.

## Коммиты

- Контракты, `feature/v0.47.0-trial-extend-window`: `716c51d`.
- BFF, `feature/AURAT-0286-bff-trial-extend-window`: `a245b16`. Пин `@aura/contracts` — `#v0.46.0` (собранный
  `dist` подложен в `node_modules` слота).
- Missus не коммитится до закрытия задачи (wts-task).

Дальше: манор вливает контракты в main и ставит тег `v0.47.0` → слот: пин `#v0.47.0`, `npm install`, чистый
`npm ci`, проверки, отдельный коммит.

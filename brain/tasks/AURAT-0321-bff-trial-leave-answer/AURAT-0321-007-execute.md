# AURAT-0321-007 — Сделано: контракты и BFF, ждёт ревью

2026-12-25. Ничего не закоммичено, тега нет.

**Контракты** — общий клон `aura-contracts`, ветка `feature/v0.56.0-pay-question`: `pay-question.ts`, `trial-leave.ts`,
`CardTopUpRequest.context`, `CardTopUpLeaveRequest.askedOn`, README, версия `0.56.0`. Только добавления.

**BFF** — ветка `feature/AURAT-0321-bff-trial-leave-answer`, по спеке `005`:

- `GET /v1/wallet/pay-question`: правила — чистая функция `pay-question-rules.ts`, факты — `PayQuestionRepository`;
- `POST /v1/sessions/:sessionId/leave-answer` → `204`: `TrialLeaveService`, запись под блокировкой кошелька;
- попытка оплаты хранит `payContext` и `leaveAskedOn`; незнакомый `context` отбрасывается, а не `400`;
- миграция `20261225120000_trial_leave_answers`, только добавления;
- удаление аккаунта удаляет строки `trial_leave_answers` и обнуляет `leaveAskedOn`; `payContext` остаётся;
- «Почему не оплатили»: столбец «После пробы, без попытки», две строки ответов, прочерки, плитка и пометка
  «при следующем заходе» под «Веб»;
- OpenAPI, README.

**Проверено в слоте** на локально подставленной сборке контрактов: typecheck, lint, build чистые; jest — 301 файл,
5373 теста, все прошли. SQL миграции совпал с `prisma migrate diff` между старой и новой схемой, кроме добавленного
`IF NOT EXISTS`.

**Не проверено:** настоящей базы здесь нет. Миграция, блокировка кошелька и SQL отчёта (`UNION` трёх таблиц) на Postgres
ни разу не выполнялись — это bff-dev, список в `005` §8.

**Отличий от спеки нет.**

**Открыто**

- `package.json` BFF остаётся на `v0.55.0`: после тега — пин и `npm ci`, до этого мёржить нельзя, CI не соберётся.
- В `node_modules` слота лежит подставленная сборка; `npm ci` при пине её заменит.
- Строка `AURAF-0020-058` описывает то, что на проде. Обновить, когда выйдет веб (`AURAT-0315`).

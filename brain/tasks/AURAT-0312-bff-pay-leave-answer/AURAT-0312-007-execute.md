# AURAT-0312-007 — Сделано: контракты и BFF, ждёт ревью

2026-12-20. Ничего не закоммичено, тега нет.

**Контракты** — общий клон `aura-contracts`, ветка `feature/v0.53.0-card-leave-answer`: `CardTopUpLeaveAnswer`,
`CardTopUpLeaveContext`, `CardTopUpLeaveRequest` в `card-top-up.ts`, README, версия `0.53.0`. Только добавления.

**BFF** — ветка `feature/AURAT-0312-pay-leave-answer`, по спеке `005`:

- маршрут `POST …/card/:paymentId/leave-answer` → `204`, `CardTopUpService.leaveAnswer`, запись —
  `recordLeaveAnswer` (два условных `UPDATE`);
- миграция `20261220130000_card_leave_answer`: два enum и три nullable-колонки;
- удаление аккаунта обнуляет три колонки (`removePersonalRows`, поэтому и повторная чистка);
- README: маршрут и что `context` — слова клиента, только для отчёта.

Новые тесты: сервис, репозиторий, соответствие кодов контракта, базы и OpenAPI, HTTP
(`card-leave-answer.smoke.spec.ts`), удаление аккаунта.

**Проверено в слоте** на локально подставленной сборке контрактов: typecheck, lint, build чистые; jest — 288 файлов,
5183 теста, все прошли. SQL миграции совпал с `prisma migrate diff` между старой и новой схемой. Настоящей базы здесь
нет: сама миграция и `UPDATE` на Postgres проверяются на bff-dev.

**Отличий от спеки нет.**

**Открыто**

- `package.json` BFF остаётся на `v0.52.0`: после тега — пин и `npm ci`, до этого мёржить нельзя.
- В `node_modules` слота лежит подставленная сборка. Preflight её не заметит, потому что смотрит только на lock; `npm ci`
  при пине её заменит.
- Отчёт манора: `CREDITED` с ответом считать отдельной строкой (`006`).

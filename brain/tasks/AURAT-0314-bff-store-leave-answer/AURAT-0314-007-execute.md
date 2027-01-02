# AURAT-0314-007 — Сделано: контракты и BFF, ждёт ревью

2026-12-20. По спеке `005`. Ничего не закоммичено, тега нет.

**Контракты** — `aura-contracts`, ветка `feature/v0.55.0-store-leave`: `store-leave.ts`, `pay-leave.ts`, README, версия `0.55.0`.
Карточные имена и типы прежние.

**BFF** — ветка `feature/AURAT-0314-bff-store-leave-answer`:

- миграция `20261220150000_store_leave_answers`: `STORE_PAYMENT` в enum и таблица `store_leave_answers`;
- маршрут `POST /v1/wallet/top-ups/store/leave-answer`, `StoreLeaveService`, `PrismaStoreLeaveAnswersRepository`;
- удаление аккаунта удаляет строки (`removePersonalRows`);
- отчёт: `CardLeaveReportRepository` переименован в `LeaveReportRepository`, два источника через `UNION ALL`, «потом
  оплатили» по `TOPUP` в леджере;
- экран: переключатель «Все · Веб · Приложение», плитки про лист стора, платформа на карточке, доступ без флага карт;
- OpenAPI, README.

**Проверено в слоте** на подставленной сборке контрактов: typecheck, lint, build чистые; jest — 296 наборов, 5272 теста.
SQL миграции совпал с `prisma migrate diff` (отличается только `IF NOT EXISTS`). Страницу посмотрел в браузере на
выдуманных данных, 1280 и 500 px.

**Не проверено:** всё, что делает сам Postgres, — миграция, блокировка кошелька, SQL отчёта. В слоте базы нет, тесты держат
только порядок шагов, условия и текст запроса.

## «Потом оплатили» на bff-dev без платежа

**Зачисления без платежа на bff-dev нет.** В черновике спеки я предложил тестовое пополнение, это была ошибка: на bff-dev
`NODE_ENV=production`, и `POST /wallet/top-ups` там отвечает `503`. Dev-токены Google Play по той же причине выключены, а
промокод пишет `PROMO_CREDIT` и считаться не должен.

Проверить можно по прошлому зачислению: поставить вопрос на минуту раньше него и откатить транзакцию. В базе ничего не
останется.

```sql
BEGIN;
INSERT INTO "store_leave_answers"
  ("id", "walletId", "productId", "amountMinor", "storeOpened", "context", "answer", "askedAt")
SELECT gen_random_uuid(), l."walletId", 'aura.topup.usd5', 500, true, 'TOP_UP', 'NOT_NOW', l."createdAt" + d.shift
  FROM (SELECT "walletId", max("createdAt") AS "createdAt" FROM "ledger_entries"
         WHERE "type" = 'TOPUP' GROUP BY 1 ORDER BY 2 DESC LIMIT 1) l,
       (VALUES (interval '-1 minute'), (interval '1 minute')) d(shift);
SELECT s."askedAt", EXISTS (
         SELECT 1 FROM "ledger_entries" l
          WHERE l."walletId" = s."walletId" AND l."type" = 'TOPUP' AND l."createdAt" > s."askedAt"
       ) AS "paidLater"
  FROM "store_leave_answers" s WHERE s."productId" = 'aura.topup.usd5' ORDER BY 1 DESC LIMIT 2;
ROLLBACK;
```

Ожидаем: строка позже зачисления — `false`, раньше — `true`. Это проверяет условие на настоящем леджере, но не весь путь
«ответил, потом заплатил».

## Открыто

- `package.json` BFF остаётся на `v0.54.0`. После тега — пин отдельным коммитом, до этого мёржить нельзя.
- В `node_modules` слота лежит подставленная сборка, `npm ci` при пине её заменит.

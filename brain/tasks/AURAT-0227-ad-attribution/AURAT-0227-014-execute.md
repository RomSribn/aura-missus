# AURAT-0227-014 — execute: clean-code правки (013)

Date: 2026-12-08. Все 14 пунктов «сейчас» из 013; логика не менялась.

1. `deliver`: предикат `isUsableContext(context, now)` (сужает тип), чистая
   `toConversionEvent(job, context, user)`; deliver = проверки → send → лог.
2. `store` → чистая `toChoice(...)`; контекст строится только при accepted.
   `webOrigin(origin, allowed)` в `common/web/web-origins.ts`, `requestChannel` через неё (+ тест).
3. `plausibleDecidedAt(value, now)` — модульная, экспортирована, через `ageMs` (+ тесты).
4. `countRegistration` → `claimRegistrationEvent` + JSDoc «и ставит CompleteRegistration в очередь».
5. `AdChoice` = `AcceptedAdChoice | RejectedAdChoice` (у REJECTED нет touch/context);
   `AdAnswer {version, decision}` для «последнего ответа».
6. `recordChoice` → `appendIfNew` / `forget` / `storeAccepted`; общий `findLatestAnswer(client)`
   для tx и prisma; `isNewAnswer(latest, answer)` экспортирован, свой spec
   (`prisma-ad-attribution.repository.spec.ts`), им же пользуется фейк.
7. `topUpStarted(TopUpEvent)` / `topUpCredited(CreditedTopUpEvent)` — объект;
   `FakeAdAttribution` пишет `{ kind, ...event }`.
8. Клиент Meta: `ServerEventWire` / `UserDataWire` / `EventsRequestWire`, `toUserData`,
   `private post(body)` без `let`, URL в конструкторе, `readJson`; без ответа — `status: null`.
9. `ConversionsError` (база: status, code, traceId) и `describeFailure` без вложенного тернарника;
   `FailureStatus = number | null`.
10. Процессор: `switch` только разводит; `private send(data)`, `failureFields(data, error)`.
11. `env.schema`: `const missing = …; for (const key of missing)`.
12. Миграция: `ad_attributions_first_touch_whole` / `_context_whole` / `_registration_whole`
    вместо одного `groups_whole` (условия те же).
13. Тесты: фейки, `build()`, `accepted()` / `rejected()` и константы (`ALICE_ID`, `CLICK_FBC`,
    `BROWSER_FBP`, …) — в `ad-attribution.spec-fixtures.ts`; тесты «и … и» разбиты по одному
    понятию (service: record / card rail / sweep; client: имена через `it.each`, throttling и
    refusal отдельно).
14. «(В4)» → «(AURAT-0227 В4)».

Проверки: typecheck, lint, build — ок; 210 suites / 3270 tests. Prettier — мои файлы чистые
(53 чужих файла с замечаниями были на develop до задачи). Фикстуры исключены из сборки
(`tsconfig.build.json`, `**/*.spec-fixtures.ts`).

Не закоммичено (staged поверх `22b9966`). Дальше: дифф координатору → «да» владельца → коммит
→ «да» на мёрж.

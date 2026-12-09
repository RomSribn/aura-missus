# AURAT-0227-013 — clean-code review (manor-1d)

Date: 2026-12-08. Ревью читаемости диффа `ffa420f..22b9966` по clean-code. Блокеров нет; логику
не меняем, тесты — зелёные.

## Сейчас (до мёржа)
1. `deliver`: предикат `isUsableContext`, чистая `toConversionEvent`.
2. `store`: чистая `toChoice`, контекст только при accepted; `webOrigin(origin, allowed)` в
   `web-origins.ts`, `requestChannel` — через неё.
3. `sensibleDecidedAt` → модульная `plausibleDecidedAt(value, now)` через `ageMs`.
4. `countRegistration` → `claimRegistrationEvent` + JSDoc.
5. `AdChoice` — размеченное объединение по `decision`.
6. `recordChoice` → `appendIfChanged` / `forget` / `storeAccepted`; общий `findLatestDecision`;
   предикат «ответ изменился» — экспортируемый, со своим тестом.
7. `topUpStarted` / `topUpCredited` — один объект вместо позиционных аргументов.
8. Клиент Meta: типы `ServerEventWire` / `UserDataWire`, `toUserData`, `post`, URL в
   конструкторе, `readJson`, без магического 0.
9. `conversions.port`: базовый `ConversionsError`, `describeFailure`.
10. Процессор: `send(data)`, `failureFields`.
11. `env.schema`: `missing` отдельно от `for…of`.
12. Миграция: CHECK на три именованных (first_touch / context / registration).
13. Тесты: фикстуры в `ad-attribution.spec-fixtures.ts`; одно понятие на тест; константы.
14. «(В4)» → «(AURAT-0227 В4)».

## Потом (не в этой задаче)
- `@RequestClient()` для `origin` / ip / UA вместо параметров `start()`.
- Общий `errorName()` (9 повторов в BFF).
- `openapi.ts` пишется руками рядом с zod — два источника.

Дальше: правки → 014-execute → дифф координатору → «да» владельца на мёрж.

# AURAT-0296-008 — Правки по ревью манора

2026-12-17. Ревью манора (review-backend): блокеров нет. Владелец: «учесть замечания». Манор у себя прогнал lint, typecheck и 49 наборов / 963 теста — зелёные.

## Сделано

1. **Один `StaffClock` вместо повторяющихся замыканий.** В `common/time/staff-time.ts` — `staffClock(timeZone)`, возвращает `{ label, time, slot, stamp }`; форматтер даты создаётся один раз на часы. Функции `staffTime` / `staffSlot` / `staffStamp` убраны. `DeskNoteChannel` и `StaffChatNoticeChannel` получают часы один раз (в конструкторе и в фабрике); вспомогательные функции заметок принимают `clock`, а не `timeZone`. На эти же часы переведены атрибуты Chatwoot (`deskAttributeDefinitions`, `deskConversationAttributes`) и сообщение о бюджете перевода.
2. **Тест шага на проде.** `desk-setup.service.spec.ts`: определения с подписями «Session starts (UTC)» / «Session ends (UTC)» → `ensureDeskSchema` сообщает `aura_session_starts_at` и `aura_session_ends_at` в `definitionsUpdated` и вызывает `updateAttributeDefinition` с «(Kyiv)».
3. **`SHORT_DATE` → `shortDate(timeZone)`.**

Из необязательных:
- Комментарии без истории: в `env.schema.ts` — «команда работает по Киеву», в шапке `staff-time.ts` — то же, без рассказа про AURAT-0084.
- `push.view.ts`: обёртка `day` убрана, вызывается `formatStaffDay`.
- Представления бэк-офиса: импорт `common/time/staff-time` поставлен первым; в `desk-setup.service.spec.ts` — тоже.

Не сделано (на моё усмотрение):
- Одна инъекция вместо чтения `STAFF_TIME_ZONE` в нескольких конструкторах: нужен глобальный провайдер и правка всех smoke-спек с собственными модулями; чтение из конфига в каждом сервисе — так же, как уже читают `SESSION_SLOT_TIMEZONE`. Оставил.
- Позиционный параметр `TranslationBudget` перед `now`: оставил, манор разрешил.

## Проверки

Без БД. `npm test` — 256 наборов / 4195 тестов (+1 — переименование при `desk:setup`), `npm run lint`, `npm run typecheck`, `npm run build` — чисто. Prettier — только на файлах, которые и до правки были отформатированы; четыре файла перевода правлены вручную.

## После мёржа на проде — без изменений

`desk:setup` обязателен (переименование атрибутов в «(Kyiv)»).

## Дальше

Повторная проверка манора → решение владельца о мёрже.

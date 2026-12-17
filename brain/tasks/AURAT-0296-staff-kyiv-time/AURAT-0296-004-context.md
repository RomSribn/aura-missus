# AURAT-0296-004 — Контекст (код develop `ec1eee7`)

## Где сотрудник видит время в UTC

| Место | Кто видит | Код |
|---|---|---|
| Заметки стола Chatwoot: бронь / перенос / отмена / «через 5 минут» / начало / продление / возврат после пробы | чаттер | `sessions/notices/desk-note.channel.ts` ← `notice-time.ts` (`utcSlot`, `utcTime`) |
| Чат сотрудников (Telegram), те же события сессий | сотрудники | `sessions/notices/staff-chat.channel.ts` ← `notice-time.ts` |
| Атрибуты разговора «Session starts (UTC)» / «Session ends (UTC)» | чаттер | `chatwoot/desk-attributes.ts` (`formatUtc`, подписи) |
| «⛔ … budget reached — Off until 1 Jan (UTC)» | чат сотрудников (Telegram), **не клиент** | `translation/translation-notices.ts` |
| Бэк-офис: моменты времени «…, UTC» | операторы | `backoffice/views/format.ts` `formatUtc` → reviews, promo-codes, card-top-ups, campaigns, campaign-translations, clients (дата регистрации), push, deletions, signups (только «С … UTC платформа записывается») |

Манор назвал из бэк-офиса только reviews и promo-codes; тот же `formatUtc` стоит ещё в 7 страницах.

## Уже в поясе человека или продукта — не трогать

- `agent-desk/client/*` — время браузера; `dayLabel` в `schedule.ts` форматирует ярлык дня, не момент.
- Расписания чаттеров (`working-hours`, `schedules.view`) — пояс каждого / `SESSION_SLOT_TIMEZONE`.
- Промокоды «Действует до», окна кампаний — `SESSION_SLOT_TIMEZONE` (`data.timeZone`).
- Письма клиентам — `winback` (пояс человека, запасной UTC).
- Агрегаты по UTC-суткам: регистрации по дням (`signups`, «День, UTC»), месяц бюджета перевода (`translation-budget.ts`), возраст в заметке о клиенте (`desk-client-note.ts`, дата рождения без пояса).

## Технически

- Node 22 (`node:22-alpine`, full-icu): `Europe/Kyiv` знаком, Intl даёт GMT+2 зимой и GMT+3 летом.
- Есть `isKnownTimeZone` и `zonedClock` / `zonedDateKey` в `common/time/zoned-date.ts` — переиспользовать.
- `backoffice/views/format.ts` нарочно форматирует без Intl («не зависеть от ICU»); с поясом без Intl не обойтись — ICU уже нужен `SESSION_SLOT_TIMEZONE` и проверке пояса при старте.
- Атрибуты Chatwoot пишутся при смене состояния сессии; подписи — через `desk:setup`.

Дальше: 005 — спека.

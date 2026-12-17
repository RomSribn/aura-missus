# AURAT-0296-007 — Реализация

2026-12-17, slave-1, ветка `feature/AURAT-0296-staff-kyiv-time` (от develop `ec1eee7`). Код не закоммичен, всё в индексе — ждёт ревью манора (review-backend).

## Что сделано

- **Настройка** `STAFF_TIME_ZONE` (`env.schema.ts`): по умолчанию `Europe/Kyiv`, проверка `isKnownTimeZone` при старте. Строки в `.env.example` и `deploy/env/bff.env.example`. На проде задавать не нужно.
- **Общий модуль** `src/common/time/staff-time.ts`: `zoneLabel` (`Europe/Kyiv` → `Kyiv`, `America/New_York` → `New York` — замечание манора), `staffTime` («16:30 Kyiv»), `staffSlot` («Dec 18, 16:30 Kyiv»), `staffStamp` («2026-12-18 16:30 Kyiv»). Смещения считает Intl. `notice-time.ts` удалён; почему больше не UTC (AURAT-0084) — в шапке нового модуля.
- **Заметки стола и чат сотрудников**: `desk-note.channel.ts`, `staff-chat.channel.ts`, `session-notice-channels.ts` — пояс из конфига.
- **Атрибуты Chatwoot** (`desk-attributes.ts`): значения `2026-12-18 16:30 Kyiv`, подписи «Session starts (Kyiv)» / «Session ends (Kyiv)». Пояс передают `ChatwootMessagingService`, `ProvisioningService`, `DeskSetupService`.
- **Бюджет перевода** (`translation-notices.ts`, `-budget.ts`, `-config.ts`, `.service.ts`): «Off until Dec 1, 02:00 Kyiv». Сам месяц бюджета по-прежнему UTC.
- **Бэк-офис, все 9 страниц**: `format.ts` — `formatStaffTime` / `formatStaffDay` вместо `formatUtc` (пояс через Intl, русские месяцы по-прежнему вручную); отзывы, промокоды, пополнения картой, кампании, переводы кампаний, клиенты, пуши, удаления, строка на странице регистраций. Пояс берётся из `BackofficePagesService.staffTimeZone`, контроллеры передают его в представления. В заголовках «…, Kyiv» вместо «…, UTC».
- **Не тронуто** (по спеке): дни регистраций («День, UTC»), «Действует до» и окна кампаний (`SESSION_SLOT_TIMEZONE`), CSV промокодов (`redeemed_at_utc` — машинные данные), `<time datetime>` (ISO UTC), agent-desk/client, расписания, письма, возраст клиента.

## Тесты

- Новые: `staff-time.spec.ts` — зима UTC+2, лето UTC+3, сам переход 25 окт, полночь (дата меняется), `New York`, `Buenos Aires`, `UTC`; `env.schema.spec.ts` — значение по умолчанию Kyiv и отказ на `Europe/Atlantis`; `desk-attributes.spec.ts` — подписи «(Kyiv)», зима через полночь; `views.spec.ts` — формат бэк-офиса летом, зимой, через полночь.
- Обновлены ожидания в спеках заметок, чата сотрудников, Chatwoot, бюджета перевода, представлений бэк-офиса; заглушка конфига `staff-time.spec-fixtures.ts`; в smoke-спеках бэк-офиса добавлен `STAFF_TIME_ZONE`.
- Всё без БД. Гейт слота: `npm test` — 256 наборов / 4194 теста зелёные, `npm run lint`, `npm run typecheck`, `npm run build` — чисто.
- Prettier запускался только на тех изменённых файлах, которые и до правки были отформатированы; четыре файла перевода, которые не были, правлены вручную без переформатирования.

## После мёржа на проде — обязательно

- **`desk:setup`**: Chatwoot переименует атрибуты «Session starts/ends (UTC)» → «(Kyiv)». Без него в панели останутся старые подписи при новых значениях.
- У уже забронированных сессий значение атрибута остаётся «… UTC», пока с сессией не случится следующее событие. Старые заметки и сообщения в Telegram не переписываются.

## Дальше

Ревью манора (review-backend) → правки, если будут → коммит → вопрос о мёрже.

# AURAT-0296-001 — Начало

Дата: 2026-12-17. Слот: aura-bff-manor slave-1, ветка `feature/AURAT-0296-staff-kyiv-time` (master и missus). ID выдан манором aura-app-manor (`manor-1d`).

## Запрос

Чаттеры просят перевести время во всех уведомлениях на киевское.

Ответ владельца на вопрос об объёме: «только статическое время, где мы уже подстраиваемся под время локальное человека — не меняем ничего».

## Что передал манор (подсказка, не решение)

- Где сотрудники видят время в UTC: `sessions/notices/notice-time.ts` → `desk-note.channel.ts`, `staff-chat.channel.ts`; `chatwoot/desk-attributes.ts` (`formatUtc`, подписи «Session starts/ends (UTC)», после прода нужен `desk:setup`); бэк-офис `views/reviews.view.ts`, `views/promo-codes.view.ts`; `translation-notices.ts` — проверить, кто видит.
- Не трогать: agent-desk/client, расписания чаттеров, «Действует до» у промокодов, письма клиентам, границы суток в отчётах и бюджетах.
- Рекомендация: env `STAFF_TIME_ZONE` (по умолчанию `Europe/Kyiv`, проверка `isKnownTimeZone`), подпись пояса «Dec 18, 16:30 Kyiv», летнее/зимнее время через Intl, тесты на UTC+2 и UTC+3.
- Порядок: короткая спека → одобрение владельца через манор → реализация.

## Дальше

002 — проверка брейна.

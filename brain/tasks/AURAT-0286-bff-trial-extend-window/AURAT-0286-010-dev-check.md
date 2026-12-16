# AURAT-0286-010 — Приёмка на bff-dev

Дата: 2026-12-16. Проверял манор; ответы советника в Chatwoot «Aura Dev» давал владелец. Develop `fd95377`
(влита ветка задачи), миграция `20261216120000_trial_extend_window` применена.

## Как проверяли

Новый тестовый номер (№6), советник Olivia Flores, бронь пробы «сейчас» через API. Баланс для продления —
публичный промокод dev ($40): песочная страница Checkout не заполнилась headless-скриптом.

## Результат

1. **Проба без ответа** (17:18–17:28 UTC): FINISHED, outcome `unanswered`, `extendableUntil` null. У пробы без
   ответа окна нет, проба вернулась номеру.
2. **Проба с ответом**: ответ в 18:52:30 запустил отсчёт; конец в 18:55:30 — EXHAUSTED, outcome `used`,
   `extendableUntil` 19:00:30 (+5 мин).
3. **В окне, через 40 с**: `extension-pricing` 200 — 10/20/30 мин за 1600/3200/4800 при подытоге 3200/6400/9600,
   оффер `first_session` −50%.
4. **`extend` 201** в 18:56:14: ACTIVE, `bookedMinutes` 13, `endsAt` 19:06:13 (= сейчас + 10),
   `finishedAt` / `finishReason` / `outcome` / `extendableUntil` — null; с баланса списано $16.
5. **Лента**: `session_started` 18:51:39 → ответ 18:52:30 → `session_finished` 18:55:30 → `session_started`
   18:56:14 → `session_finished` 19:06:14. Второй конец не схлопнулся с первым — ключ announce с `finishedAt`
   работает.
6. **Конец продлённой**: FINISHED EXHAUSTED 19:06:13, outcome снова `used`, нового окна нет; в кошельке проба и
   оффер — `active: false`.

## Открыто

- Заметка «🔔 Client is back…» и метка `paid-session` в Chatwoot — ждём подтверждения владельца (манор впишет).
- Веб AURAT-0284 влит в develop (`2ccb604`) и выложен на web-dev, владелец проходит путь вживую.
- `wts-release` — после подтверждения владельца, по его слову.

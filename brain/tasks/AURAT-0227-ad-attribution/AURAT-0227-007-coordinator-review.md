# AURAT-0227-007 — coordinator review

Date: 2026-12-07. Ревью спеки 005 — manor-1d (aura-app-manor). Итог: «в целом принимаю», правки
внесены в 005 (v2). Код — после «да» владельца; сводку владельцу несёт координатор.

Согласовано с вебом (`AURAT-0228`):
1. Id регистрации выдаёт BFF (`completeRegistrationEventId`). Веб убирает свой uuid и isNewUser.
   Веб зовёт `/me/ad-attribution` сразу после входа (если выбор уже сделан) и при каждом выборе
   вошедшего; без выбора не зовёт.
2. InitiateCheckout — после создания сессии Stripe, одно на `paymentId`; пиксель в той же точке.
3. Пиксель не передаёт `external_id`, телефон и uid. CAPI `external_id` оставляет.

Правки в 005:
4. `CardTopUpRequest.adAttribution` терпимое: битое → отбросить + warn, оплата идёт. На
   `/me/ad-attribution` 400 допустим. Лимит `fbc` — 1024. Длинный fbclid веб отбрасывает.
5. 7 дней Meta — по `event_time` (у Purchase — `settledAt`).
6. Контекст (IP, UA, fbc, fbp) — не дольше 7 дней: не используется и стирается (почасовая чистка).
7. `event_source_url` — из колонки `contextOrigin`.
8. `superRefine`: при `rejected` запрещены `firstTouch`, `fbc`, `fbp`.
9. Повторы Graph API: 5xx, сеть, `is_transient`, коды 4/17/32/613; прочие 4xx — без повтора.
10. Модули: `ad-attribution` (домен + очередь), `meta` (порт + адаптер). Wallet зовёт только
    `topUpStarted` / `topUpCredited`.
11. Нейминг: `acceptedAt` → `recordedAt` с `@map("accepted_at")`; `firstTouchAt` →
    `firstTouchSavedAt`.

Решения §8: В1 два флага — да; В2 стирать при отзыве — да; В3 `decidedAt` — да; В4 1 час — да;
В5 английский текст `ads-v1` (`body` + категория `ads`) — в v0.36.0, черновик координатора в
005 §1, финальные слова — по «да» владельца.

Проверено координатором: `bff.aura-app.cc` → Coolify напрямую, `request.ip` при `trustProxy: 1`
верный.

Дальше: «да» владельца → 008-approval.

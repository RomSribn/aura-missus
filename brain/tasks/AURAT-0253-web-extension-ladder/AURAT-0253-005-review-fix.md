# AURAT-0253-005 — Замечания ревью манора (review-slave) исправлены

Date: 2026-12-13

Решение владельца (2026-12-13): кампания в строке-источнике — «Winter sale −20%», без имени не называется;
ключ `banner.campaign` остаётся, приложение берёт его 24 перевода — менять только через манора.

1. **Переводы общих строк — из приложения** (`aura-app-manor` slave-1, `features/paid-session/config/locales`):
   `banner.nextBlock_*` (`{{price}}` → `<price></price>`, формы множественного числа приложения),
   `banner.extensionStep`, `banner.extendCta`, `sheet.extensionChip`, `sheet.ladderTitle` — 23 языка, сверено
   скриптом: 0 расхождений. `ladderTitle` теперь ≤ 48 везде. Свои веб-ключи `banner.campaign` и `sheet.ladderStep`
   пишут процент так же, как `extensionStep` языка (fr — ` %`).
2. **Отдельный тег цены продления** `ExtensionPricing` (id = сессия) в `shared/api/base-api.ts`: `getExtensionPricing`
   его отдаёт, успешный `extend` сбрасывает только его — сама сессия не перечитывается (она уже в кэше из ответа).
   `Session/<id>` — по-прежнему для 409 `session_price_changed`.
3. `@sensitive price` / `@sensitive discount` → `@sensitive payment`, как в приложении.
4. `lib/nudge.ts`: комментарий прямо — у продления не бывает скидки первой сессии, поэтому `offerPct` — `null`.
5. 8 новых файлов войдут в коммит (коммит — по слову владельца).

Гейт: lint ✔, typecheck ✔, vitest 160 / 2712 ✔, prettier на изменённых ✔.

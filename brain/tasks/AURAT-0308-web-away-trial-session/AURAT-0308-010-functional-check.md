# AURAT-0308-010 — Функциональная проверка манора

Дата: 2026-12-18. web-dev с develop `41ec337` (мёрж 0308, одобрение владельца в моменте; деплой Coolify закончен
в 16:09Z), headless Chrome 390×844 со своим профилем, тестовый номер №10 — тот же аккаунт, что в проверке
приложения `AURAT-0307-009`. Код слота — `f7c7694`.

## Результаты

1. **/sessions → Past**: «Dec 18 · Didn’t take place», «Dec 16 · Didn’t take place» ✓.
2. **Лист сессии**: бейдж «DIDN’T TAKE PLACE»; причина — «Sunshine Hanna replied while you were away. Your free
   minutes weren’t used.» (away) и «Sorry — Olivia Flores couldn’t reply in time. Your free minutes weren’t used.»
   (unanswered) ✓. Кнопки «Open chat» и «Book again».

## Не в этой задаче

3. «Paid from balance $0.00» у бесплатной пробы — известный пункт бэклога («Paid from balance» на вебе для проб).

Дальше: веб на прод (PR develop → main) — только по слову владельца.

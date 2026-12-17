# AURAT-0305-006 — Одобрение спеки

Дата: 2026-12-18. Передал манор `manor-1d` (сессия «Ответ Apple на апелляцию (2)»).

Владелец: «Как рекомендуешь (Recommended)» — по холсту вариантов манора для спек `0304` и `0305`. Одобрены все пять
решений `005`.

Уточнения манора:
1. Плашка в треде — вариант C веба: в `you` справа пусто, в `advisor` справа «Joining…»; строка под «FREE TRIAL»
   переносится на вторую строку, без обрезки. «Joining…» — цветом, допустимым на plum (белый, `gold`, `onPlumTeal`),
   не `ink2` (на вебе ошибка 2,6:1 — не повторять).
2. `away` — заметка без кнопки, только при `wallet.trial.active`. Заголовок «Your free trial is yours again», текст
   «{{name}} replied while you were away. Your free minutes weren’t used.» (веб без «book them again»); имя без
   согласования по роду, как в вебовском `after.again.text`.
3. Оффер в продлении — существующая `session:discount.welcomeOffer`.
4. `no_show` / `used` — как сейчас.
5. Общие с вебом слова: плашка `you` — «Your {{count}} free minutes start when you reply»; голос — «Free trial with
   {{name}}: your free minutes start when you reply. Open the session.» Переводы веба — `aura-web-manor` slave-1,
   `entities/session/config/locales/<lang>.ts`, `banner.trial.you_*`, `banner.trial.labelYou`; если пишу раньше —
   сверить потом. Экран сессии — те же слова, кнопка «Open chat».

Права BFF на отзыв после неудачной пробы манор проверит отдельно. Мёрж и OTA — только по слову владельца через манор.

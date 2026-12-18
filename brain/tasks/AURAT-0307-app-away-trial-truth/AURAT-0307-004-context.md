# AURAT-0307-004 — Контекст (код — develop `935b06a`)

**(а) Порядок.** `ChatThreadScreen.tsx:209–214` отдаёт фрагмент; ячейка перевёрнутого списка —
`column-reverse` (`VirtualizedListCellRenderer.js`, `styles.columnReverse`), дети фрагмента — её прямые дети.
Перевёрнутый список в приложении один. Тесты смотрели только наличие текста, не порядок.

**(б) Несостоявшаяся проба сейчас.** Исход `trial.outcome` в приложении читает только `endedAwayWith` (заметка).
`away`, `unanswered` и `no_show` приходят как `FINISHED` и показаны одинаково — как проведённая сессия:
- экран сессии: «COMPLETED», «→ 02:01», «00:52 – 02:01 · 3 min», «Paid from balance $0.00», «Saved $7.80»
  (`sessionSavingMinor` = тариф × минуты − 0);
- вкладка Sessions, Past: «дата · N min», где N = `finishedAt − startedAt` — время **ожидания** (у найденной
  пробы 69 min), и кнопка «Review»;
- тред: «How was your reading?» под концом — её условие: человек когда-либо писал советнику, и в треде есть конец.

**Что знает сервер** (BFF, `trial-policy.ts`, `sessions.service.ts`): у всех трёх исходов
`trial.clockStartedAt === null` — бесплатные минуты не начинались; `costMinor` 0 (продление до старта — 409).
Второй `away` закрывается как `no_show`. Маркер в чате у `away` и `no_show` обычный, `session_finished`, —
тред узнаёт исход только из `GET /v1/sessions`; у `unanswered` маркер свой.

**Веб** (`aura-web` develop `5c51f5e`): то же самое — `hero.completed`, строка «saved», `ReviewAction` у любой
`FINISHED`. Своих слов для исхода на экране сессии нет — общие слова пишем сейчас.
Слова причин уже есть в приложении на 24 языках: `session:trial.again.away` / `.unanswered` (`AURAT-0305`).

**Запросы треда:** `useTrialAgain` и `useMoonAfterOffer` читают `GET /v1/sessions` каждый сам.

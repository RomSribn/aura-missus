# AURAT-0280-009 — Privacy опубликована, сверка манора

Date: 2026-12-15 · Манор `manor-1d`. Владелец: «опубликовал, проверь».

## Сверка

Живую `/privacy/` (200) сравнил по тексту со снимком до публикации (`002`, sha256 `67a494b410af6a11…`).

- **Изменились ровно восемь блоков текста.** В них стоят все пункты 2–9 промпта `002`, слово в слово:
  1. §02 «Advertising measurement» — начало абзаца о вебе: «where we ask first — in Europe, and wherever we
     cannot tell where you are (see 12) — …; elsewhere, it runs from your first visit … While it runs, …».
     Остальная часть абзаца прежняя.
  2. §03, две строки таблицы:
     - измерение — «Where we ask first (see 12): your consent … Elsewhere: legitimate interests …»;
     - запись выбора — «…; for a choice to switch ad measurement off, legitimate interests …».
  3. §05, запись «Meta Platforms»: «… — where we ask first (see 12), only with your consent; elsewhere, unless you
     switch ad measurement off.»
  4. §07 «Ad measurement in the web app» — все четыре замены: срок выбора по региону, «While ad measurement is on»,
     дважды «switch ad measurement off».
  5. §08: абзац «In the web app you can switch ad measurement off at any time…», вместе с GPC.
  6. §12: первый абзац «Ad measurement (Meta)» стал двумя — «We ask first in Europe. …» и «While ad measurement is
     on:». Список под ним прежний, кроме пункта 7.
  7. §12, пункт списка: «…, with your choice if you made one, when you sign in or pay.»
  8. §12, последний абзац: срок выбора по региону, «…or that we respect your choice», «Switching ad measurement
     off …».
- **Дата:** «Last updated 15 December 2026». Опубликовано в тот же день, что и `AURAT-0273-008`, поэтому дата не
  изменилась — так и должно быть.
- **Якоря** `#s01` … `#s13` — те же 13.
- **Ссылки:** 51 → 56. Добавились пять ссылок `#s12` — это новые «(see 12)», оформленные ссылками, как «(see 05)» в
  `AURAT-0273-008`. Ни одна ссылка не пропала.
- **Terms** не тронуты: sha256 `afb2725229995822…` совпадает со снимком после `AURAT-0273-008`.

## Итог

- Текст Privacy под W2 опубликован. Зависимость выкатки веба (фаза 1) от публикации снята.
- Остальные условия выкатки — ревью кода манором и слово владельца на merge.
- Текст описывает и фазу 2: серверные события для «по умолчанию». В фазе 1 веб делает меньше описанного — это
  допустимо (`002`).

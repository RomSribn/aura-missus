# AURAT-0273-008 — Terms и Privacy опубликованы, сверка манора

Date: 2026-12-15 · Манор `manor-1d`. Владелец: «опубликовал, проверь».

## Сверка

Страницы сняты после публикации и сравнены по тексту со снимками утра того же дня (до публикации), по промптам `007`.

- Сайт: `/`, `/terms/`, `/privacy/`, `/delete-account/` — 200; `www.` — 301.
- **Terms** — изменились ровно три места, слово в слово:
  1. «Last updated»: 13 December 2026 → 15 December 2026.
  2. §06: абзац «**Free trial.** If you have not had a paid session or a free trial before, …» — между абзацем
     «Paid sessions are private conversations…» и «Moon levels.». Начало жирное (`<strong>`), как у соседних абзацев.
  3. §07 «Booked sessions.»: после «…and we will credit or refund it.» — «A free trial costs nothing, so there is
     nothing to refund for it; paid minutes added to a trial are an extension like any other.»
- **Privacy** — изменились ровно восемь мест, слово в слово: дата и пункты 2–7 промпта.
  - 15 December 2026.
  - §02: вопрос брони и ответы квиза; отпечаток номера помнит пробу.
  - §03: строка «Showing your name…» с датой рождения, возрастом, знаком, вопросом и ответами квиза — основание
    «Performance of a contract». Строка one-time offers — «(the free trial, …)».
  - §04 (пункт 7): фраза о квизе, «(see 05)» — ссылкой на `#s05`.
  - §05: «When you book a session, they also see your date of birth… They do not see your email address.»
  - §07: блок «Booking question and quiz answers» — сразу после «Conversations and files», перед «Chat settings and
    consent».
- Якоря: Terms `#s01` … `#s15` (15), Privacy `#s01` … `#s13` (13) — как утром.
- Ссылки: Terms 23 и Privacy 26 — те же, ни одна не добавлена и не пропала.

## Итог

Юрпроверка пробы и данных квиза закрыта:
- условия пробы — в Terms;
- что видит советник (дата рождения, возраст, знак, вопрос брони, ответы квиза), хранение и проба в отпечатке
  номера — в Privacy.

Зависимость выкатки на прод `AURAT-0274` / `0275` / `0276` / `0277` / `0238` от юрпроверки снята.
Пробел «согласие для вопроса брони» — в бэклоге (`007`).

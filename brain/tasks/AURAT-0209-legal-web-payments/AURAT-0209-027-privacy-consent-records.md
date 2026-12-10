# AURAT-0209-027 — Privacy: записи подтверждений перед бронью и оплатой (текст `018`, не попавший в `021`)

Дата: 2026-12-09. Манор `manor-1d`. Пробел нашёлся при сборке Android 1.3.0 (`AURAT-0229`): скилл `aura-release`
требует, чтобы Privacy описывала обработку до того, как пользователи получат сборку.

## Что случилось

- `018` от 2026-11-18, владелец ответил «Да, обе правки»: фраза в §02 «Payments, balance and sessions» и строка
  §03 о записи того, что человек подтвердил.
- В итоговые промпты `021` эти правки не попали. На живой странице, снятой 2026-12-09, их нет: §02 называет только
  запись согласия на чат, §03 — записи согласия на чат и выбора cookie.
- Записи при этом уже пишутся. `CARD_TERMS` — при оплате на вебе с 2026-12-09 (`025`). С Android 1.3.0 добавятся
  BOOKING, NOW и EXTENSION из приложения (`AURAT-0216`).

## Когда публиковать

Сейчас — до выкатки Android 1.3.0 в production. Текст одобрен ещё в `018`, от пикселя он не зависит.

**Как отправлять** — как `021` и `026`: один промпт в Claude Design, копировать только текст внутри блока. После
публикации манор снимет страницу и сверит её с промптом.

## Промпт

```text
Update the Privacy Policy page (https://aura-app.cc/privacy/).

Change ONLY what is listed below, using the new text word for word. Do not reword, reorder, shorten or restyle anything else: keep the layout, the headings and their numbers, the anchors (#s01 … #s13), the table in section 03 and every existing link.

1. Header: set "Last updated" to the date you publish this change, in the site's format (for example "10 December 2026").

2. Section 02 "What we collect", subsection "Payments, balance and sessions", third paragraph: right after the sentence "We keep your balance and your session history: when a session was booked, how long it was, what it cost, and any refund or dispute." insert this sentence:

When you book, start or extend a session, or pay in the web app, we also keep a record of what you confirmed: which version of the text, in which language, and when.

3. Section 03, the table: right after the row "Processing credit purchases, sessions and refunds, and keeping accounting records", add one row:

Purpose: Keeping a record of what you confirmed when you book or pay, to show it if there is a dispute
Legal basis: Legitimate interests

Do not change anything else. After publishing, the page must still have sections 01–13 with anchors #s01 … #s13.
```

## Без изменений (как в `018`)

- §07: записи подпадают под «Purchases, balance and sessions» — не меньше семи лет, после удаления аккаунта без
  имени и телефона.
- `/delete-account/`: их покрывает «records of purchases, balance and paid sessions».

## Опубликовано 2026-12-10 — сверка манора

Владелец: «опубликовал, проверь».

- **Сайт целиком отдавал 404 сразу после публикации.** На всех адресах `aura-app.cc` (главная, `/privacy/`,
  `/terms/`, `/delete-account/`, `www.`) была Netlify-страница «Page not found». Владельцу предложен откат деплоя в
  Netlify. Через несколько минут, на «проверь еще раз», все пять адресов отвечали 200.
- **Сверка.** Манор снял страницу headless Chrome (`--dump-dom`) и сравнил текст со снимком того же утра, до
  публикации.
  - Изменились ровно три места, все слово в слово по промпту:
    1. «Last updated»: 9 December 2026 → 10 December 2026.
    2. §02 «Payments, balance and sessions»: после «…and any refund or dispute.» стоит «When you book, start or
       extend a session, or pay in the web app, we also keep a record of what you confirmed: which version of the
       text, in which language, and when.»
    3. §03: сразу после строки «Processing credit purchases, sessions and refunds, and keeping accounting records»
       идёт строка «Keeping a record of what you confirmed when you book or pay, to show it if there is a dispute» —
       «Legitimate interests».
  - Якоря `#s01` … `#s13` на месте, по одному. Ссылки на странице те же, что утром.
  - `/terms/` и главная не изменились против снимков 2026-12-09.
- **Итог.** Обработка, которую ведут 1.3.0 (уже в production), веб (`CARD_TERMS`) и 1.4.0, описана. Зависимость
  `AURAT-0233` («Privacy до production») снята.

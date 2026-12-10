# AURAT-0239-015 — Approved

Date: 2026-12-10
Status: **done**

- Манор проверил web-dev `959b490` (Android UA, en / hu / de): 390 — бейдж во всю ширину карточки, по центру,
  «×» ничего не перекрывает; 761 / 1024 / 1280 — в ряд, бейдж 208px; без обрезки и горизонтального скролла;
  href с `utm_campaign=home`; `/booked` в колонке 520 — кнопка под текстом во всю ширину, текст в две строки.
- Владелец: «Да, принято + release» (AskUserQuestion в этой сессии слота).

## Итог

- aura-web develop `959b490`: `features/get-app` — карточка с кнопкой Google Play лендинга на `/booked` и на
  Home (с «×»), только Android; ссылка `cc.silvermind.aura` с `referrer`
  `utm_source=web&utm_medium=web2app&utm_campaign=<booked|home>`; раскладка по ширине карточки
  (`@container`, 600px); 24 языка. `isAndroid()` в `shared`.
- Брейн: `AURAF-0020-055` (UI ✓).

## Не сделано / дальше

- Прод (main) — только по отдельному «да» владельца.
- На реальном Android (Chrome, встроенные браузеры Instagram / Facebook) переход в Play не проверен — проверка
  была в headless Chrome с эмуляцией UA.
- Установки с веба в Play Console появятся с задержкой (Acquisition → по `utm_campaign`).

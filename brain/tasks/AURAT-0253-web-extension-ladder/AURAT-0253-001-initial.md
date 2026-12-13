# AURAT-0253-001 — Initial

Date: 2026-12-13
Slot: aura-web-manor slave-4, ветка `feature/AURAT-0253-web-extension-ladder` (от develop `b53851a`, brain `2213c52`).
ID выдан манором 2026-12-12 (aura-app-manor/active-work.md, «AURAT-0250…0253»). Пара приложения — `AURAT-0252`.

## Слова владельца (манору, дословно)

«давай теперь запускай часть про продление сессий, я не видел еще фронтовой реализации, дизайн у тебя в артефактах есть»

## Бриф манора

- Спека общая для app и web: `AURAT-0249-004-spec.md`, одобрена (`005`). Политика `AURAD-0027`; сервер и контракт —
  `AURAT-0248` §4 (`GET /v1/sessions/:sessionId/extension-pricing`, `extensionDiscount`, `extensionLadderPct`).
- Дизайн — холст https://claude.ai/artifact/5z9ix1UWAYyQv8XjQCKiJb, версия `1797105057-7e24`: экран 9
  (`ExtNudge`, строка в баннере), экран 10 (`ExtSheet`, чипы и лента), правила — заметка `r2`. Экран 11 (пуш) — только app.
  Шире 760 px шторка — диалог по центру с тем же фоном.
- Уже в develop (сверить, не переделывать): цена продления из `extension-pricing`, `expectedCostMinor`
  (`AURAT-0251`, `AURAT-0261`), 409 `session_price_changed` перечитывает цену.
- Осталось по спеке: 002 — строка в баннере; 003 — чипы и лента в шторке; 005 — строки на 24 языках.
- bff-dev: обе даты запуска заданы — проверка там. Прод: Луна включена 2026-12-13, лестница выключена —
  без ленты (`null`) шторка как сейчас.
- Порядок: wts-start → сверка → манору → код → гейт (lint, typecheck, vitest, prettier на изменённых) → манору.
  Коммит и мёрж — только по слову владельца через манора.

## Уточнение манора (2026-12-13, до кода)

Ставка за минуту в шторке — одна на оба клиента: `discountedMinor(priceMinorPerMinute, (discount?.pct ?? 0) +
(extensionDiscount?.pct ?? 0))`, без обеих скидок — без зачёркивания (`extensionDiscount.pct` — то, что лестница
добавила после потолка, сумма — итог). Деньги блока и `expectedCostMinor` — только `costMinor`. Случай «только
лестница» (`discount = null`, `extensionDiscount` есть) — проверить и покрыть тестом. Английский ключей общий с app.

# AURAT-0225-012 — execute: PriceTag без пропа, /match

Дата: 2026-11-30, slave-3. Не закоммичено, застейджено.

## Изменения (относительно develop 5fde55d, 6 файлов, +24 / −5)

- `shared/ui/price-tag/price-tag.module.css` — в `.root` `flex-wrap: wrap`, `gap: 0 6px` (row-gap 0):
  зачёркнутая и новая цена встают в две строки, когда одной мало; «цена + /мин» не разрываются.
  `.end:not(.stack) { justify-content: flex-end }` — при `align="end"` перенесённая цена справа.
  Класс `.wrap` удалён.
- `shared/ui/price-tag/price-tag.tsx` — пропа `wrap` нет; JSDoc компонента: «under it where one line
  is too narrow».
- `entities/advisor/ui/advisor-tile.tsx`, `shared/ui/__tests__/atoms.test.tsx` — вернулись к develop
  (`wrap` у плитки и два теста на класс убраны).
- `entities/advisor/ui/advisor-tile.module.css`, `advisor-row.module.css` — как в `008`.
- `pages/match/ui/match-card.module.css` — нижняя строка столбиком (цена, под ней кнопка на всю ширину)
  до 1180 px (было до 760).
- `pages/match/ui/match-card.tsx` — `Button … wrap` у «Book session».

## Проверки

- prettier ✓, lint + steiger ✓, typecheck ✓, vitest 131 файл / 2301 тест ✓ (−2 теста пропа), build ✓.
- Отрисовка с настоящими шрифтами и настоящим CSS `PriceTag` (HEAD против рабочей копии):
  - `stack` (AdvisorRow `sm end`, match `md`): 48 / 48 — размеры не изменились;
  - `align="end"` с переносом (`session-detail` 252 px, `advisor-rail` 279 px): 19 / 19 — обе части
    у правого края;
  - `/match` 761–1300 px (en, de, fr, hu, bg) — ничего не вылезает; от 1181 ряд;
  - страница советника, карточка «Цена» на телефоне: было — вылезает в 55 из 72 случаев
    (375 px: 16 языков, da +32), стало — две строки, ничего не вылезает.

## Открыто — решение владельца

Перенос по умолчанию меняет вид там, где цена стоит в ряду с соседом и вылеза не было
(см. `011`): `advisor-rail` (pt при 12 отзывах, da / lt от 123, it / ro / sv от 1234) и `session-detail`
на телефоне 320 px (17 языков) — цена на две строки, справа. Принять или дать соседу уступать первым.

## Живая проверка в маноре после мёржа

- `/advisors`, Home: 375×667, 390, 760, 900, 1180, 1440; da, de, fi, hu; сетка и список;
  `scrollWidth` = ширина окна; таб-бар целиком; бейдж под именем — слева.
- `/match`: 761, 900, 1000, 1180, 1181 — hu, fr, bg, en.
- Страница советника на телефоне: карточка «Цена» (da, hu), нижняя панель.
- `/chats` от 1181 (pt, da, lt), детали сессии в шторке на 320 px (bg, hu), панель 380 / 480.
- Шторка Book: итог, карточки длительности, строка рейтинга.

# AURAT-0225-007 — execute

2026-11-30, slave-3. Не закоммичено — ждёт ревью владельца в IDE.

## Файлы (master)

- `src/entities/advisor/ui/advisor-tile.module.css`
  - subgrid-ветка: `.root { grid-template-columns: minmax(0, 1fr) }`, `.root > * { min-width: 0 }` —
    колонка плитки равна ширине ячейки, а не самому широкому содержимому (корень бага).
  - `.titleRow`: `flex-wrap: wrap`, `gap: 4px 8px` — бейдж уходит под имя, когда рядом не
    помещается (решение владельца, 006); `.link`: `flex: 0 1 auto; min-width: 0` — имя
    обрезается многоточием, только если не помещается в строку само; бейдж не сжимается.
  - `.meta`: `overflow-wrap: anywhere` — роль из одного длинного слова переносится.
- `src/entities/advisor/ui/advisor-tile.tsx` — `PriceTag … wrap`.
- `src/shared/ui/price-tag/price-tag.tsx` + `.module.css` — опциональный проп `wrap`
  (`flex-wrap: wrap`): зачёркнутая и новая цена встают в две строки, если в одну не помещаются;
  «цена + /мин» не разрываются. По умолчанию выключен — другие места не меняются.
- `src/entities/advisor/ui/advisor-row.module.css` — `.link`, `.tagline`: `overflow-wrap: anywhere`.
- `src/shared/ui/__tests__/atoms.test.tsx` — 2 теста на `PriceTag wrap`.

## Проверки (слот)

- `npm ci` — в слоте лежали старые `node_modules` (contracts 0.24 вместо 0.35, без
  `@stripe/stripe-js`): из-за этого lint/typecheck/тесты были красными до правки. После `ci`:
- lint (eslint + steiger) ✓, typecheck ✓, `npm test` 131 файл / 2303 теста ✓, build ✓.
- Статическая копия правил плитки в headless Chrome, iframe 375 px, hu-строки:
  `scrollWidth` 557 → 375; скриншоты `AURAT-0225-repro-{before,after}-375-hu.png`
  (копия упрощена: «/perc» в ней отдельный текст — в настоящем `PriceTag` он внутри цены).

## Открыто

- Живая проверка в маноре после мёржа: `/advisors` и Home, 375×667 (da, de, fi, hu), 390, 760,
  900, 1180, 1440; сетка и список; `document.documentElement.scrollWidth` = ширина окна;
  таб-бар целиком; «Chat free» одной линии на одном уровне.

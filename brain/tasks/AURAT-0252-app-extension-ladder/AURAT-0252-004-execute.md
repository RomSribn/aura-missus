# AURAT-0252-004 — Execute, часть 1: баннер, шторка, строки (002, 003, 005)

Date: 2026-12-13. Слот slave-1, ветка `feature/AURAT-0252-extension-ladder`. Код **не закоммичен**, всё в индексе
(`git add -A`). Уведомление (спека 004) ждёт решения владельца по п. 3 сверки (`003`).

## Сделано

- **Модель** (`features/paid-session/model/use-paid-session.ts`, `types.ts`):
  - база скидки продления — только из `discount` ответа (`baseDiscountOf`). Скидка одной лестницы больше не
    читается как плоский кредит старых сборок — ошибка `0250`, п. 1 сверки;
  - ставка за минуту = `discountedMinor(priceMinorPerMinute, (discount?.pct ?? 0) + (extensionDiscount?.pct ?? 0))` —
    уточнение спеки `004` (решение манора, `003`); деньги — только `costMinor`;
  - `picker.extension` (`{ ordinal, pct }`), `picker.ladder` (`{ steps, current }`, после последней ступени —
    последняя);
  - `offer` для баннера: самый короткий блок, цена, зачёркнутая `subtotalMinor`, лестница, Луна / кампания. Нет,
    если: не `nearEnd`, нет цены, идёт оплата (`submitting`), `notBookable`;
  - при входе в `nearEnd` цена перечитывается один раз; прежняя стоит до ответа, так что «Extend +N min» в шапке
    не мигает. Перечитывание при открытии шторки и после `extend` — как было.
- **Lib** `lib/extension-ladder.ts`: `pricedBlockOf` (выбранный, иначе самый короткий), `extensionStepOf`,
  `extensionLadderOf`.
- **Баннер** (`SessionBanner`): строка под полосой — «Next 10 min — $17.91», зачёркнутая $19.90 (`StruckPrice`,
  `strikeOnDark`), источник «Extension 3 −5% · Waxing Crescent −5%» (или строка кампании — `discountLineOf`), кнопка
  «Extend» (`Button primary sm` = `accentStrong` / белый) → `openExtend` (самый короткий блок). Строка — сосед
  нажимаемого счётчика, не внутри (читалка видит кнопку). Разделитель и плитка часов — новый токен
  `theme.onPlum.veil` (белый 12%). Без `offer` баннер прежний.
- **Шторка** (`SessionBlockSheet`): чипы в ряд — Луна (`MoonChip`) / строка кампании + «+ Extension 3 −5%»
  (`accentSoft` / `accentInk`); лента «Each extension in this session costs less» по `extensionLadderPct`: пройденные —
  `accentSoft` / `accentInk`, текущая — `accentStrong` / белый, будущие — `card` + `line` / `ink2`. Подписи ячеек —
  `shared:offer.pctOff` (у каждого языка свой пробел перед %); для читалки лента скрыта (то же говорит чип). Без
  ленты и лестницы шторка прежняя.
- **Shared:** `StruckPrice` (бывший внутренний `Struck` из `PriceTag`) экспортирован — зачёркнутая цена в баннере.
- **Экран:** `ChatThreadScreen` передаёт баннеру `offer` и `onExtend`.

## Строки (005)

`paid-session`, 24 языка: `banner.nextBlock_*` (`@sensitive payment`, `@max 28`), `banner.extensionStep`
(`@sensitive payment`, `@max 22`, JSDoc: `{{n}}` — номер, не длительность и не порядковое слово), `banner.extendCta`
(`@max 12`), `sheet.extensionChip` (`@sensitive payment`), `sheet.ladderTitle` (`@max 48`). Номер — «Nr. 3», «n° 3»,
«č. 3», «№ 3», «nr 3», в hu — «3. hosszabbítás». Глагол / существительное «продление» — по глоссарию (`extend`).
`ladderTitle` в части языков без «в этой сессии» — иначе не влезает в 48. Глоссарий: 0 запрещённых форм (советы
`check` — ложные: «нет слова session / price»). Нужна проверка носителем: `nextBlock`, `extensionStep`,
`extensionChip` (`@sensitive payment`).

## Тесты

- Хук: Луна + лестница (чипы, ячейка, ставка $1.79, деньги из ответа); только лестница (без чипа базы, ставка
  $1.95); 9-е продление — последняя ячейка; потолок — чип с `pct` ответа (кампания 30 + 20, ставка $0.99); лестница
  выключена — ленты нет; `offer` только в `nearEnd` и цена перечитана; нет `offer` без цены и при `notBookable`;
  простая цена; после `extend` — `expectedCostMinor`, перечитывание, номер растёт.
- Баннер: варианты «база + лестница», «только лестница», «только база», «кампания», «без скидок», «без offer»;
  «Extend» → `onExtend`, счётчик не нажат, кнопки нет внутри доступной группы счётчика; разделитель и плитка — один токен.
- Шторка: чипы и лента, цвета ячеек, 9-е — последняя, без ленты — как было; `white-on-fill` для текущей ячейки.
- Lib: `pricedBlockOf`, `extensionStepOf`, `extensionLadderOf`.

## Гейт (в слоте)

`npm run lint` (`--max-warnings 0`) — чисто; `npx tsc --noEmit` — чисто; `jest --no-watchman` — **309 наборов,
3953 теста, зелёные**; prettier — только на изменённых файлах.

## Осталось

- Уведомление «осталось 2 минуты» (спека 004) — после ответа владельца по п. 3.
- Проверка манора на эмуляторе (bff-dev — лестница включена): последние 2 минуты сессии → строка в баннере,
  «Extend» → шторка с чипами и лентой; ×2 и псевдоязык — строка баннера в две строки баннер не ломает; прод-поведение
  (`extensionLadderPct = null`) — баннер и шторка без ленты.

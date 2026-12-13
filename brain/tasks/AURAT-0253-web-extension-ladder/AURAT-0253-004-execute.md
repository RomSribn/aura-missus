# AURAT-0253-004 — Сделано в slave-4 (не закоммичено)

Date: 2026-12-13
Ветка `feature/AURAT-0253-web-extension-ladder` от develop `b53851a`. Коммит и мёрж — по слову владельца через манора.

## Код

- `features/extend-session/lib/ladder.ts` — `extensionDiscountOf`, `extensionRateOfferMinor` (правило манора:
  `discountedMinor(priceMinorPerMinute, base + ladder)`, без скидок — `null`), `extensionLadderOf` (ступени с сервера,
  текущая по `ordinal`, после последней — последняя; `null` при выключенной лестнице или `extensionDiscount = null`).
- `lib/nudge.ts` — строка баннера: самый короткий блок, `subtotalMinor` / `costMinor`, шаг лестницы, база (Луна или
  кампания по имени; безымянная — только зачёркнутая цена); `null` без цены или без блоков.
- `model/use-extension-nudge.ts` — при `nearEnd` перечитывает `extension-pricing` (`refetchOnMountOrArgChange`); нет
  строки при ошибке (404 / 409 / 5xx), без блоков, пока идёт `extend` (`fixedCacheKey` `EXTEND_MUTATION_KEY` —
  общий с шторкой).
- `ui/extension-nudge.tsx` — «Next {{count}} min — <price/>» (`<Trans>` + `PriceTag tone="onPlum"`), строка источника
  «Extension 3 −5% · Waxing Crescent −5%», кнопка «Extend» → нынешняя шторка (выбран самый короткий блок).
- `ui/session-block-sheet.tsx` — чип «+ Extension {{n}} −{{pct}}%» рядом с чипом базы; лента `<ol>` с подписью,
  текущая `aria-current="step"`; ставка в подзаголовке — `extensionRateOfferMinor`.
- `api/extend-api.ts` — успешный `extend` сбрасывает `Session/<id>`: цена перечитывается (номер вырос).
- `entities/session/ui/session-banner.tsx` — карточка `div`, ссылка — ряд с часами, слот `offer` под ним, полоса
  времени внизу; `widgets/chat-thread` собирает `ExtensionNudge`.
- `shared`: `PriceTag tone="onPlum"` (белые цифры, зачёркнутая `--on-plum-struck`); токены `--on-plum-rule`
  (= `--on-plum-tile`, белый 12%) и `--on-plum-struck` (= `--on-plum-3`).
- Строки: `extend-session` → `banner.{nextBlock, extensionStep, campaign, extendCta}`, `sheet.{ladderTitle,
  extensionChip, ladderStep}` — en + 23 языка; номер продления — «Nr. 3», «č. 3», «n° 3», не порядковое.

## Отличия от холста

- Строка предложения стоит над полосой времени (полоса на вебе — нижний край карточки), разделитель — над строкой.
- Цена в строке белая (на холсте розовая `#F4C7CF`): на plum только белый / gold / onPlumTeal (спека).
- Ячейки ленты — «−5%» (на холсте «−5»): с процентом понятнее и для скринридера.
- `banner.campaign` — новый ключ («Winter sale −20%»), в спеке «или имя кампании» без ключа.

## Тесты

- `lib/__tests__/ladder.test.ts`, `nudge.test.ts` — ставка (Луна + лестница, только лестница, только база, ничего),
  ступени (3-е, свои ступени сервера, 9-е+, выкл., потолок), строка (варианты базы, без блоков).
- `app/__tests__/extension-ladder.test.tsx` (16) — баннер: строка с ценой и источником, кнопка не внутри ссылки,
  «Extend» открывает шторку на 10 мин; нет строки до последних 2 минут, при 404 / 409 / 500 / без блоков; база одна
  (как на проде), лестница одна, без скидок; пока идёт `extend` строки нет, `expectedCostMinor` = 1791, после —
  цена перечитана. Шторка: чипы, 8 ступеней, текущая, ставка $1.79 и зачёркнутая $1.99; 11-е — последняя; только
  лестница — $1.93; потолок — чип −20%; лестница выкл. / ничего не добавила — без ленты и чипа.
- `shared/config/__tests__/contrast.test.ts` — `on-plum-struck` и белый на plum / plum-2.
- `live-session.test.tsx` — live-region «Less than 2 minutes…» теперь в карточке, а не в ссылке (тест ищет там).

## Гейт

`npm run lint` (eslint + steiger) ✔, `npm run typecheck` ✔, `npm test` — 160 файлов, 2712 тестов ✔,
prettier на изменённых ✔. 39 файлов, +556 / −31 (без новых файлов в счёте).

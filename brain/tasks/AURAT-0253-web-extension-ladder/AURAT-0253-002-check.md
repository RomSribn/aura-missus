# AURAT-0253-002 — Сверка спеки 004 с кодом (develop `b53851a`)

Date: 2026-12-13

## Уже есть (не переделываю)

| Спека | Код | Итог |
|---|---|---|
| 001 цена из `extension-pricing` | `extend-api.getExtensionPricing` (`SessionPricing.parse`), `blocksFromPricing` — `subtotalMinor` / `costMinor` блока; старый сервер (404) — по ставке сессии | ✓ |
| 001 `expectedCostMinor` = `costMinor` выбранного | `shownCostMinor()` в `use-extend-session`; после карты — `cardExpected` | ✓ |
| 001 409 `session_price_changed` → перечитать | `invalidatesTags: Session/<id>` + ошибка `priceChanged` («The price has just changed…») | ✓ |
| 003 чип базы | `DiscountChip` в подзаголовке шторки: `MoonChip` (фаза) / `OffChip` кампании | ✓ |
| 003 зачёркнутая + итог в карточке блока | `PriceTag` (`ink-struck` / `accent-ink`) | ✓ |
| 003 кнопка «Pay {{amount}} & extend» | `confirm` с `costMinor` выбранного | ✓ |
| 003 диалог по центру шире 760 px, фон `paper` | общий `Sheet` (`background: var(--paper)`) | ✓ |
| контракт | `@aura/contracts` v0.41.0 — `extensionDiscount`, `extensionLadderPct` уже в схеме | ✓ |

## Пробелы — делаю

1. **Ставка за минуту** — сейчас `discountedMinor(rate, discount.pct)`, только база: с лестницей неверна, а при
   «только лестница» (`discount = null`, `creditMinor > 0`) `discountFromPricing` даёт `null` → ставка без скидки.
   Делаю по правилу манора: `discountedMinor(priceMinorPerMinute, (discount?.pct ?? 0) + (extensionDiscount?.pct ?? 0))`,
   без обеих — без зачёркивания. Тест на «только лестница».
2. **Цена после успешного продления не перечитывается**: `extend` при успехе не сбрасывает тег, а баннер держит
   кэш (`useExtensionPriceAtHand`) — номер продления остался бы старым. Сброс `Session/<id>` и при успехе; плюс
   строка в баннере перечитывает цену при входе в `nearEnd` (монтируется с `refetchOnMountOrArgChange`).
3. **003 чип «+ Extension {{n}} −{{pct}}%»** (`accent-soft` / `accent-ink`) рядом с чипом базы; `pct` — из ответа
   (на потолке может быть меньше ступени).
4. **003 лента ступеней** из `extensionLadderPct`, подпись «Each extension in this session costs less»: пройденные —
   `accent-soft`, текущая (`extensionDiscount.ordinal`, больше длины — последняя) — `accent-strong` с белым, будущие —
   `card` + `line`. Нет ленты, если `extensionLadderPct` или `extensionDiscount` — `null` → на проде шторка как сейчас.
   a11y: список с подписью, текущая — `aria-current="step"`.
5. **002 строка в баннере** — новая (`ExtensionNudge` в `features/extend-session/ui` + `model/use-extension-nudge.ts`).
   При `nearEnd`: «Next {{count}} min — цена» (самый короткий блок, `PriceTag` с зачёркнутой), строка источника
   «Extension {{n}} −{{pct}}% · Waxing Crescent −5%» (или кампания), справа «Extend» (`accent-strong`, белый) →
   нынешняя шторка (она и так выбирает самый короткий доступный блок). Строки нет: цены нет / ошибка (404, 409),
   идёт отправка продления.
6. **005 строки** — в namespace `extend-session`, 24 языка, `@sensitive` на цене и скидке; английский — как у app.

## Отличия от спеки / вопросы

- **Баннер — целиком `<Link>`** на сессию. Кнопку внутрь ссылки нельзя (вложенный интерактив, a11y). Меняю разметку:
  карточка — `div`, ссылка — верхняя часть (ряд + полоса), строка предложения — отдельно под ней с разделителем.
  `entities/session` не импортирует фичу: `SessionBanner` получает слот (`offer?: ReactNode`), собирает
  `widgets/chat-thread`. Вид для пользователя — как на экране 9.
- **Разделитель белый 12%** — на вебе токен уже есть (`--on-plum-tile`, им покрашена плитка часов): завожу алиас
  `--on-plum-rule: var(--on-plum-tile)`, литералов нет. В app это делает `AURAT-0252`.
- **Цена в строке баннера** — только через `PriceTag` (правило 7), поэтому `banner.nextBlock` — через `<Trans>`:
  «Next {{count}} min — <price/>», порядок слов остаётся за переводом. Для plum нужен вариант `PriceTag`
  `tone="onPlum"`: цена белая, зачёркнутая — `--on-plum-3` (на холсте цена розовая `#F4C7CF` — по спеке на plum
  только белый / `gold` / `onPlumTeal`, беру белый).
- **Прод (лестница выкл., Луна вкл.)**: шторка — как сейчас (кроме ставки за минуту — она уже сейчас не учитывает
  только лестницу, при Луне не меняется). **Строка в баннере** по спеке от лестницы не зависит — на проде она
  появится с ценой и Луной («Next 10 min — $18.90 $19.90 / Waxing Crescent −5%»), без скидок — только цена.
  Подтвердите, что так и надо (иначе — показывать строку только при `extensionDiscount`).
- «Идёт оплата продления» — `extendSession` получает `fixedCacheKey`, баннер видит `isLoading` той же мутации.
- Пуш (экран 11) — не веб.

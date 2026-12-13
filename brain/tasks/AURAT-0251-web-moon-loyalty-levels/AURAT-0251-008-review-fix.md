# AURAT-0251-008 — Ревью манора (review-slave) и переход на v0.41.0

Дата: 2026-12-13. Ревью кода — манор (сессия manor-1d, скилл review-slave) по staged diff из `007`; владелец: «Да, все»
— правки и переход на `v0.41.0` одним проходом. Тег `v0.41.0` вышел до мёржа (`b6f01ae`), поэтому переход сделан в
этой задаче, как договорились. Всё в индексе, ничего не закоммичено.

## Контракты

`@aura/contracts` `v0.40.0` → `v0.41.0` (lock → `b6f01ae`). При коммите — отдельным коммитом (правило 6), до кода.

## Замечания ревью → что сделано

1. **Одна скидка вместо четырёх форм.** `PriceDiscount` теперь размеченный тип
   `{ kind: 'offer', pct } | { kind: 'campaign', pct, label } | { kind: 'moon', pct, level }` (`shared/lib/format.ts`),
   рядом `biggestDiscount` (правило BFF: бо́льшая, ничья → кампания → Луна → оффер) и `offerDiscount`.
   `MoonDiscount`, `CampaignDiscount`, `ExtendDiscount`, `campaignDiscountFromPricing`, `moonDiscountFromPricing`,
   `discountOf` удалены. `entities/session/lib/offer.ts` → `discountFromPricing(pricing, offerPct)`.
   `useSessionPricing`, `useBookingOffer`, `BookSessionView` и продление несут одно поле `discount`; `OffChip`
   принимает `discount`; форма, итог (`DiscountName` с ранними return), билет, «Biggest saving» — по `discount.kind`.
   `usePriceDiscount(priced)` — один аргумент (правило каталога: кампания — живая из `app-config`, гаснет по
   `endsAt`; цена прайса — оффер или Луна). **Отступление:** ставка в шапке шторки брони теперь берёт ровно
   `booking.discount` — скидку прайса, а не правило каталога: ставка и итог совпадают по построению (`AURAT-0151-006`,
   L2), без второго источника.
2. **Правило 10 в шторке продления** — `sheetStatus()` с ранними return. Цена брони советника ждётся только на
   запасном пути (`extension-pricing` ответила 404/409); `unavailable` — нет сессии или нет блоков. Заодно (тронутый
   код): `useBookingOffer` (`personalOfferPct`), «когда» в `BookingTotal` (`When`), статус детали сессии
   (`detailStatus`) — без вложенных тернарников.
3. **Условие строки после оффера** — `widgets/session-detail/lib/first-moon.ts` (`firstMoonAfter`), `it.each`: завершённая
   оффер-сессия — да; отменённая с полным возвратом — нет; сессия Луны / кампании — нет; оффер в кошельке активен —
   нет; кошелёк не прочитан — нет; Луна уже есть — нет; `discountKind` `first_session` / `loyalty` / `null` / без поля.
4. `toExtendBlocks` / `toExtensionBlocks` → `blocksAtSessionRate` / `blocksFromPricing`.
5. `pricedBlocks`: булево — `noExtensionPricing`, объект — `atSessionRate`.
6. `useMoonLevelUp`: чтение `localStorage` и `levelUpOf` — в эффекте с `[loyalty, busy, dispatch]`, подавление
   `exhaustive-deps` убрано.
7. Ряд из 8 лун — `role="img"` с переведённой подписью «3 of 8 — Waxing Crescent» (`card.steps`, `card.stepsNone`).
8. **FSD, отступление от спеки 005 (записываю):** `MoonPhase` и `MOON_LIT` — в `shared` (`shared/ui/moon-phase`,
   `shared/config/moon.ts`), и Луна в `OffChip` (`PriceDiscount.kind === 'moon'`): чип каталога рисуют
   `entities/advisor` (ряд и плитка), а сущность не импортирует другую сущность (`entities/moon`).
9. Тест `useMoonLevelUp`: ждёт закрытия другого диалога, открывает и запоминает, то же `reachedAt` второй раз не
   показывает, подъём по убыванию (`reachedAt: null`) не поздравляет.
10. `levelUpParams` → `lib/level-up.ts` (с тестом).

## Переход на v0.41.0

- **Чья скидка у сессии** — `sessionOfferPct`: `discountKind === 'first_session'` — оффер (процент из цифр сессии),
  другой вид или `null` — не оффер; без поля (сервер старше) — эвристика ≥ 50%. Отсюда «Welcome offer saved» /
  `savedByOffer`, «оффер вернётся» (`offerRestored`), чип оффера в карточке сессии и строка после оффера.
- **«How the moon grows»** — `ladderOf(loyalty)` из `WalletLoyalty.levels` (`LoyaltyLevel`), клиент копии не держит;
  шторка `MoonLadderSheet` (`entities/moon`), диалог `moon-ladder` (`features/moon-ladder`, `LadderDialog`), открытие
  — `useOpenMoonLadder`. Ссылка «How it grows» в карточке `/me` и вторая кнопка поздравления — только когда `levels`
  пришли. Порог — «from $60 in 30 days» (целые доллары), своя фаза отмечена «You» (`aria-current`).
- **«… up to 25%»** — `afterOfferUpTo`, верх лестницы — последний уровень `levels`; без `levels` — прежняя строка.

## Строки

`moon`: `card.steps`, `card.stepsNone`, `card.howItGrows`, `levelUp.ladder`, `ladder.{title,intro,from,you,note}`,
`afterOfferUpTo` — все 24 языка в этом проходе.

Заметки переводчиков: et/fi/hu — подпись ряда фаз сформулирована по-своему («3 8-st», «Vaihe 3/8», «3. fázis
(összesen 8)»), чтобы не склонять число; pt `ladder.you` — «A sua» (своя Луна), а не «Você»; hu `ladder.from` —
«legalább {{amount}}» (без падежа на сумме); pl `ladder.intro` — без рода говорящего.

`shared/lib/discount.ts` не заведён: Steiger держит в `shared/lib` не больше 15 модулей — тип и `biggestDiscount` живут
в `format.ts`, где `PriceDiscount` был и до задачи.

Сверка с приложением (`AURAT-0250`): приложение взяло наши переводы `moon` как есть (глоссарий приложения — версия 5,
фазы и термины Луны). Три ключа оно завело раньше нас и по-своему — `card.howItGrows`, `card.steps`,
`card.stepsNone` (параметр `{{total}}`, «0 of {{total}} — no moon yet»): веб взял его английский и все 23 перевода
этих ключей, чтобы оба клиента говорили одинаково. Ключи только веба — `levelUp.ladder`, `ladder.*`,
`afterOfferUpTo` — переданы приложению.

## Проверки

`npm run lint` (eslint + steiger) — чисто; `npm run typecheck` — 0 ошибок; `npm test` — 155 файлов, 2647 тестов, все
зелёные; `npm run build` — собран; prettier — чисто.

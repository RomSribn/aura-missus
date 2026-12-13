# AURAT-0251-005 — Спека: лунные уровни на вебе

Date: 2026-12-13
Status: approved 2026-12-13 (решения — `006`)
Фича: `AURAF-0025` (approved), шаг 2 «Порядка слотов». Сервер — BFF develop `c6acfaa`, контракты `v0.40.0`.
Холст: https://claude.ai/artifact/5z9ix1UWAYyQv8XjQCKiJb — экраны 1–6.

## Что получит человек

Платящий видит свою Луну: в профиле — фазу, скидку, сколько осталось до следующей, до какого дня она держится и
сколько потрачено за 30 дней; в цене сессии и продления — «Waxing Crescent −5%» с иконкой фазы и зачёркнутой
ценой; при подъёме — одно поздравление; после сессии по офферу −50% — «$4 more lights your first moon». Пушей и
напоминаний на вебе нет (их нет у веба вообще): об убывании говорит строка в профиле за ≤ 3 дня.

## Объём

| # | Item | AURAF-0025 |
|---|---|---|
| 01 | Контракты `v0.37.0` → `v0.40.0` — отдельным коммитом (правило 6) | — |
| 02 | Скидка уровня в брони: чип фазы, зачёркнутые цены блоков, строка итога «Waxing Crescent −5% · you save $1.99» | 001, 005 |
| 03 | Каталог (плитки, строки, профиль советника, рейл, `/match`): цена за минуту со скидкой уровня по правилу BFF | 005 |
| 04 | Профиль `/me`: карточка Луны на plum (фаза, 8 лун-шагов, скидка, «$N more to …», «holds until …», «topped up in the last 30 days», «Spent in the last 30 days») | 006, 009 |
| 05 | Строка об убывании в карточке, пока до `stepDownAt` ≤ 3 дня | 004 (веб: только строка) |
| 06 | «How the moon grows» — шторка: 8 фаз, пороги, проценты, правило убывания | 006 |
| 07 | Поздравление с новой фазой — один раз на `reachedAt` | 007 |
| 08 | «После оффер-сессии» — строка в детали завершённой сессии | 008 |
| 09 | Шторка продления: цены из `extension-pricing`, зачёркнутая цена, чип фазы, ставка со скидкой | 002 |
| 10 | Чужая скидка больше не называется оффером («Welcome offer saved» и пр.) | — (следствие) |
| 11 | 24 языка | — |

Не делаем: лестницу продлений (`AURAT-0253`: чип и лента продления, строка в баннере, `expectedCostMinor` и
409 `session_price_changed`), пуши / напоминания, Terms (их публикует владелец), деск.

## Как устроено (FSD)

- **`entities/wallet`** — `useWallet()` отдаёт ещё `loyalty: WalletLoyalty | null` (как есть с сервера; нет
  поля — `null`, программы нет → ничего не рисуется нигде).
- **`entities/moon`** (новый слайс; данные получает пропсами, кошелёк не импортирует):
  - `lib/` — `phaseOf(level)` (доля освещения 0,07 / 0,17 / 0,30 / 0,50 / 0,66 / 0,80 / 0,92 / 1 — рисунок, не
    деньги), `holdsUntil(stepDownAt)` (день перед), `waning(loyalty, now)` (≤ 3 дня до `stepDownAt`), `gapMinor`
    (`next.thresholdMinor − paid30dMinor`), ключ → имя фазы (неизвестный ключ — без имени, как велят контракты);
  - `ui/` — `MoonPhase` (SVG: диск `--plum`, освещённая часть `--gold`), `MoonChip` («Waxing Crescent −5%»,
    `--gold-light` / `--gold-ink` + иконка фазы), `MoonCard` (профиль), `MoonLadder` (содержимое шторки «How
    the moon grows»);
  - `config/locales` — namespace `moon`: названия фаз и все строки программы.
- **`features/moon-level-up`** — поздравление: `model/use-level-up.ts` сравнивает `reachedAt` с запомненным в
  `localStorage` (ключ без uid и сумм — только ISO-время, правило 5), открывает `Sheet` через dialog host, когда
  другого диалога нет; «Got it» и закрытие — запоминают; «How the moon grows» — открывает шторку лестницы.
  Монтируется в layout `app` для вошедшего.
- **`shared`** — токены `--gold-light: #f4e7d1`, `--gold-ink: #7a5a1e` (как в приложении, `AURAT-0247`),
  строки в `contrast.test.ts` (5,2:1); `PriceDiscount` получает вид: `{ kind: 'offer' | 'campaign' | 'moon',
  pct, label, level? }` — один тип на каталог, бронь и продление.
- **`entities/session/lib/offer.ts`** — `discountFromPricing(pricing)` вместо пары offer/campaign: учит
  `loyalty` (`loyaltyLevel`), неизвестный вид — простая скидка без имени (как сейчас).
- **`entities/season/lib/price-discount.ts`** — `priceDiscount(offer, campaign, moon)` по правилу `priceBlock`:
  большая скидка; ничья — кампания → Луна → оффер. Луна в каталог — из `wallet.loyalty.pct`.
- **`features/extend-session`** — новый эндпоинт `getExtensionPricing(sessionId)` (`SessionPricing.parse`);
  блоки — `costMinor` и `subtotalMinor` сервера. 404 / нет эндпоинта → как сейчас (`minutes × ставка
  сессии`, без скидки): прод BFF старше develop.

## Поверхности

### Бронь (экран 2)
- Ставка в шапке: зачёркнутая и со скидкой (`PriceTag`), рядом `MoonChip`.
- Где сейчас билет оффера (`SeasonTicket`), при скидке уровня — плашка Луны: «Your moon · Waxing Crescent»,
  «Applied», «5% off every session», «You save $1.99 on 20 min» (сумма — `subtotal − cost` выбранного блока с
  сервера).
- Блоки длительности — зачёркнутая цена у каждого (`subtotalMinor` / `costMinor` сервера), как с оффером.
- Итог: «Waxing Crescent −5% · you save $1.99».
- Гость скидки уровня не видит (уровень 0) — ничего не меняется.

### Каталог
- `MoonChip` (маленький, только иконка фазы и «−5%») там, где сейчас коралловый `OffChip`; цена — превью
  `discountedMinor`, как у оффера. Бронь всё равно пересчитывает сервер (правило 7).

### Профиль `/me` → Account (экран 1)
- Под балансом, вместо/рядом с билетом оффера — `MoonCard` на plum:
  - eyebrow «Your moon», имя фазы, «−5%»; «5% off every session and extension, with any advisor.»;
  - 8 лун-шагов, текущая выделена (рисунок; уровни 1–8, без порогов);
  - «$64 topped up in the last 30 days»;
  - «$26 more to First Quarter · −7%» (`next` есть) / на Full Moon — без строки;
  - «Your moon holds until Jan 6» — день перед `stepDownAt`, пока уровень > 0 и `stepDownAt` не `null`;
  - пока до `stepDownAt` ≤ 3 дня — вместо «holds until» строка убывания (экран 7, нижняя часть): eyebrow «Your
    moon is waning», «It's been a while since you asked about your path. On Jan 7 it becomes Young Moon, −3%.»
    (с уровня 1 — «…on Jan 7 your −2% ends.»); даты — `Intl`, местный день;
  - кнопка-ссылка «How it grows» → шторка лестницы.
- Уровень 0 с программой: та же карточка, пустая Луна, «$N more lights your first moon: New Moon −2%».
- Ниже, строкой раздела: «Spent in the last 30 days — $41.20» (`spent30dMinor`).
- Нет `loyalty` — ничего из этого.

### «How the moon grows» (экран 6)
- `Sheet` (модалка на десктопе / шторка на телефоне): вступление, 8 строк (фаза, «from $60 in 30 days», −5%,
  метка «You» у текущей), сноска «Refunded top-ups don't count. Discounts don't add up — you get the biggest
  one you have. Promo codes still work as before.»
- Пороги и проценты — **с сервера** (см. решение 1).

### Поздравление (экран 3)
- Один раз на значение `reachedAt` (не `null`, уровень > 0). Текст варианта «just reached» холста: «Your moon
  is growing», «Waxing Crescent: every session and extension is now 5% off, with any advisor. If you pause, it
  wanes — one phase a week.», Луна, «Got it», «How the moon grows». Вариант «launch day» не делаем: дату запуска
  клиент не знает, а этот текст верен и в день запуска.
- Убывание (`reachedAt = null`) не поздравляется. Запоминается на устройстве: на другом браузере покажется ещё раз
  — принимаем (в приложении так же).

### После оффер-сессии (экран 4)
- В детали завершённой сессии, над Review / Book again: «$4 more lights your first moon: 2% off every session —
  and it grows as you come back, up to 25%.» Условие: сессия была оффером (решение 2), `loyalty.next.key ===
  'new_moon'`; сумма — `next.thresholdMinor − paid30dMinor`; «25%» — не из копии лестницы (решение 1).

### Продление (экран 5)
- Раскладка `session-block-sheet` не меняется. В карточке блока — `PriceTag` с зачёркнутой
  (`subtotalMinor`) и ценой со скидкой (`costMinor`); под подзаголовком — `MoonChip` базы, если
  `discount.kind === 'loyalty'` (кампания — её чип, как в брони); ставка в подзаголовке — со скидкой базы.
- Кнопка «Pay $18.90 & extend», нехватка баланса и сумма карты — от `costMinor` сервера.
- На bff-dev лестница включена: `costMinor` включает и её. Чипа лестницы нет до `AURAT-0253` — экран покажет
  «−5%» у Луны и цену чуть ниже (решение 3).

### Чужая скидка не оффер (п. 10)
- «Welcome offer saved» → «You saved» (деталь сессии, `/booked`); «your welcome offer comes back too» и
  «offer restored» при отмене — только когда сессия была оффером (решение 2). OffChip «−50%» в карточке сессии —
  то же правило.

## Строки (24 языка)

Новый namespace `moon` (≈ 30 ключей: 8 фаз, карточка, убывание, лестница, поздравление, строка после оффера,
чип), правки в `book-session`, `extend-session`, `session-detail`, `booked-page`, `cancel-session` (п. 10).
Термины фичи: уровень — «topped up in the last 30 days», траты — «spent», понижение — только «wane». Названия
фаз и термины — одинаковые с приложением: глоссарий ведёт `AURAT-0250`; до мёржа сверяю с его
`glossary.json` (версия — в шаге execute), расхождения — через манора. Цена и уровень — платёжный текст.

## Тесты (Vitest)

- `entities/moon/lib`: доли фаз, `holdsUntil` (день перед, местный пояс), `waning` (граница 3 дня, `null`),
  `gapMinor`, неизвестный ключ.
- `priceDiscount`: три вида, ничьи (кампания → Луна → оффер), Луна 0.
- `discountFromPricing`: `loyalty` с уровнем, неизвестный вид, старый сервер без `discount`.
- `toExtendBlocks` от `extension-pricing`; откат на ставку сессии при 404.
- `use-level-up`: показ один раз на `reachedAt`, `null` не показывает, новое значение — снова.
- UI: `MoonCard` (с `next` / Full Moon / уровень 0 / убывание / без `stepDownAt`), `MoonChip`, шторка продления
  с чипом и зачёркнутой ценой.
- i18n: компилятор (полнота ключей) и `i18n.test.ts` (пустые строки, интерполяции); контраст новых токенов.

## Решения владельцу

1. **Лестница для «How the moon grows».** Порогов и процентов всех 8 фаз в проводе нет — только в BFF, а
   контракты запрещают клиенту копию. Варианты:
   - **A (рекомендую)** — маленькая задача контракты `v0.41.0` + BFF: `WalletLoyalty.levels: { level, key,
     thresholdMinor, pct }[]` (BFF отдаёт свою `LOYALTY_LEVELS`). Нужна и приложению (`0250`). ID — манор
     aura-app-manor. Веб рисует шторку по `levels`; пока поля нет — ссылки «How it grows» нет, остальное
     работает.
   - B — копия лестницы в `entities/moon/config` с тестом (против doc контрактов; при смене порогов в BFF веб
     врёт до релиза).
2. **Чья скидка у сессии.** `Session` не говорит, оффер это, кампания или Луна. Варианты:
   - **A (рекомендую)** — в ту же задачу `v0.41.0`: `Session.discount?: { kind, pct, loyaltyLevel? } | null`
     (BFF уже хранит снимок). Тогда п. 08 и п. 10 точны.
   - B — без контракта: «You saved» везде вместо слов об оффере; «offer comes back» после отмены — по кошельку
     (`firstSessionOffer.active` после перечитывания); строка п. 08 — при уровне 0 и скидке сессии ≥ 50%
     (эвристика).
   Рекомендую: п. 10 по варианту B делаю сразу (нейтральные слова верны при любом ответе), а точность п. 08 —
   по A, когда поле придёт; до него п. 08 — по эвристике B.
3. **Продление до `AURAT-0253`.** Перехожу на `extension-pricing` сейчас (иначе экран показывает больше, чем
   спишется), но чип лестницы и `expectedCostMinor` — в 0253. На bff-dev цена будет ниже, чем «−5%» на чипе
   Луны, пока 0253 не добавит чип продления. Рекомендую так; альтернатива — отложить всё продление в 0253.
4. **Каталог со скидкой Луны** (п. 03) — рекомендую да: иначе карточка советника показывает $1.99, а бронь
   $1.89. Альтернатива — Луна только в брони и продлении.

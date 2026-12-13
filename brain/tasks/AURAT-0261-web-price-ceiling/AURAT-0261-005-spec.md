# AURAT-0261-005 — Спека: продление шлёт показанную цену; «цена изменилась» гостю — только при росте

Date: 2026-12-13. Status: **draft — на ревью манора**.
Тип: задача (клиент к BFF `AURAT-0257`, «Да, приложение и веб» владельца). Новой фичи нет; контракты — `v0.41.0`
без бампа (поле и код в нём есть).

## 1. Поведение

**Продление** (шторка «Add more minutes»):

| Цена на сервере против показанной | Сейчас | Станет (с BFF `AURAT-0257`) |
|---|---|---|
| та же | продлено | так же |
| ниже | продлено по цене сервера (поле не шлётся) | так же — продлено, списано меньше; сессия и баланс — из ответа |
| выше | продлено по цене сервера, без вопроса | **409 `session_price_changed`**: ничего не списано, цены продления перечитываются, на блоках и кнопке — новая цена, строка «The price has just changed. Nothing was charged — check the new price and confirm again.»; человек жмёт ещё раз |

- `expectedCostMinor` = `costMinor` выбранного блока **из `extension-pricing`** в момент нажатия: с баланса —
  при «Pay … & extend»; картой — при старте оплаты (`card.begin`), с ним же идёт продление после зачисления.
- Сервер без `extension-pricing` (блоки по ставке сессии, посчитанные на клиенте) — поле **не шлётся**: это не цена
  сервера, сравнивать нечего.
- Потерянный ответ, «try again» тем же ключом — шлётся текущая цена заблокированного блока; повтор по ключу
  сервер отвечает до сравнения, второго списания нет.
- 409 с этим кодом — ключ потрачен (как у брони): попытка забывается, следующее нажатие — новый ключ. Блоки не
  выключаются (это не «столько времени нет»), сессии не перечитываются, шторка не закрывается.
- Деньги карты уже на балансе, а продление получило 409 о цене — строка «The price has just changed. {{amount}} is
  on your balance — check the new price and confirm again.»; следующее нажатие платит с баланса.
- Галочка согласия продления остаётся как есть (снимается по своим правилам — при открытии и смене слов, не цены),
  как у брони после `priceChanged`.

**Гость после входа**: «цена изменилась» — только если тот же блок теперь **дороже** котировки. Дешевле или так же —
молча, на кнопке своя (меньшая) цена; котировка, как и сейчас, тратится при первом чтении.

## 2. Изменения (веб, `features/extend-session`, `features/book-session`)

- `extend-api.ts`: `ExtendArgs.expectedCostMinor: number | null` → в тело, только не-null
  (`ExtendSessionRequest.parse`). `invalidatesTags`: код `SESSION_PRICE_CHANGED` → `{ type: 'Session', id: sessionId }`
  (его даёт `getExtensionPricing` — цена перечитывается); 402 → `Wallet`, как было. Doc эндпоинта — про 409 с кодом.
- `lib/failure.ts`: `failureOf(status, code)` — код `SESSION_PRICE_CHANGED` → новый `'priceChanged'` раньше статуса
  (как `pay/lib/outcome.ts`); остальное по статусу, как было.
- `model/use-extend-session.ts`: `send(…, expectedCostMinor)`; `confirm` берёт цену выбранного блока, `card.begin`
  запоминает её рядом с согласием (`useRef`, как `cardConsent`) для `card.extend`; в `refused` ветка `priceChanged`
  (ключ забыт, `setError('priceChanged')`, outcome `{ kind: 'priceChanged' }`). `ExtendOutcome.kind` += `priceChanged`
  (виджет `use-extend-sheet` смотрит только `extended` — без правок). Doc хука — абзац про цену.
- `lib/error-line.ts`: `ExtendError` += `'priceChanged'`; `credited.priceChanged` — с суммой карты.
- Строки `extend-session`: `errors.priceChanged`, `credited.priceChanged` — en + 23 языка, **дословно** из
  `pay:errors.priceChanged` / `pay:credited.priceChanged` (импорт из `features/pay` запрещён слоем — копия слов,
  не новый перевод).
- `book-session/lib/quote.ts`: `isRepriced` — тот же блок и `priced.costMinor > quote.costMinor`; doc
  (`GuestQuote`, `isRepriced`, `use-guest-quote.ts`) — «дороже», со ссылкой на `AURAT-0257`.
- Код, который задача трогает, — по правилу 10 (без вложенных тернарников).

## 3. Тесты (Vitest)

- `extend-session/lib/__tests__/failure.test.ts`: 409 с кодом → `priceChanged`; 409 без кода → `conflict`.
- `extend-session/lib/__tests__/error-line.test.ts`: `priceChanged` без денег карты → `errors.priceChanged`; с ними →
  `credited.priceChanged` с суммой.
- `app/__tests__/extend-card.test.tsx` (блок «the extension’s own price», `MOON_PRICED`):
  - **та же**: тело несёт `expectedCostMinor: 1900`, продлено;
  - **ниже**: сервер отвечает 200 с сессией и балансом по меньшей цене — продлено, баланс из ответа, не
    «до − котировка»;
  - **выше**: 409 `session_price_changed` — строка о цене, `extension-pricing` прочитан ещё раз, на кнопке новая
    цена; второе нажатие — новый ключ и новая `expectedCostMinor`;
  - карта: деньги зачислены, продление 409 о цене — `credited.priceChanged` с суммой.
- `live-session.test.tsx` («Extend charges the session’s own rate» — сервер без `extension-pricing`): в теле нет
  `expectedCostMinor`.
- `book-session/lib/__tests__/quote.test.ts`: дороже — `true`; дешевле — `false`; так же — `false`; другой блок — `false`.
- `app/__tests__/guest-funnel.test.tsx`: своя цена ниже котировки — строки нет, на кнопке меньшая цена; рост —
  строка есть (тест есть, «a returning person’s own price is told»).

Плюс `npm run lint`, `typecheck`, весь `npm test`, `build`.

## 4. Порядок и совместимость

- Мёрж — в любом порядке с BFF. До `AURAT-0257` на bff-dev сервер отказывает при **любой** разнице: продление по
  упавшей цене (Луна поднялась от пополнения картой в той же шторке) получит один раз «The price has just changed»,
  второе нажатие пройдёт по новой цене. Сегодня веб в этом случае продлевает молча (поле не шлётся) — короткое
  окно, пока BFF не смёржен. Если манор хочет без окна — мёржить веб после BFF.
- Новых ключей кроме двух скопированных нет; пины согласий не трогаются.

## 5. Нужен ответ манора

1. Инвалидация на 409 о цене — `{ type: 'Session', id }` (перечитывает цену продления и сессию по id). Добавлять ли
   `Wallet` (баланс и Луна заново)? Рекомендация — нет: рост цены продления — кампания или ступень лестницы, баланс
   ответ не трогает; приложение тоже перечитывает только цену (`loadPricing`).
2. Окно из §4 — приемлемо, или мёржить веб строго после BFF?

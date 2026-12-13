# AURAT-0257-005 — Спека: `expectedCostMinor` — потолок; 409 `session_price_changed` только при росте цены

Date: 2026-12-13. Status: **ревью манора пройдено 2026-12-13, правок нет; одобрено владельцем 2026-12-13 (`006`)**.
Тип: задача (исправление по решению владельца, «Да, задача на BFF»). Новой фичи нет; правило Луны не меняется
(«Пополнения, как сейчас»).

## 1. Поведение

Под замками, после повтора по ключу и проверок календаря, сервер считает `costMinor` (как сейчас). Дальше:

| `expectedCostMinor` | Сейчас | Станет |
|---|---|---|
| нет поля | списывается `costMinor` | так же |
| `= costMinor` | бронь / продление | так же |
| `> costMinor` (цена упала) | 409 `session_price_changed`, ничего не списано | **бронь / продление по `costMinor`**: списывается `costMinor`, в ответе фактические `session.costMinor` / `creditMinor` / `discountKind` и `balanceMinor` |
| `< costMinor` (цена выросла) | 409 | так же — 409, ничего не списано |

- Баланс проверяется после сравнения — против **новой** цены (402, только если и её не хватает). Деньги, пополненные
  на «недостающую» сумму по котировке, покрывают меньшую цену заведомо.
- Повтор по ключу отвечается **до** сравнения — как сейчас: повтор удачной брони по меньшей цене вернёт ту же сессию.
- Чем цена ниже, тем лучше человеку; запрос «не дороже X» — то, на что он согласился. Тексты согласий
  (`booking-v1`, `now-v1`, `extension-v1`) суммы не называют.
- Принятое следствие: меньшая цена может прийти от другого вида скидки, чем показан (например, оффер первой сессии
  вернулся после полной отмены, а котировка была без него) — бронь берёт его, как берёт и без `expectedCostMinor`
  («берётся бо́льшая скидка»). В ответе — фактический `session.discountKind`.

## 2. BFF — изменения

- `prisma-sessions.repository.ts`: в `book` и `extendLocked` условие `expectedCostMinor !== costMinor` →
  `costMinor > expectedCostMinor`. Чтобы бронь и продление не разошлись, — одна функция модуля рядом с
  `PriceChangedError` (`sessions.repository.ts`), например `requireWithinShownPrice(expectedCostMinor, costMinor)`:
  бросает `PriceChangedError`, только если цена выросла. Обе транзакции зовут её.
- Doc-комментарии: `PriceChangedError` («цена выросла выше показанной… ниже — бронь по новой цене»), оба поля
  `expectedCostMinor` в `sessions.repository.ts`, комментарий у `getExtensionPricing` (`sessions.service.ts`,
  «`expectedCostMinor` catches it if something does»).
- Описания 409 в `sessions.controller.ts` (бронь и продление): «…the price decided is **above** expectedCostMinor
  (nothing charged — read the price again); a lower price is charged as is».
- OpenAPI (`src/contracts/openapi.ts`), оба `expectedCostMinor`: «the most the client agreed to pay — a price above it is
  409, nothing charged; a lower one is charged and returned in `session.costMinor` / `balanceMinor`».
- README BFF (сессии: абзац pricing и `extend`) — то же.
- Сообщение 409 (`'The price has changed since it was shown — read it again'`) — `'The price has gone up since it was
  shown — read it again'`. Код `session_price_changed` не меняется (клиенты матчат код, не текст).
- Схема БД, миграции, цены, Луна — без изменений. Новых полей ответа нет.

## 3. Контракты `@aura/contracts`

- Схемы не меняются. Doc: `BookSessionRequest.expectedCostMinor`, `ExtendSessionRequest.expectedCostMinor` — «не дороже:
  выше — 409 `SESSION_PRICE_CHANGED`, ничего не списано; ниже — списывается цена сервера, фактическое — в ответе
  (`session.costMinor`, `balanceMinor`); показывать после успеха ответ, не котировку»; `SESSION_PRICE_CHANGED` — «когда
  цена выросла выше `expectedCostMinor`»; абзац README про `expectedCostMinor` (рядом с описанием скидок) — то же.
- **Версия — `v0.42.0`, только документация** (по прецеденту `v0.26.0`: поведение сервера поменялось, схем нет — minor,
  «Documentation only»; патчи в истории — исправления самого пакета). Абзац `v0.42.0` в README: «клиенты `v0.41.0`
  работают как есть; после брони и продления показывать ответ».
- BFF перепинивается на `#v0.42.0` (кода из пакета не берёт; пин — чтобы BFF объявлял тот контракт, которому следует).
  Тег и push — по «да» владельца (как в `AURAT-0254`).

## 4. Клиенты — что показывают после брони и продления (только чтение, правки — отдельные задачи)

Аудит develop обоих клиентов (web `7e0c144`, app `7d68d1c`), ключевые места сверены вручную. **Баланс и сессию после
успеха оба берут из ответа.** Котировка после успеха остаётся в трёх местах приложения.

**aura-app — места с котировкой (отдельные задачи клиенту):**
1. **«$X останется на балансе» на экране Booked после пополнения в сторе** — главное. Остаток берётся из котировки до
   открытия стора: `features/store-topup/model/use-checkout.ts:253` (`const remainderMinor = plan.remainderMinor`,
   `payPlan(costMinor, …)` от котированной цены) → `onStoreCredit(remainderMinor)` → параметры BOOKED
   (`screens/booking/model/use-book-review.ts:78`, `screens/chat-thread/model/use-quick-book.ts:137`) →
   `screens/booking/ui/BookedScreen.tsx:127-133` (`booked.remainder`). Именно сценарий этой задачи: пополнение подняло
   Луну → списано меньше → экран занижает остаток. Чинить: остаток = `result.balanceMinor` (или разница с ним).
2. **Подпись «сэкономлено с …»** — вид скидки из котировки: `savedWithOf(confirm.price.discount)`
   (`use-book-review.ts:105`, `use-quick-book.ts:154`); сумма рядом — уже из ответа (`sessionSavingMinor(session)`).
   При той же Луне, но выше уровне подпись верна; неверна, если меньшая цена пришла от другого вида скидки. Чинить:
   из `session.discountKind` (`v0.41.0`).
3. **Перечитывание кошелька только если в котировке была скидка**: `features/booking/model/use-booking-confirm.ts:331`
   (`if (price.savingMinor > 0) walletStore.load()`). Если котировка без скидки, а бронь взяла её, состояние оффера /
   Луны в кошельке устареет до следующей загрузки. Баланс при этом верный (`setBalance(result.balanceMinor)`, `:330`).

**aura-app — верно:** бронь шлёт `expectedCostMinor: price.costMinor` (`use-booking-confirm.ts:320`), после успеха
`setBalance(result.balanceMinor)` и `onBooked(result.session)`; продление (`features/paid-session/model/use-paid-session.ts:316-337`)
— `setSession(result.session)`, `setBalance(result.balanceMinor)`, тост только с минутами. 409: бронь —
`priceChanged` + перечитать цену и кошелёк (`use-booking-confirm.ts:353-361`), после стора — `PayNotice`; продление —
`ExtendRefusedError('priceChanged')` → `loadPricing()`. После задачи эти ветки срабатывают только на рост цены.

**aura-web — мест с котировкой после успеха нет.** Бронь (`features/pay/model/use-pay.ts:226`, возврат с карты
`use-payment-return.ts:239`) шлёт котировку; после успеха сессия — из ответа в кэш (`entities/session/api/session-api.ts:142-144`),
кошелёк перечитывается по тегу `Wallet`, экран Booked считает экономию из сессии (`saving.ts`, `discountKind`).
Meta `Purchase` — сумма пополнения картой, не цена сессии. Две заметки (не дефекты этой задачи):
- **Продление на вебе `expectedCostMinor` не шлёт** (`features/extend-session/api/extend-api.ts:51-55`): для веба
  продление и раньше списывало цену сервера без проверки, задача его не меняет. Слать ли — решение клиентской задачи.
- **Гость после входа**: `features/book-session/lib/quote.ts:35-36` (`isRepriced`, `!==`) показывает «цена изменилась»
  и при снижении — до оплаты, клиентская логика. Чтобы совпасть с сервером, — `>`; тоже клиентская задача.

## 5. Тесты (чистые, без БД / Redis / Chatwoot)

`prisma-sessions.repository.spec.ts`:
- Бронь: цена ниже (`expectedCostMinor` 1 000, цена 500) — бронь, списано 500 (леджер `-500`), сессия `costMinor` 500,
  `balanceMinor` 4 500; цена выше (показано 500, цена 1 000) — `PriceChangedError`, ни леджера, ни сессии (есть, текст
  поправить); та же — бронь (есть).
- Продление: ниже (показано 1 000, цена 900 по уровню) — продлено, списано 900, `balanceMinor` 4 100; выше (показано
  920, цена 1 000) — 409, ничего не записано (есть); та же — продление (есть).
- Ниже, но баланса не хватает и на новую цену — 402 (`InsufficientFundsError`), а не 409: порядок проверок.
- **Сценарий dev 2026-12-13**: цены из настоящего `priceBlock` — котировка на уровне 6 (14%), под замком уровень 7 (19%)
  после пополнения; бронь в той же попытке проходит, списана цена уровня 7, сессия `discountKind: LOYALTY`,
  `loyaltyLevel: 7`, `balanceMinor` = до − цена уровня 7.
- Тот же сценарий для продления (`priceExtension`, база уровня 6 → 7).

`sessions.service.spec.ts`:
- Бронь и продление с `expectedCostMinor` выше цены: ответ — `session.costMinor` и `balanceMinor` из результата
  транзакции, не из запроса; 409 по-прежнему маппится из `PriceChangedError` (есть).

Плюс `tsc`, lint, весь jest. В контрактах — `typecheck` + `build`.

## 6. Порядок выпуска

1. Ветка `feature/v0.42.0-price-ceiling-docs` в `aura-contracts`: JSDoc, README, `package.json` → `0.42.0`;
   `typecheck` + `build`.
2. Код и тесты BFF в слоте (пин пока `v0.41.0`). Diff BFF и diff контрактов — на ревью манору.
3. После ревью, по «да» владельца: `main` + тег `v0.42.0` в `aura-contracts`, push обоих; перепин BFF, `npm ci`, `tsc`, jest.
4. Коммит в фиче-ветку по слову владельца; мёрж в develop — по «да» владельца (merge gate). Прод (develop → main) —
   отдельное «да» владельца.

## 7. Нужен ответ

1. Версия контрактов: `v0.42.0` (docs-only minor, прецедент `v0.26.0`) — или без версии (doc на `main` ждёт следующей)?
   Рекомендация — `v0.42.0`: клиенты, которые будут править показ после брони, сошлются на тег.
2. Текст 409 меняется на «gone up» — код тот же. Возражений не жду.

### Ответы манора (ревью 2026-12-13, не слова владельца)

1. `v0.42.0`, только документация (прецедент `v0.26.0`).
2. Текст 409 «gone up» — да, код тот же.
Места клиентов из §4 манор предложит владельцу отдельными задачами.

# AURAT-0260-005 — Спека: после брони приложение показывает списанное, а не котировку

Date: 2026-12-13. Status: **ревью манора пройдено 2026-12-13; одобрено владельцем 2026-12-13 (`006`)**. Тип: задача (без фичи). Только JS (`src/`), обновление по
воздуху возможно. Новых строк нет, контракт тот же (`v0.41.0`).

## 1. «$X stays on your balance» на экране Booked — из ответа брони

Сейчас: `useCheckout` перед списанием отдаёт `onStoreCredit(plan.remainderMinor)` — остаток, посчитанный от
котировки. Списано меньше → экран занижает остаток (сценарий `AURAT-0257`: пополнение подняло Луну).

Остаток берётся из `result.balanceMinor`. Целиком он остатком не является: сервер не знает о тумблере «Use my balance»
и списывает со всего баланса, поэтому при выключенном тумблере после брони на балансе «старый баланс + остаток».
Остаток этой оплаты = баланс после брони − баланс, который оплата не трогала:

- `features/store-topup/model/use-checkout.ts`: `onStoreCredit(asideMinor)` вместо `onStoreCredit(remainderMinor)`,
  где `asideMinor = known − plan.fromBalanceMinor` — снимок до стора; 0, кроме случая «тумблер выключен при частичном
  балансе» (тогда весь прежний баланс). Долг (`fromBalance` < 0) — тоже 0.
- `features/store-topup/lib/store-remainder.ts` (новый, экспорт из `@/features/store-topup`):
  `storeRemainderMinor(balanceAfterMinor, asideMinor) = max(0, balanceAfterMinor − asideMinor)`.
- `features/booking/model/use-booking-confirm.ts`: `onBooked(session, balanceMinor)` — второй аргумент
  `result.balanceMinor` (баланс из ответа списания).
- `use-book-review.ts`, `use-quick-book.ts`: реф хранит `asideMinor | null` (null — оплата не через стор);
  в `onBooked` → `remainderMinor = aside === null ? 0 : storeRemainderMinor(balanceMinor, aside)`.
- Цена та же → число то же, что сейчас (`B + storeUsd·100 − cost − aside = storeUsd·100 − need`). Цена ниже →
  остаток больше на разницу, и строка может показать больше $1 (CHECKOUT.md §3 говорит «< $1» — это о плане до
  оплаты; строку на Review / в шторке не трогаю, она — прогноз до оплаты и остаётся от котировки).

Отклонённый вариант: `plan.remainderMinor + (котировка − session.costMinor)` — верит, что стор зачислил ровно
`storeUsd` долларов, и требует котировку на момент списания; баланс из ответа — правда сервера.

## 2. Подпись «You saved $X with …» — из `session.discountKind`

Сейчас: `savedWith = savedWithOf(confirm.price.discount)` — вид скидки котировки; сумма рядом уже из сессии
(`sessionSavingMinor`).

- `entities/session/lib/block-discount.ts`: `bookedSavedWith(session, quoted: SavedWith | null): SavedWith | null`:
  - `discountKind` нет (сервер старше `v0.41.0`) → `quoted`, как сейчас;
  - `first_session` → offer; `loyalty` → moon;
  - `campaign` → `{ kind: 'campaign', label }`, где `label` — из котировки, если и котировка была кампанией, иначе
    `label: null`: существующая строка кампании без имени «You saved $X · Seasonal sale» (`booked.savedCampaign` +
    `discount.seasonalSale`) — вид скидки известен, в `Session` нет только имени (уточнение ревью манора). Принятое следствие: если сервер сменил одну кампанию на другую ровно в
    этой брони, имя — прежней; крайне редко, отдельного поля не прошу;
  - `null` и незнакомый вид → `null` (простое «You saved $X»).
- Оба экранных хука: `savedWith: bookedSavedWith(session, savedWith.current)` вместо `savedWith.current`.
- Doc `savedWith` в `shared/config/navigation.ts` («Taken from the price the person confirmed») — переписать.

## 3. Кошелёк — после каждой удачной брони

`use-booking-confirm.ts:331`: `if (price.savingMinor > 0) walletStore.load()` → `walletStore.load()` всегда
(комментарий: бронь могла взять скидку, которой не было в котировке, и тратит в счёт Луны). Один лишний GET кошелька
на бронь без скидки.

## 4. Продление — без изменений

`use-paid-session.ts:316-337`: сессия и баланс из ответа, тост только с минутами, 409 → `loadPricing()` — проверено,
верно. Оплата продления через стор (`use-extend-checkout`) `onStoreCredit` не передаёт — строки остатка там нет.

## 5. Тесты (сценарий каждого: ответ ниже котировки → показано ответное)

- `block-discount.test.ts`: таблица `bookedSavedWith` (нет поля → котировка; каждый вид; кампания с котировкой-кампанией
  и без; null; незнакомый).
- `store-remainder` — `storeRemainderMinor` (обычный, отрицательная разница → 0).
- `use-checkout.test.tsx`: `onStoreCredit` получает 0 (тумблер вкл.) и прежний баланс (тумблер выкл.).
- `use-booking-confirm.test.tsx`: ответ дешевле котировки без скидки (`session.costMinor` ниже, `discountKind:
  'loyalty'`) → `setBalance(result.balanceMinor)`, `walletStore.load()` вызван, `onBooked(session, balanceMinor)`.
- `use-book-review.test.tsx`, `use-quick-book.test.tsx`: котировка $29.85 без скидки, стор, ответ — сессия $25.00 с
  `discountKind: 'loyalty'`, баланс $5.00 → BOOKED: `remainderMinor` 500 (не 15), `savedWith` moon, `savedMinor` из
  сессии; плюс оплата балансом → `remainderMinor` 0.

Плюс `tsc`, `npm run lint`, весь Jest.

## 6. Вопросов к владельцу нет

Решения выше — следствие брифа. На ревью манору: формула остатка через `asideMinor` (§1) и имя кампании из котировки (§2).

# AURAT-0260-007 — Код

Date: 2026-12-13. Ветка `feature/AURAT-0260-app-charged-price` (slave-2), не закоммичено — staged, ждёт ревью манора
и слова владельца.

## Что сделано (по спеке `005`)

1. **Остаток на Booked — из ответа брони.**
   - `features/store-topup/lib/pay-plan.ts`: `PayPlan.asideMinor` (баланс, который оплата не трогает:
     `balance − fromBalance`; ≠ 0 только при выключенном «Use my balance» или если баланс покрывает, а выбран стор) и
     `storeRemainderMinor(balanceAfter, aside) = max(0, balanceAfter − aside)`; экспорт из `@/features/store-topup`.
   - `use-checkout.ts`: `onStoreCredit(plan.asideMinor)` вместо `plan.remainderMinor`. Строка остатка до оплаты
     (`remainderLabel`) — прогноз, не тронута.
   - `features/booking/model/use-booking-confirm.ts`: `onBooked(session, result.balanceMinor)`.
   - `use-book-review.ts`, `use-quick-book.ts`: реф `storeAside` (`null` — платил баланс) →
     `remainderMinor = storeRemainderMinor(balanceAfterMinor, aside)`.
2. **Подпись экономии — из `session.discountKind`.** `entities/session/lib/block-discount.ts`:
   `bookedSavedWith(session, shown)`; нет поля → котировка; `first_session` → offer, `loyalty` → moon, `campaign` →
   кампания с именем котировки, если и она кампания, иначе `label: null` («You saved $X · Seasonal sale», уже
   закреплено в `BookedScreen.test.tsx`); `null` / незнакомый → `null`. Оба экранных хука зовут её в `onBooked`.
3. **Кошелёк** — `walletStore.load()` после каждой удачной брони.
4. Doc-комментарии: `expectedCostMinor` (потолок), `BOOKED.savedWith` / `remainderMinor` в `shared/config/navigation.ts`,
   строка остатка в `BookedScreen.tsx`. Продление не тронуто.

## Тесты

`pay-plan.test.ts` (`asideMinor`, `storeRemainderMinor`: та же цена — прежние 15 ¢, ниже — +разница, тумблер выкл.),
`use-checkout.test.tsx` (`onStoreCredit` 0 и 400), `use-booking-confirm.test.tsx` (ответ $82.56 при котировке $96.00 без
скидки → `setBalance` ответа, `load()`, `onBooked(session, balance)`), `use-book-review.test.tsx` и
`use-quick-book.test.tsx` (котировка $29.85 без скидки, стор, ответ $25.00 `loyalty`, баланс $5.00 → `remainderMinor`
500, `savedWith` moon, `savedMinor` 485; оплата балансом → 0; таблица видов `discountKind`),
`block-discount.test.ts` (таблица `bookedSavedWith`).

`tsc` 0, `npm run lint` 0, Jest 306 наборов / 3924 теста — все зелёные. Новых строк нет, только `src/` (OTA).

## Заметки

- Prettier в `store-topup/index.ts` и `use-checkout.ts` трогал чужие строки (файлы в HEAD не отформатированы) —
  откатил, правки там ручные.
- CHECKOUT.md §3 говорит «остаток < $1» — о плане до оплаты; после брони по меньшей цене строка на Booked может
  показать больше. Хэндофф дизайнера не правлю.

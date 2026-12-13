# AURAT-0260-004 — Контекст (develop `7cd4793`; номера строк брифа по `7d68d1c` совпадают — между ними правки только в push/Луне)

- `features/store-topup/model/use-checkout.ts:253,281` — `onStoreCredit(plan.remainderMinor)` перед `charge()`;
  `payPlan` (`lib/pay-plan.ts`): `remainder = storeUsd·100 − need`, `need = cost − fromBalance`.
  Сервер о тумблере «Use my balance» не знает и списывает со всего баланса: при выключенном тумблере после брони
  на балансе «старый баланс + остаток», поэтому `result.balanceMinor` целиком — не остаток этой оплаты.
- `screens/booking/model/use-book-review.ts:38,46,78,105,118` и `screens/chat-thread/model/use-quick-book.ts:72,121,137,154,181`
  — реф `remainder` из `onStoreCredit`, реф `savedWith = savedWithOf(confirm.price.discount)`; оба уходят в BOOKED.
- `screens/booking/ui/BookedScreen.tsx:127-133` — строка `booked.remainder`, если `remainderMinor > 0`.
- `features/booking/model/use-booking-confirm.ts:320-337` — `expectedCostMinor: price.costMinor`;
  `setBalance(result.balanceMinor)`; `walletStore.load()` только при `price.savingMinor > 0`; `onBooked(result.session)`.
- `entities/session/lib/block-discount.ts:133` — `savedWithOf(BlockDiscount)`; `SavedWith` (`shared/config/navigation.ts:120`)
  — offer / campaign + label / moon. В `Session` (`v0.41.0`) есть только `discountKind` (строка, null, или нет поля у
  старого сервера) — ни имени кампании, ни уровня Луны.
- `features/paid-session/model/use-paid-session.ts:316-337` — продление: `setSession(result.session)`,
  `setBalance(result.balanceMinor)`, тост с минутами — верно, не трогаю.
- Тесты: `use-checkout.test.tsx:364` (`onStoreCredit` с 15), `use-book-review.test.tsx:248`, `use-quick-book.test.tsx:178`
  (`savedWith` по виду котировки), `use-booking-confirm.test.tsx`, `block-discount.test.ts`, `BookedScreen.test.tsx`.

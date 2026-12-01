# AURAT-0226-004 — context

Код — `develop` `7f983b9`. Брейн — missus `0a427a0`.

## Где гость сейчас упирается во вход (вся воронка — 4 места, не одно)

| Место | Код | Сейчас |
|---|---|---|
| Ask на Home | `pages/home/model/use-home-page.ts` `onAsk` → `gate({ reason: 'ask', to: /match })` | вход **до** `/match`. В AURAI-0015 §3 стоит «/match без входа ✓» — это верно только для прямой ссылки; кнопка Ask гейтит (AURAT-0121) |
| Book на `/match` | `pages/match/model/use-match-page.ts` `onBook` → `gate({ reason: 'book', to: /match?book=<id> })` | вход до шторки |
| Book / All dates в профиле | `pages/advisor/model/use-advisor-page.ts` `book` → `gateLink`; `useGateOnArrival(search.book, 'book')`; `useBookSheetOnArrival(..., signedIn && !blocked && advisor)` | вход до шторки; ссылка `?book=1` спрашивает вход при заходе |
| Book на карточке | `widgets/advisor-card/model/use-advisor-card-link.ts` → `gateLink({ reason: 'book' })` | вход до перехода на профиль |

Free chat (`gateLink({ reason: null })`), карта дня (`daily`), `/promo/:code` (`promo`) — тоже
гейтят; не в воронке.

## Что уже готово и переиспользуется

- **Гейт** `features/require-auth` `useGate`: `blocked` = гость (`phone`) или без имени (`name`);
  `gate(intent)` открывает вход, после входа (и имени) `onLeave(intent.to)`.
- **Окно входа заменяет шторку** (один диалог, `openDialog` заменяет `open`); запись истории
  остаётся диалоговой. `finish` → `onLeave(to)` → хост заменяет запись на `to`; × → шаг назад.
- **Возврат в шторку уже работает по URL:** профиль — `?book=1&slot=<key>&from=match`
  (`useBookSheetOnArrival`), `/match?book=<id>` (эффект в `useMatchPage`). Сейчас оба открывают
  шторку только у вошедшего и названного.
- **Выбор переживает вход и перезагрузку**: `BookingDraft` (sessionStorage вкладки: советник,
  блок, старт, `startNow`); `initialChoice` — слот ссылки → черновик → ближайший. Слот из ссылки,
  который заняли, → `gone: true` (строка уже есть, все 24 языка). Вопрос с Home — тоже во вкладке
  (`loadQuestion`), едет с бронью.
- **Кэш сбрасывается при смене личности** (`app/session/use-account-session.ts`,
  `resetApiState` на `onIdentityChange`): pricing и availability после входа читаются заново уже
  как человек — цена без −50 %, если оффер потрачен; сетка — с его бронями.
- **409 `session_price_changed`** → `PayError 'priceChanged'`, строка «The price has just
  changed. Nothing was charged — check the new price and confirm again.» (24 языка).
  **409 занятого слота** → `taken` / `nowTaken` + перечитать сетку.
- **Шторка у гостя уже почти работает:** `useWallet` для гостя — `skipToken` (баланс `null`),
  `usePay` тогда считает «покрывает» и рисует «Confirm & pay $X»; карта не стартует
  (`topUp` = null без баланса). Ломать нечего — нужен только гостевой ветвь кнопки.
- **Галочка AURAT-0216** (`useSessionConsent`, `SessionConsentBox`) — в `PayActions`;
  снимается при каждом открытии шторки. После входа шторка открывается заново → галочка пустая
  в любом случае.

## BFF

`GET advisors/:id/sessions/availability`, `…/pricing` — `@OptionalAuth` (AURAT-0102) ✓; каталог —
публичный ✓. Бронь, кошелёк, карта — за входом, и это и есть шаг оплаты. **BFF-пары не нужно.**

## FSD-ограничение

`features/pay` не может импортировать `features/require-auth` (тот же слой). Гейт на кнопке
оплаты подаёт виджет `widgets/book-sheet` (он же знает, куда вернуться).

## Промо-ссылка

`app/promo-link/use-promo-link.ts`: гость по `/promo/:code` → Home → сразу вход (`promo`) → назад
по той же ссылке с `?resume` → шторка кода, код на показе применяется сам. Код — это кредит на
баланс (`redeem-promo-code`), баланс есть только у аккаунта.

## Противоречия

- AURAI-0015 §3 «/match без входа ✓» против кода: Ask на Home гейтит (`reason: 'ask'`). Цель
  владельца включает вопрос → значит, Ask тоже освобождается.

# AURAT-0216-204 — Веб: контекст

Дата: 2026-11-20. Код — aura-web develop `8dd7817`.

## Контракт (`@aura/contracts` v0.35.0, `consent.ts`)

- `BookSessionRequest.consent?` / `ExtendSessionRequest.consent?` = `{ version, language }`; версии
  `booking-v1` / `now-v1` / `extension-v1`, английский — `SESSION_CONSENT_TEXTS`.
- Поле — только при галочке, отмеченной для этого нажатия; каждое продление — своя галочка; `language` —
  язык показанного текста; текст в любом языке меняется только с новой версией — у клиента тест на 24
  перевода каждой версии.
- 400 `consent_required` (вебу — только при `WEB_CONSENT_REQUIRED=true`) и `consent_invalid` — ничего не
  списано.

## Где на вебе платят за сессию

| Где | Код | Кнопка сейчас |
|---|---|---|
| Book, слот, с баланса | `features/pay` `PayActions` → `useBalanceMethod` → `entities/session` `bookSession` | «Confirm & pay {{amount}}» |
| Book, «сейчас», с баланса | то же, `startNow` | «Start now · {{amount}}» — без «pay» |
| Book, баланса мало, карта | `CardChoice`: галочка Terms (0218), кошельки Stripe, «Pay {{amount}}», шаг оплаты «Pay $X»; после зачисления — та же бронь (`afterCredit`) | с «pay» |
| Book, банк ушёл со страницы | запись `PendingBooking` в `sessionStorage` → `/checkout` бронирует по ней | — |
| Продление, с баланса | `features/extend-session` `SessionBlockSheet` → `extendSession` | «Extend · {{amount}}» — без «pay» |
| Продление, карта | `widgets/extend-sheet` → `useCardTopUp` → `CardTopUpChoice` (Terms, «Pay {{amount}}»); после зачисления — то же продление | с «pay» |

- Других мест брони нет (быстрой брони в чате у веба нет; «Book again» открывает ту же шторку Book).
- Бронь: 400 сейчас всегда `taken` («время недоступно») — `consent_*` показал бы не то. Продление: 400 →
  `failed`, уже верно.
- Строки отмены: `pay.policy` «Free cancellation up to 24 h before · free reschedule up to 4 h before» и
  `pay.cancellation` (рядом с «You save») — о половине после 24 ч не говорят, ссылок нет. У «сейчас»
  строки нет. В шторке продления — `extend-session:note` «The block starts right away and is
  non-refundable…».
- Шторка удаления: `delete-account:kept.text` — старый текст «…without anything that identifies you.»
- Галочка — `shared/ui` `Checkbox` (0218: настоящий checkbox, подпись — label, ссылки внутри). Замок
  кнопок — `pay` `useAgreementLock` + `AgreementHint` «Tick the box above to pay.».
- В Book с картой уже есть ссылка на `#s07` — «Refund & cancellation policy» в строке продавца
  (`pay:terms.seller`, та же строка — в шторке Top up). Галочка брони даст вторую с другим названием
  (`AURAT-0218-017` п. 2).

## FSD

Галочку нужно отрисовать в `features/pay` (Book) и в `features/extend-session` (продление). Фичи друг
друга не импортируют, поэтому срез `features/session-consent`, как в приложении, сюда не подходит: на
вебе экранов-сборщиков нет, есть виджеты, и галочку пришлось бы протаскивать слотами через две фичи.
Слова, версии и сама галочка — понятие сессии (что человек подтверждает о своей сессии), поэтому место —
`entities/session`, его уже импортируют обе фичи.

## Образец — приложение (develop `6b429d2`, только чтение)

- `features/session-consent`: `config/versions.ts` (литералы версий с `satisfies`), 24 локали (`box.*`,
  `cancellation`, `termsLink`), `use-session-consent(kind, resetKey)` — сброс при смене вида, языка,
  открытия; `pinned.test.ts` — sha-256 24 × 3.
- Кнопки — `chat-thread:extend.cta` «Pay {{amount}} & extend», `quickBook.startNow` «Pay {{amount}} &
  start now» (24 языка).
- Строка «сейчас» — `paid-session:sheet.note` «A started block can’t be refunded. Unused credit always
  stays on your balance.» (владелец: «по строке да», `107`).
- `account-deletion:keptBody` — новый текст, 24 языка.
- Тест закрепок на вебе (`pay/config/__tests__/terms-consent-pins.test.ts`) хранит слова целиком, не
  хеши — делаю так же.

## Противоречий нет

Пункт для решения — две ссылки на §07 в Book с картой (в спеке).

# AURAT-0291-004 — Контекст: что видит человек и где обрыв

Дата: 2026-12-17. Прочитаны код веба (develop `566e56b`), BFF (`aura-bff-manor/manor`, контракты `v0.49.0`), мозг
(`AURAT-0207…0218`, `0275`, `0284…0287`, `AURAD-0023/0024`), документация Stripe (Express Checkout Element, payment
method domains). Stripe и логи прода не читал: запрос фактов отправлен манору (домены, `enabled_events`, у 6 брошенных
сессий `payment_intent` / `last_payment_error`, PMC, Radar, user agent агрегатом).

## 1. «Брошено 5 из 5» — это не 5 человек, бросивших оплату

Сессия Stripe открывается **до** намерения платить и закрывается веб-клиентом по любому поводу; каждая такая сессия —
строка `CANCELLED` в `stripe_top_ups`:

- полоса продления (последние 60 с пробы и 5 мин окна после): галочка `extension-v1` сразу открывает сессию
  (`widgets/extend-sheet/model/use-extend-bar.ts:44-46`);
- шторка продления у пробы открывает сессию **без галочки**, сразу при открытии (Terms пробы засчитываются,
  `features/pay/model/use-card-checkout.ts:157-158`);
- переход из полосы в шторку: полоса закрывает свою сессию (`asked && !sheetOpen`, `use-extend-bar.ts:45`), шторка
  открывает новую; закрыли шторку — снова отмена, полоса открывает ещё одну;
- смена суммы, конец окна продления, уход из чата, таймер 60 мин — `POST …/cancel`.

BFF не различает «не трогал форму» / «отказ карты» / «истекла»: статусов `EXPIRED` / `FAILED` нет, причины нет,
`paymentIntentId` пишется только при зачислении. Синхронный отказ карты в Elements оставляет сессию открытой → при
уходе она `CANCELLED`, а `DECLINED` ставит только `checkout.session.async_payment_failed`. Вебхук подписан на 11
событий (`checkout.session.*`, `charge.refunded`, `refund.*`, `dispute.*`) — **`payment_intent.payment_failed` и
`charge.failed` не подписаны**, отказы BFF не видит. Ранее (`AURAT-0284-001`): 4 галочки на 15–35-й секунде пробы,
ни одного PaymentIntent.

## 2. Что видит человек во встроенном браузере Facebook / Instagram на телефоне

Трафик квиза — почти весь встроенный браузер Facebook (116 из 123 открытий, `AURAT-0281-013`), США, телефоны.

- Кошельки: домен `web.aura-app.cc` зарегистрирован в live (`pmd_1Uk5ZS…`, 07.12), Apple Pay включён; PMC — карты,
  Apple Pay, Google Pay, Link. Файл `.well-known` больше не нужен (документация Stripe). **Кнопки кошельков на проде
  никто не проверял** (`AURAT-0209-025`). По Stripe: Apple Pay во webview iOS — «subject to eligibility» (WebKit
  отключает Apple Pay, если приложение внедряет скрипты, а FB/IG их внедряют); Google Pay во webview Android — только
  если приложение-хозяин включило Payment Request API. Детекта встроенного браузера в оплате нет
  (есть только для web push, `features/notifications/web-push/lib/support.ts:24`). **Факт неизвестен — мы не меряем,
  какие кошельки показались.**
- Без кошельков путь из полосы: галочка → «Pay $16» (кнопка **открывает шторку продления**, а не форму) → в шторке
  **новая пустая галочка** (каждое открытие — пустая) → «Other ways to pay» / «Pay $16» → полноэкранный шаг «Payment»
  (PaymentElement, при отсутствии почты — поле email) → ввод карты → «Pay $16» → 3DS. ≥ 5 нажатий + ввод карты.
  Вторая галочка после «Other ways to pay» — решение владельца (`AURAT-0275-011`).
- 3DS спрашивается **на каждой карте** (`request_three_d_secure: 'any'`, решение владельца в `AURAT-0207-006`: защита
  от мошеннических диспутов). Для карт США это лишний экран (SMS банка) внутри встроенного браузера.
- Нет `customer` в Stripe → Link не узнаёт человека по аккаунту, только по email.

## 3. Откуда $16 и $19

Первое продление пробы на 10 мин со скидкой первой сессии −50 % при балансе $0: Olivia 320¢/мин → $32 → **$16**,
Veronica 380¢/мин → $38 → **$19** (`advisor-seed.data.ts`; `AURAT-0286-010`). Пополнение = недостача, округлённая
вверх до целого доллара, минимум $5 (`features/pay/lib/top-up-plan.ts:48-69`). На полосе: «Next 10 min — ~~$32~~ $16
· −50% welcome offer · one time»; на кнопке — «Pay $16» (сумма Stripe, Adaptive Pricing в USD у США). Сумма и «за что»
согласованы; оплата подана как пополнение баланса («Adds $16 to your Aura balance») — мелко, но не обрыв.

## 4. Что меряем сейчас

Только пиксель Meta: `InitiateCheckout` на каждое открытие сессии (то есть на галочку, а не на намерение) и
`Purchase` при зачислении. Ни «показаны кошельки / их нет», ни «открыта форма карты», ни «нажата Pay», ни «ошибка
Stripe» не записываются. Прецедент дешёвой воронки — `AURAT-0282`: `fbq('trackCustom', имя)` без параметров.

## 5. Брошенная форма: напоминание

Письма возврата `AURAT-0287` на проде, но выключены (`WINBACK_EMAIL_ENABLED`), ждут `AURAT-0289` / ключей Resend;
email с согласием — у 1 из 11 человек с пробой. Триггера «бросил оплату» нет. После окна в чате уже есть «Continue the
reading» (Book на «Now», −50 %) и карточка «Your 50% off is waiting». Web push — `AURAT-0290` (BFF, в работе).

## 6. Сравнение с Android

Google Play: одно касание, карта уже привязана к аккаунту, ~5 % новых платят. На вебе во встроенном браузере (если
кошельков нет) человек вводит 16 цифр, срок, CVC, ZIP, почту и проходит 3DS — на сумму $16 после 3 минут знакомства.

## Противоречия / открытое

- «3 кошелька» в брифе — это 3 кошелька Aura (людей), не Apple/Google/Link.
- Ждём от манора: у брошенных сессий есть ли `payment_intent` (нажимали ли Pay), отказы, user agent.

## Дополнение 2026-12-17 — факты манора из прод-БД и логов (агрегаты)

- `stripe_top_ups` с 15.12: 6 строк от **5 человек** (одна пара — 16.12 00:16 и 00:52), все `ELEMENTS`, все
  `CANCELLED`, `locale en`; `paymentIntentId`, `customerEmail`, `presentmentCurrency` пусты; `checkedAt` пуст.
- Лог BFF до 16.12 21:17 UTC: все 3 старта и 3 отмены — **встроенный браузер Facebook**. iOS/Android не разобрать.
- Сверено с кодом BFF: `paymentIntentId` и `presentment*` пишутся **только при зачислении**
  (`prisma-card-top-ups.repository.ts:347-358`), `customerEmail` обнуляется при закрытии (`:308`) — их пустота ничего
  не говорит. Говорит **пустой `checkedAt`**: его ставит только `settle()` (`card-top-up.service.ts:380-386`) —
  опрос статуса (веб начинает его только после успешного `confirm` Stripe), вебхук `expired` по ещё открытой строке
  и чистка через 10 мин. Значит, **все 6 закрыты вызовом `/cancel` с веба в первые ~10 минут** (закрыли полосу /
  шторку, переход полоса ↔ шторка, смена суммы, конец окна) и **ни одна не дошла до успешного `confirm`**. Отказ
  карты (сессия остаётся открытой, потом человек уходит → `/cancel`) этим не исключается — это видно только в Stripe
  (данные Stripe — у владельца, манор спросит).

## Дополнение 2026-12-17 — боевой Stripe (манор: дашборд и read-only Workbench, агрегаты)

- Домены кошельков: в live один — `web.aura-app.cc`, Enabled, Apple Pay включён. HTML-заглушка SPA на пути
  `.well-known` не мешает: регистрация домена в Stripe её не требует.
- Вебхук «Aura BFF prod» (`/webhooks/stripe`, API `2026-10-28`) — 11 событий: `charge.dispute.created`,
  `charge.dispute.funds_reinstated`, `charge.dispute.funds_withdrawn`, `charge.refunded`,
  `checkout.session.async_payment_failed`, `checkout.session.async_payment_succeeded`, `checkout.session.completed`,
  `checkout.session.expired`, `refund.created`, `refund.failed`, `refund.updated`. `payment_intent.payment_failed` и
  `charge.failed` не подписаны. За неделю 17 доставок, 0 ошибок.
- Способы оплаты по умолчанию: Cards, Apple Pay, Google Pay, Link; остальные выключены.
- **Главное: с 15.12 00:00 UTC в live нет ни одного PaymentIntent.** 0 событий `payment_intent.created`,
  `payment_intent.payment_failed`, `charge.failed`, `review.opened`, `radar.early_fraud_warning.created`. Событий
  `checkout.session.expired` / `completed` — 12: ровно 12 строк `stripe_top_ups` (6 людей + 6 тестовых номеров),
  все `CANCELLED`. Сессия Checkout создаёт PaymentIntent только при `confirm`, отказ карты дал бы PI и
  `charge.failed`. **Никто не дошёл до отправки оплаты**: ни отказа карты, ни Radar, ни 3DS. Обрыв — до нажатия
  Pay, либо Pay не прошёл проверку формы на клиенте (это будет `PayErrorForm` части A).
- Radar: блоков и ревью нет.
- Браузер: все 3 старта в снимке лога BFF — встроенный браузер Facebook; iOS / Android не разобрать.

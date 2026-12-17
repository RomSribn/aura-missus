# AURAT-0291-007 — Часть A: шаги оплаты в пиксель

Дата: 2026-12-17. Коммит aura-web `433efcc` на `feature/AURAT-0291-web-checkout-dropoff` (от develop `566e56b`).

## Что сделано

Custom events пикселя Meta, как воронка квиза (`AURAT-0282`): только имя, без суммы, id и данных человека, каждое
один раз за загрузку страницы (`trackPixelCustom`), только при `AD_MEASUREMENT_ON` и запущенном пикселе.

| Событие | Когда |
|---|---|
| `PayWalletsApple` / `PayWalletsGoogle` / `PayWalletsLink` / `PayWalletsOther` | ряд кошельков Stripe ответил (`onReady` → `availablePaymentMethods`); **каждый** найденный — своё событие |
| `PayWalletsNone` | кошельков нет, ряд не загрузился, или 8 с тишины (`WALLETS_WAIT_MS`) |
| `PayInAppBrowser` | вместе с `PayWallets*`, если UA — встроенный браузер FB / IG |
| `PayCardForm` | открыт шаг «Payment» (форма карты) |
| `PayPressWallet` / `PayPressCard` | нажатие, после которого попытка началась (согласие есть, сессия жива) |
| `PayErrorDeclined` | Stripe: `paymentFailed` с `declineCode` — банк отказал |
| `PayErrorFailed` | `paymentFailed` без `declineCode` — чаще всего 3DS не пройден |
| `PayErrorForm` | ошибка без кода — форма неполна / неверна, оплата не отправлялась |

Отклонения от спеки `005` (по смыслу те же): кошельки — каждый найденный, а не первый (видно и Apple Pay, и Link);
ошибки названы по тому, что реально отдаёт Stripe (`declineCode` есть / нет / без кода), вместо Card / Auth / Other.

## Файлы

- `shared/lib/browser/platform.ts` — `isInAppBrowser(userAgent)` (перенесён из web push), экспорт из `@/shared`;
  `features/notifications/web-push/lib/support.ts` использует его.
- `shared/lib/browser/meta-pixel.ts` — тип `PixelCustomEvent` = квиз + оплата; `trackPixelCustom` экспортирован.
- `features/pay/lib/pay-steps.ts` — `walletsOf`, `refusalOf` (чистые).
- `features/pay/model/ad-events.ts` — `adWalletsShown`, `adCardForm`, `adPayPressed`, `adPayRefused`.
- `features/pay/model/use-card-checkout.ts` — `walletsKnown(wallets[])`, событие «нет» по таймауту ожидания
  (один раз на сессию), `confirm(way, …)`, события нажатия и отказа, `PayCardForm` в `openPayment`.
- `features/pay/model/use-stripe-checkout.ts`, `features/pay/ui/card-elements.tsx` — передают способ и список кошельков.
- Тесты: `shared/lib/__tests__/platform.test.ts`, `features/pay/lib/__tests__/pay-steps.test.ts`,
  `features/pay/model/__tests__/ad-events.test.ts`, `app/__tests__/pay-steps.test.tsx` (шторка Top up: кошельки,
  нет кошельков, тишина ряда, форма → Pay → отказ, кошелёк); в мок пикселя `trial-extension.test.tsx` добавлен
  `trackPixelCustom`.

## Проверка

`npm run lint` — чисто; `npm run typecheck` — чисто; `npm test` — 201 файл, 3209 тестов, зелёные (один раз упал
`profile.test.tsx` «Notifications: the offers switch» под нагрузкой — отдельно 2/2 зелёный, полный повтор зелёный,
к задаче не относится); `npm run build` — собрано. Строк для людей нет — переводы не нужны.

## Как читать на проде

Events Manager → пиксель → custom events `Pay*` за сутки, рядом `InitiateCheckout`, `Purchase` и пробы (BFF).
Пиксель считает людей-страницы (раз за загрузку), не попытки.

Дальше: ревью манора → прод A по слову владельца; затем B и C.

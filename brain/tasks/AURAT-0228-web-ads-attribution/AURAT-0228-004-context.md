# AURAT-0228-004 — context

Date: 2026-12-07. Код — aura-web develop `c1a5d23`, `@aura/contracts` v0.35.0.

## Что есть в коде

- **Env.** `shared/config/env.ts` — единственный читатель `VITE_*`; флаги сборки как константы
  (`PSP_ENABLED`, `PSP_FAKE`) — Vite их инлайнит, выключенная ветка выпадает из бандла.
  `deploy/web/build.sh` уже проверяет бандл на запретный маркер (`aura.fake-psp`).
- **CSP.** `deploy/web/headers.conf`, плейсхолдеры `@BFF_ORIGIN@` заполняет `build.sh`;
  `app/__tests__/headers.test.ts` проверяет. Доменов Meta нет. `img-src https:` уже открыт.
- **Подвала у сайта нет.** `AppLayout` = шапка + `<main>` + `DialogHost`. Ссылки Terms / Privacy /
  Refunds — только в `/me` (раздел Legal, `pages/me/ui/me-sections.tsx`), в окне входа и в шторке
  оплаты. Гость в `/me` видит GuestGate — значит «Cookie settings» в `/me` гостю недоступна.
- **Диалоги.** Один `<Sheet>` на всё, реестр `app/config/dialogs.ts`, один диалог за раз.
- **`/#ask`.** `ASK_ANCHOR`, `paths.home({ ask })`; `useAskQuestion` (features/ask-question) по
  `#ask` скроллит к полю, фокусирует, «звенит» и снимает якорь, сохраняя `search`. Тема —
  чипы `AdvisorCategory` = `LOVE | TAROT | PSYCHIC` (+ «All»), стартует из `initial.topic`.
  `HomeSearch` знает только `ask`; параметров у Home нет.
- **Вход.** `confirmSignInCode` (`shared/api/firebase.ts`) — `signInWithCredential`, результат
  (`isNewUser`) сейчас выбрасывается. BFF-вызова «вход» как такового нет: пользователь
  появляется в BFF на первом запросе с токеном; потом `GET/PATCH /v1/me` (шаг имени).
- **Оплата картой.** `features/pay`: `paymentId` (uuid) — ключ попытки,
  `POST /v1/wallet/top-ups/card` (`CardTopUpRequest`: `paymentId`, `amountMinor`, `returnPath`,
  `ui`, `termsConsent`); сессия Elements открывается на первой галочке Terms, новая сумма — новая
  попытка (новый `paymentId`). Зачисление — `settleTopUp` (`credited`), в т.ч. возврат на
  `/checkout?payment=`.
- **Точка «гость нажал оплату»** — в `widgets/book-sheet/model/use-book-sheet` (AURAT-0226 §5).
- **Образец версионных текстов согласия** — `entities/session/config/consent.ts` (`satisfies`)
  + пины на 24 языка (`config/__tests__/consent-pins.test.ts`), версии — в `@aura/contracts`.

## BFF / контракты

- `AURAT-0227` на 07.12 — шаги 001–002, спеки нет. В скоупе BFF: источник (UTM, `fbclid` → `fbc`,
  `fbp`, первая страница, время), согласие (Accept / Reject, версия, время), CAPI с общим
  `event_id` (Purchase — `paymentId`). Какой вызов несёт «вход» и как дедуплицируется
  CompleteRegistration — не решено; веб описывает свои потребности в спеке (§7).

## Meta Pixel — что важно для нас

- Стандартный сниппет — inline-скрипт; у нас CSP без `unsafe-inline` для script → очередь `fbq`
  создаём в своём коде, `fbevents.js` грузим тегом с `connect.facebook.net`.
- По умолчанию пиксель сам ловит клики по кнопкам и метаданные страницы (`autoConfig`) и сам шлёт
  PageView на `pushState` — выключаем: `fbq('set', 'autoConfig', false, id)`,
  `fbq.disablePushState = true`; PageView шлём сами.
- «Automatic advanced matching» (пиксель читает поля форм — у нас поле телефона) — настройка
  датасета в Events Manager; выключает владелец.
- Отзыв: `fbq('consent', 'revoke')`; куки `_fbp` / `_fbc` — первая сторона, удаляем сами.

## Противоречий нет. Открытое — в спеке: подвал, точка InitiateCheckout, форма контракта.

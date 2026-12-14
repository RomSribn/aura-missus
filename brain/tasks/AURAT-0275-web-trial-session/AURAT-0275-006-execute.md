# AURAT-0275-006 — Код веба пробы готов (не закоммичен)

Дата: 2026-12-14. Слот `slave-1`, ветка `feature/AURAT-0238-web-quiz-funnel`: проба выходит вместе с квизом
(`AURAT-0238-009`). Всё лежит в staged, коммитов нет. Коммит делается только по слову владельца после
`review-slave`.

Объём: §1, §5 и §16 спеки `AURAT-0273-002` и шаги `AURAT-0275-001…005`.

## Контракт

Источник — ветка `feature/v0.45.0-trial-session` в локальном `aura-contracts`. Тега ещё нет, поэтому типы
временные: они лежат у API-сегментов с пометкой `TEMPORARY (AURAT-0275)` и указанием, на что их заменить
после бампа.

- `entities/session/api/trial-contract.ts`:
  - `SessionTrial`, `TrialSession`, `TrialSessionsResponse`, `TrialBookSessionResponse`;
  - `TrialSessionPricing` — блок с `trial: true`;
  - `trialBookingFields`;
  - коды `TRIAL_UNAVAILABLE` и `TRIAL_NOT_STARTED`.
- `entities/wallet/api/wallet-api.ts`: `FreeTrial` и `wallet.trial`.
- `features/pay/api/card-top-up-api.ts`: `TrialCardTopUpRequest` с `termsConsentSessionId`, который
  добавляется после `CardTopUpRequest.parse`.
- `entities/message/lib/marker.ts`: wire-маркер `trial_unanswered`.
- Разрыв в сокете: `WsServerEvent` выбрасывает `trial`. Поэтому если `sessionUpdated` приходит без поля,
  а в кэше лежит проба, кэш инвалидирует `Session`. Если проба закончилась, инвалидируются `Pricing` и
  `Wallet` (файл `session-cache.ts`).

## Что сделано

- **Вход сначала («Везде сначала вход»).**
  - `useOpenBookSheet` для гостя (и для человека без имени) открывает вход. После входа человек
    возвращается на страницу, которая открывает ту же шторку: `/match?book=`, `/start/result?book=` или
    профиль `?book=1&slot=` (`lib/return-to.ts`).
  - Время на кнопке профиля передаётся как `shown`: ссылка не умеет сказать «самое раннее».
  - Решение «кому нужен вход» вынесено в `entities/user` (`useSignInStart`), им пользуется и `require-auth`.
  - У входа новая причина `trial`: «Log in to start your free reading».
- **Цена.**
  - `pricing?trial=1`; блок пробы отделяется от платных (`trialBlock`), поэтому старые потребители цены
    не меняются.
  - Пробу видно, если цена её даёт. Когда кошелёк загружен, нужно ещё `wallet.trial.active`.
- **Шторка.**
  - Блок пробы стоит первым и выбран по умолчанию («Free», «3 minutes, free trial»).
  - Итог: «Free», «starts with the first reply · one free trial per person».
  - Без ценника. Вместо оплаты — `TrialActions`:
    - коробка Terms;
    - кнопка «Start free 3 minutes» / «Book free 3 minutes», которая ждёт отметки в коробке;
    - строка «Nothing to pay now · 50% off if you extend».
  - `useTrialStart` бронирует с `trial: true`, `termsConsent`, `expectedCostMinor: 0`. Один ключ на
    попытку; при неизвестном исходе ключ сохраняется.
  - Ответ 409 `trial_unavailable` даёт строку ошибки и перечитывает `Pricing` и `Wallet`, после чего
    шторка показывает обычные блоки.
- **Баннер в чате.**
  - Пока проба ждёт ответа: сливовая карточка «Your 3 free minutes start with Mia’s first reply». Отсчёта
    нет, «near end» нет.
  - После ответа отсчёт идёт с `clockStartedAt`, eyebrow «Free trial».
- **Продление.**
  - Пока проба ждёт ответа, продлевать нечего (`AURAT-0275-004`): нет кнопки Extend в шапке и нет полосы.
  - С первой секунды отсчёта видна полоса продления. Если у блока скидка `first_session`, в ней строка
    «−50% welcome offer · one time».
  - Шторка продления пробы не показывает свою коробку Terms: карта отправляет `termsConsentSessionId`.
  - На 400 `consent_required` коробка возвращается.
  - На 409 `trial_not_started` (и при продлении, и в карте) сессии перечитываются.
- **Чат.**
  - Маркер `trial_unanswered` выводит строку с извинением: проба снова ваша.
  - Если последняя сессия с советником — закончившаяся проба, в конце треда появляется карточка
    `TrialAfterCard`:
    - `unanswered` — «Your free trial is yours again» и «Start free reading»;
    - `used` / `no_show` с действующим welcome offer — «Your 50% off is waiting» и «Book a session».
- **Квиз.**
  - На интро купон «Free · First 3 minutes free · Then 50% off your first session».
  - На результате только «First 3 minutes free» и кнопка «Start free reading», без цены
    (`AURAT-0275-002`).
- **Строки.** Все новые ключи переведены на 24 языка. Затронуты 8 пространств: session, book-session,
  pay, auth-by-phone, start-result-page, start-page, extend-session, message.

## Тесты и проверки

- **Новые тесты:**
  - `trial.test.ts`, `return-to.test.ts`;
  - случаи пробы в `live-session.test.ts`;
  - `trialUnanswered` в `marker.test.ts`, `trial_not_started` в `failure.test.ts`;
  - `welcomePct` в `nudge.test.ts`, `termsConsentSessionId` в `card-provider.test.ts`;
  - `pages/start-result/.../locales.test.ts`: подпись `bookLabel` начинается с видимой метки;
  - путь пробы в `quiz-funnel.test.tsx`: купон → «Start free reading» → вход → шторка → Terms → POST с
    `trial: true`.
- **Переписаны под «сначала вход»:** `guest-funnel.test.tsx` (7 сценариев), Book гостя на `/match` в
  `home.test.tsx`, `use-gate.test.tsx`.
- **Проверки:**
  - `npm run lint` — чисто, включая steiger;
  - `npm run typecheck` — чисто;
  - `npx vitest run` — 175 файлов, 2846 тестов, всё зелёное;
  - `npm run build` — собирается. Предупреждение о чанке `index` больше 500 kB — это предупреждение,
    а не ошибка.

## Отступления и вопросы владельцу (собраны в конец, работу не держат)

1. **Три касания вместо двух.** Продление пробы картой: Extend → шторка → кошелёк. Коробку Terms мы
   убрали, но Express Checkout прямо в полосе (два касания) не делали. Это отдельный шаг, если он нужен.
2. **Terms обязательны для старта пробы.** Это наше решение (В4): согласие идёт с бронью и
   засчитывается картой при продлении.
3. **Запасной путь «гость в шторке» из `AURAT-0226` сохранён.** Кнопка оплаты в шторке у гостя по-прежнему
   открывает вход. Сейчас гость до шторки не доходит, путь оставлен как защитный. Механизм «цена гостя
   против цены человека» (`booking-quote`) теперь фактически не срабатывает, его можно убрать отдельной
   чисткой.
4. **Кнопка Book профиля и чата для гостя.** Вход называет пробу («start your free reading») только из
   результата квиза. В остальных местах — «Log in to book your session», потому что кошелька гостя нет,
   а цену советника на этих экранах не читаем ради одной фразы.
5. **Карточка после пробы стоит в конце треда, а не на месте маркера.** Её показывают, пока нет живой
   или будущей сессии с советником.
6. **Мост в сокете временный.** После тега `v0.45.0`: бамп отдельным коммитом, временные типы заменить
   на контрактные и убрать `lacksTrialField` вместе с инвалидацией.

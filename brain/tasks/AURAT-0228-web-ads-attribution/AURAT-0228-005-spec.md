# AURAT-0228-005 — spec

Type: task (без нового feature-файла; AURAF-0020 — строка скоупа; источник AURAI-0015 §4, §8–10,
«Задачи после решений» п. 4). Status: **v2 — ревью координатора (manor-1d) учтено (007); ждёт «да»
владельца; подвал решён (§3)**.
Пара: BFF + контракты — `AURAT-0227` (aura-bff-manor, slave-2), `@aura/contracts` v0.36.0.

## Цель

Реклама Meta ведёт на `/#ask`. Веб спрашивает согласие у всех (D1 = W1) и только после «Accept»:
грузит пиксель Meta, шлёт ему события воронки с тем же `event_id`, что у Conversions API в BFF, и
запоминает первое касание (UTM, `fbclid`), которое вместе с флагом согласия уходит в BFF. Плюс
ссылка под креатив `/?topic=<тема>#ask`. Всё за флагом сборки, выключено по умолчанию.

## 1. Флаг сборки и env

- `VITE_META_PIXEL_ENABLED` (`true` / `false`, по умолчанию `false`) — константа
  `META_PIXEL_ENABLED` в `shared/config/env.ts`, как `PSP_ENABLED`: Vite инлайнит, выключенная
  ветка (баннер, строка ссылок на Home, пиксель, сбор UTM) выпадает из бандла.
- `VITE_META_DATASET_ID` — ID датасета (пикселя), цифры. Флаг включён без ID — сборка падает на
  валидации env (как пара ключей Firebase). ID не секрет.
- `deploy/web/build.sh`: при выключенном флаге бандл не должен содержать `connect.facebook.net`
  (проверка как у `aura.fake-psp`).
- **Флаг выключен = сайт как сегодня**: ни баннера, ни строки ссылок на Home, ни записи на устройство, ни
  новых полей в запросах к BFF.
- Прод (Coolify) — флаг выключен, пока не опубликована новая Privacy §12 (тексты — координатор).
  web-dev — включается, когда владелец даст ID датасета.

## 2. Баннер согласия (всем, при первом визите)

- Плашка внизу экрана, **не модальная**: сайт под ней работает, но пока выбора нет — ничего не
  пишется и пиксель не грузится (прокрутка и клики — не согласие). На телефоне — над таб-баром и
  панелью действий; открытый диалог (scrim) её перекрывает. Не показывается на `/psp-sandbox`.
- Текст + ссылка на Privacy, кнопки **«Accept» и «Reject» — один вариант кнопки, один размер,
  рядом**; «Settings» — кнопка-ссылка рядом. Слова `ads-v1` (en, правка координатора; финальные —
  после «да» владельца):
  - заголовок: «Cookies on Aura»
  - текст: «We use only what the site needs to work. With your OK, we'll also use Meta's pixel to
    see which of our ads bring people to Aura — it sets cookies and tells Meta when you visit, sign
    up and pay. You can change your mind any time in Cookie settings.»
  - «Accept» · «Reject» · «Settings» · «Privacy Policy» → `https://aura-app.cc/privacy/#s12`
    (новый ключ `LEGAL_URLS.privacyCookies`; якорь на сайте есть)
- **«Settings»** открывает шторку «Cookie settings» (`<Sheet>`, через dialog host):
  - «Strictly necessary» — «Keep you signed in, protect payments and remember your language and
    this choice.» — «Always on» (выключатель неактивен, `role="switch"`, `aria-checked="true"`,
    `aria-disabled`);
  - «Ad measurement (Meta)» — «Meta's pixel sets cookies. The pixel and our server tell Meta about
    your visit, sign-up and payments, with your IP address, browser and a hashed copy of your phone
    number, so we can see which ads work.» — выключатель, **по умолчанию выключен**;
  - «Save choices». Закрыть без сохранения — выбора нет, баннер остаётся.
- Английские тексты `banner.body` и описания `ads` — в контракте (`@aura/contracts` v0.36.0) при
  версии `ads-v1`; веб сверяет свой `en` с ними тестом, переводы на 24 языка — пины веба.
- Выбор хранится в `localStorage` (`aura.ad-consent`: версия, да/нет, время) — это строго
  необходимая запись (помнить отказ), согласия не требует. Баннер снова — если изменилась версия
  текста или прошло 12 месяцев.
- **Версия текста** — литерал из `@aura/contracts` (`AURAT-0227`, напр. `ads-v1`), как
  `booking-v1`: слова баннера и шторки пинятся тестом на 24 языках
  (`…/config/__tests__/ad-consent-pins.test.ts`); новые слова — новая версия, не правка на месте.
- Передумать: **«Cookie settings»** в строке в конце Home (§3) и в `/me` → Legal — та же шторка.
- Отзыв (было «да», стало «нет»): `fbq('consent', 'revoke')`, удалить куки `_fbp` / `_fbc` —
  **и с хоста, и с `.aura-app.cc`** (пиксель ставит их на домен), и сохранённое первое касание;
  вошедшему — отправить `rejected` в BFF (§7).

## 3. Где передумать — **решение владельца (2026-12-07): строка в конце Home**

Полного подвала нет (владелец: дизайн заточен под телефон). Вместо него:

- **Одна строка в самом конце содержимого Home** — «Terms · Privacy · Cookie settings», мелким
  текстом `--ink-2`, после последнего блока страницы (на телефоне — над таб-баром, в обычном
  потоке страницы). Только на Home; навигация (шапка, таб-бар) и другие страницы не меняются.
- «Cookie settings» открывает ту же шторку, что «Settings» в баннере.
- У вошедшего — ещё строка «Cookie settings» в `/me` → Legal (рядом с Terms, Privacy, Refunds).
- **Глубокая ссылка `/#cookie-settings`** (координатор, 2026-12-07; на неё сошлётся Privacy §12 —
  отозвать так же легко, как дать, GDPR ст. 7(3)). По образцу `#ask`: открывает шторку Cookie
  settings поверх Home и снимает якорь (повторная ссылка снова работает; Back закрывает шторку, как
  любой диалог). И гостю, и вошедшему; выбора ещё нет — баннер остаётся под scrim'ом. Якорь —
  константа `COOKIE_SETTINGS_ANCHOR` и `paths.home({ cookieSettings: true })` в
  `shared/config/routes.ts`. Флаг выключен — якорь ничего не делает, просто Home. Дизайн не
  меняется.
- Всё — только при включённом флаге; без флага Home как сейчас.

## 4. Пиксель Meta

- Грузится **только при согласии** и только в собранной с флагом версии: свой код создаёт очередь
  `fbq` (без inline-скрипта — CSP), тег `https://connect.facebook.net/en_US/fbevents.js`,
  отдельный чанк. Ошибка загрузки (блокировщик, встроенный браузер) ничего не ломает.
- `fbq('set', 'autoConfig', false, id)` — без автособытий по кликам; `fbq.disablePushState = true` —
  PageView шлём сами. Ни телефона, ни uid, ни `external_id`, ни текста вопроса в параметрах
  (правило 5).
- **Владельцу в Events Manager:** выключить «Automatic advanced matching» у датасета — иначе
  пиксель читает поля форм (у нас поле телефона). Хэш номера Meta получит из CAPI BFF.

### События

| Событие | Когда | `eventID` | Параметры |
|---|---|---|---|
| PageView | первая загрузка и смена пути — **только публичные страницы воронки**: `/`, `/advisors`, `/advisors/:id`, `/match` (рекомендую; `/chats`, `/sessions`, `/booked`, `/me`, `/daily`, `/checkout` — нет). При «Accept» — сразу для текущей страницы | — | — |
| CompleteRegistration | ответ `POST /v1/me/ad-attribution` (§7) с `completeRegistrationEventId` не `null` — новизну аккаунта решает BFF; после AURAT-0226 это вход на «Pay» в шторке Book | `completeRegistrationEventId` из ответа BFF (CAPI — с тем же id) | — |
| InitiateCheckout | BFF ответил 200 на старт **новой** попытки пополнения картой (`POST /v1/wallet/top-ups/card`), один раз на `paymentId` — та же точка, где BFF шлёт CAPI (решено на ревью) | `paymentId` | `value`, `currency: 'USD'` (сумма пополнения) |
| Purchase | пополнение картой `credited` (шторка Book, Top up, возврат на `/checkout?payment=`), один раз на `paymentId` | `paymentId` | `value` = `amountMinor / 100`, `currency: 'USD'` |

Смена блока в шторке = новая сумма = новая попытка = ещё один InitiateCheckout — принято.
Гость, нажавший «Confirm & pay» до входа, — не InitiateCheckout (`paymentId` ещё нет); это шаг
воронки — задача 5 (`AURAT-0127`).

## 5. Первое касание (UTM, `fbclid`)

- При загрузке страницы веб **держит в памяти** (не на устройстве) `utm_source`, `utm_medium`,
  `utm_campaign`, `utm_content`, `utm_term`, `fbclid` из адреса, путь входа (только `pathname`) и
  время. UTM обрезаются до 100 символов. `fbclid` **не обрезается**: длиннее 900 символов —
  отбрасывается (обрезанный Meta не сопоставит; `fbc` в контракте — до 1024).
- После «Accept»: если сохранённого касания нет — пишется это (`localStorage`
  `aura.first-touch`, срок 90 дней, как у `fbc`). Есть — не перезаписывается (первое касание).
  Без UTM тоже пишется (органический вход — тоже факт).
- В касании `fbclid` хранится как `firstTouch.fbc` = `fb.1.<firstVisitAt, мс>.<fbclid>` (формат
  Meta, поле контракта). Текущие `fbc` / `fbp` (верх тела) — куки `_fbc` / `_fbp` пикселя; нет
  `_fbc`, а в памяти есть `fbclid` этого визита — `fbc` собирается так же.
- «Reject» / отзыв — касание и куки удаляются; в BFF ничего, кроме флага «нет».

## 6. `?topic=` у `/#ask`

- `/?topic=love#ask` (`love` / `tarot` / `psychic`, регистр не важен) — на Home выбран чип темы, поле
  в фокусе и «звенит», как сейчас по `#ask`. Неизвестное значение игнорируется.
- Тема из ссылки важнее темы из прошлого вопроса (`initial`); текст вопроса не трогается.
- `HomeSearch` + `parseHomeSearch` + `paths.home({ ask, topic })` — в `shared/config/routes.ts`
  (правило 1). Флагом не закрывается — это просто ссылка.

## 7. Что веб шлёт в BFF — контракт AURAT-0227 (`@aura/contracts` v0.36.0)

Контракт задаёт BFF; веб строит тело из него и парсит ответ его схемой (правило 6).

- **`POST /v1/me/ad-attribution`**, тело `AdAttribution`:
  `{ consent: { version: 'ads-v1', decision: 'accepted' | 'rejected', language, decidedAt },
  firstTouch?: { utmSource?, utmMedium?, utmCampaign?, utmContent?, utmTerm?, fbc?, landingPath,
  firstVisitAt }, fbc?, fbp? }`. `language` — язык, на котором человек видел баннер / шторку.
- **Ответ:** `{ completeRegistrationEventId: uuid | null }` — не `null` → пиксельный
  CompleteRegistration с этим `eventID` (§4).
- **Когда звать:**
  1. сразу после входа — если выбор уже сделан; выбора нет — не звать;
  2. при каждом выборе вошедшего — в баннере, в Cookie settings, при отзыве.
- **При `rejected`** уходит только `consent` — без касания, `fbc`, `fbp`.
- **`CardTopUpRequest.adAttribution`** — то же тело, только у новой попытки (новый `paymentId`),
  и только если выбор сделан.
- Ошибка этих вызовов не ломает ни вход, ни оплату (тихо, без повторов в цикле); BFF со своей
  стороны не роняет старт оплаты из-за битого `adAttribution`.
- Поднять `@aura/contracts` до v0.36.0 — отдельный коммит. Пока тега нет — баннер, пиксель,
  `?topic=` и CSP делаются, отправка в BFF подключается последней.

## 8. CSP (`deploy/web/headers.conf`)

- Только при включённом флаге (`build.sh` заполняет плейсхолдеры, выключен — пусто):
  `script-src https://connect.facebook.net`; `connect-src https://www.facebook.com
  https://connect.facebook.net`; `img-src https:` уже есть (`www.facebook.com/tr`). Точный список
  сверю с документацией Meta при исполнении.
- `app/__tests__/headers.test.ts` — обе сборки.

## 9. Где это в коде (FSD)

- `shared/config/env.ts` — флаг и ID; `shared/config/routes.ts` — `?topic=`.
- `shared/lib/meta-pixel/` — загрузчик и `track()` (без React, ничего не делает без согласия).
- `shared/model/ad-consent` — выбор, его версия, подписка (`useSyncExternalStore`); первое
  касание и `fbp` / `fbc` — `shared/lib/attribution/`. В shared, потому что читают и `features/pay`,
  и `features/auth-by-phone`.
- `features/cookie-consent` — баннер, шторка «Cookie settings», строки (24 языка).
- `app` — хост баннера, PageView по маршрутам; `pages/home` — строка ссылок в конце;
  `pages/me` — строка «Cookie settings».
- `features/pay` — InitiateCheckout / Purchase и `adAttribution` в `CardTopUpRequest`.
- `POST /v1/me/ad-attribution` — эндпоинт в `features/cookie-consent/api` (`injectEndpoints`);
  вызов после входа и CompleteRegistration — в `app` (там, где сессия аккаунта,
  `app/session/use-account-session`), при выборе — в `features/cookie-consent/model`.

## 10. Строки (24 языка, в этой задаче)

Новые: баннер (заголовок, текст, Accept, Reject, Settings, Privacy Policy, `aria-label` региона),
шторка (заголовок, две категории с описаниями, «Always on», Save choices), строка ссылок в конце
Home (Terms, Privacy, Cookie settings), строка в `/me`. Слова баннера и шторки — версия `ads-v1`, пины.
Тексты Privacy §12 — координатор, не здесь.

## 11. Тесты (Vitest)

- Флаг выключен: нет баннера, строки ссылок на Home, записи в `localStorage`, тега пикселя.
- Первый визит: баннер; до выбора — ни `fbq`, ни записи касания.
- Accept → пиксель загружен, PageView для текущей публичной страницы; касание записано (UTM из
  адреса первой страницы, даже если человек успел уйти с неё).
- Reject → пикселя нет, касания нет, баннер не возвращается после перезагрузки; возвращается при
  новой версии и через 12 месяцев.
- Settings: выключатель по умолчанию выключен; Save с выключенным = Reject.
- Отзыв: `consent revoke`, куки удалены с хоста и с `.aura-app.cc`, касание удалено, `rejected` в
  BFF у вошедшего.
- `ad-attribution`: после входа — только если выбор есть; `rejected` — только `consent`; ответ с
  id → CompleteRegistration с этим `eventID`, `null` → события нет; ошибка BFF не ломает вход.
- `CardTopUpRequest.adAttribution` — только у новой попытки; InitiateCheckout — один на
  `paymentId`, после 200; Purchase — один раз на `paymentId` (повторный `/checkout?payment=` не
  дублирует).
- `fbclid` длиннее 900 символов отбрасывается, короче — целиком; UTM обрезаются до 100.
- PageView — только на публичных путях.
- `?topic=`: чип выбран, мусор игнорируется, ссылка важнее `initial`.
- `/#cookie-settings`: открывает шторку над Home у гостя и у вошедшего, якорь снят, повторная
  ссылка открывает снова; флаг выключен — шторки нет, просто Home; `paths.home({ cookieSettings })`.
- Пины слов `ads-v1` на 24 языках; i18n-тесты; `headers.test.ts`; проверка бандла в `build.sh`.

## 12. Проверка после мёржа (манор, web-dev)

- Владелец заранее: датасет (пиксель) в Meta, домен в Meta Business, «Automatic advanced matching»
  выключен; ID датасета — в Coolify web-dev, флаг включён.
- Events Manager → Test events: PageView, CompleteRegistration (новый номер), InitiateCheckout,
  Purchase (Stripe sandbox) — и пары с CAPI BFF сведены по `event_id`.
- «Automatic advanced matching» у датасета выключен; в Test events у PageView нет полей формы.
- **Встроенный браузер Instagram и Facebook** (реальный телефон, ссылка из сообщения / поста):
  баннер виден и нажимается, после Accept пиксель грузится, `_fbc` из `fbclid`, оплата проходит.
- Reject — в сети ни одного запроса к `facebook`.

## Чего не делаем

- Тексты Privacy §12 и публикация (координатор, задача 2); на прод — только вместе с ними.
- События шагов воронки (задача 5, `AURAT-0127`), TikTok / Google (D4).
- Согласие на других доменах (`aura-app.cc` — статический сайт, не этот репо).
- Global Privacy Control / «Do Not Track» — не трактуем (можно отдельной задачей).

## Ревью координатора (007) — итог

1. Подвал — координатор рекомендовал A; владелец выбрал **строку в конце Home + `/me`** (§3).
2. InitiateCheckout — старт новой попытки, один на `paymentId` (§4).
3. Контракт BFF v0.36.0 принят (§7); свои `registrationEventId` / `isNewUser` убраны.
4. PageView только на публичных страницах — да.
5. Тексты `ads-v1` — правка координатора внесена (§2); финальные — после «да» владельца.

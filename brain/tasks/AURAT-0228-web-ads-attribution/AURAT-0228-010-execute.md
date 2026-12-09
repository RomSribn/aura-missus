# AURAT-0228-010 — execute (часть без контракта)

Дата: 2026-12-07 · slave-2 · `feature/AURAT-0228-web-ads-attribution`

Сделана вся часть спеки `005`, которая не ждёт `@aura/contracts` v0.36.0
(AURAT-0227). Тег v0.36.0 на сегодня не выпущен (ни локально, ни на origin) —
вызовы BFF и `CardTopUpRequest.adAttribution` будут отдельным шагом после
тега (см. «Открыто»).

## Проверки

- `npm run lint` (eslint + steiger) — чисто.
- `npm run typecheck` — чисто.
- `npm test` — 142 файла, 2412 тестов, всё зелёное.
- `npm run build` с флагом выкл. — в `dist` нет `connect.facebook.net`
  (баннер и строки в бандле есть, но не рендерятся: ветки под
  `META_PIXEL_ENABLED` выпадают, шторка не регистрируется в `DIALOGS`).
- Сборка с `VITE_META_PIXEL_ENABLED=true VITE_META_DATASET_ID=…` — проходит,
  пиксель и id в бандле.
- `deploy/web/build.sh`: флаг не `true|false` → отказ; флаг вкл. без
  dataset id (или не цифры) → отказ; флаг выкл., а в `dist` есть
  `connect.facebook.net` → отказ.

## Файлы

**Конфиг и сборка**
- `src/shared/config/env.ts` — `VITE_META_PIXEL_ENABLED` (по умолчанию `false`),
  `VITE_META_DATASET_ID` (цифры, обязателен при вкл.), `Env.metaDatasetId`,
  `META_PIXEL_ENABLED` — константа сборки.
- `src/shared/config/ads.ts` (новый) — флаг, dataset id, `AD_CONSENT_VERSION = 'ads-v1'`,
  сроки (согласие 365 дн., first touch 90 дн.), ключи `localStorage`.
- `src/shared/config/legal.ts` — `privacyCookies` (`/privacy/#s12`).
- `src/shared/config/routes.ts` — `?topic=` и `#cookie-settings` в `paths.home`,
  `parseHomeSearch`, `COOKIE_SETTINGS_ANCHOR`.
- `deploy/web/headers.conf` — плейсхолдеры `@META_SCRIPT_SRC@`, `@META_CONNECT_SRC@`.
- `deploy/web/render-headers.sh` (новый) — подставляет BFF и Meta
  (`script-src https://connect.facebook.net`; `connect-src https://www.facebook.com https://connect.facebook.net`)
  только при включённом флаге; `img-src https:` уже был.
- `deploy/web/build.sh`, `Dockerfile`, `.env.example`, `.env.development`.

**shared**
- `src/shared/lib/browser/landing.ts` — UTM (≤100), `fbclid` (не режется; >900 — отбрасывается),
  только pathname, `fbcOf` → `fb.1.<ms>.<fbclid>`.
- `src/shared/lib/browser/meta-cookies.ts` — чтение `_fbp/_fbc`, удаление на хосте и `.aura-app.cc`.
- `src/shared/lib/browser/meta-pixel.ts` — своя очередь `fbq` (без inline-скрипта под CSP),
  `autoConfig false`, `disablePushState`, `consent revoke/grant`, `eventID`.
- `src/shared/model/ad-consent.ts` — выбор (версия, решение, язык, время),
  first touch пишется **только после Accept** (до этого — в памяти), Reject стирает
  first touch, гасит пиксель, удаляет куки; повторный вопрос при новой версии или через год;
  приватное окно — выбор живёт на вкладку; выбор из другой вкладки виден через `storage`.
- `src/shared/model/dialog.ts` — диалог `cookie-settings`.

**features/cookie-consent** (новый слайс)
- Баннер: Accept и Reject одинаковые (`ghost`, равная ширина), Settings, ссылка на §12.
  На телефоне садится над таб-баром / action bar (`--consent-bottom`).
- Шторка Cookie settings: «Строго необходимые — всегда вкл.», «Измерение рекламы (Meta)» —
  переключатель, по умолчанию выкл., Save с выкл. = Reject.
- Строка «Terms · Privacy · Cookie settings».
- Строки на 24 языках; слова `ads-v1` (текст баннера и описание) запинены
  тестом `config/__tests__/ad-consent-pins.test.ts`.

**app / pages / pay**
- `app/ad-measurement/` — `startAdMeasurement` (landing в память до рендера),
  `useAdPageViews` (PageView только на home, match, advisors, advisor — через `handle.adPageView`;
  один раз на pathname), `useCookieSettingsLink` (`/#cookie-settings` → шторка, якорь снимается).
- `app/layouts/app-layout` — баннер, хуки; `app/config/dialogs.ts` — шторка только при флаге.
- `pages/home` — `?topic=<тема>` выбирает чип темы в Ask; строка ссылок в конце Home (только при флаге).
- `pages/me` — строка «Cookie settings» в Legal после Privacy (только при флаге).
- `features/pay/model/ad-events.ts` — `InitiateCheckout` после 200 `embedded` на старт
  карты, `Purchase` на `credited` — по одному на `paymentId`, `eventID = paymentId`,
  сумма в USD. `settleTopUp` теперь получает `{ paymentId, amountMinor }`.

**Тесты (новые)** — `landing`, `meta-cookies`, `meta-pixel`, `ad-consent`, `routes`, `env`,
`ad-consent-pins`, `ad-events`, `headers` (CSP в двух режимах), `app/__tests__/ad-measurement`
(баннер, Accept/Reject, Settings, Escape без решения, строка на Home, `/me`, `/#cookie-settings`,
PageView только на публичных, `?topic=love#ask`), `ad-measurement-off` (флаг выкл. — сайт как был).

## Решения по ходу

- «Строго необходимые» — текст «Always on», а не disabled-переключатель (спека §3):
  выключенный `role="switch"` скринридер читает как «недоступно», а не «всегда вкл.».
- Шторка регистрируется в `DIALOGS` только при флаге — иначе пиксель попал бы в бандл без флага.
- Модули пикселя/куки/лендинга лежат в `shared/lib/browser/` — порог Steiger на число модулей `shared/lib`.
- `CompleteRegistration` не шлётся с веба сам: его `eventID` приходит из ответа BFF
  (`completeRegistrationEventId`) — ждёт контракта.

## Открыто (после тега `@aura/contracts` v0.36.0)

1. Бамп контракта — отдельным коммитом.
2. `POST /v1/me/ad-attribution` (`injectEndpoints`, ответ через схему контракта):
   сразу после входа, если выбор есть, и на каждый выбор вошедшего (баннер, настройки, отзыв);
   нет выбора — нет вызова; rejected — только consent. Ответ `completeRegistrationEventId` ≠ null →
   пиксель `CompleteRegistration` с этим `eventID`. Ошибки не ломают вход.
3. `CardTopUpRequest.adAttribution` — только на новой попытке.
4. `AD_CONSENT_VERSION satisfies` версиям контракта; пины — сверка английских слов с контрактом.
5. NAVIGATION.md (баннер, строка, `?topic=`, `#cookie-settings`) — вне git, общий; правлю после «да».
6. Живая проверка на web-dev (спека §12) — после мёржа, когда владелец даст dataset и домен в Meta Business;
   in-app браузеры Instagram / Facebook.

# AURAT-0228-012 — обмен с BFF на контракте v0.36.0

Дата: 2026-12-08 · slave-2

Координатор (manor-1d): `@aura/contracts` v0.36.0 выпущен (main `3460ab9`, тег на
origin); BFF AURAT-0227 на нём (`22b9966`, ещё не в develop). Подключаю «Открыто»
из `010`.

## Сделано

1. **Контракт** — `package.json` → `github:RomSribn/aura-contracts#v0.36.0`, lock на
   `3460ab95`. При коммите — **отдельный коммит** (build rules, правило 6).
2. **Тело** — `shared/model/ad-consent.ts` → `adAttribution(): AdAttribution | null`:
   нет выбора или флаг выкл. → `null` (ничего не шлём); `rejected` → только `consent`;
   `accepted` → `consent` + `firstTouch` (UTM, `fbc` из `fbclid` и времени визита,
   `landingPath`, `firstVisitAt`) + `fbc` / `fbp` из кук (`fbc` — запасной из клика этого визита).
   Каждая часть проходит `safeParse` своей схемы контракта (`AdFirstTouch`, `AdFbc`, `AdFbp`),
   не прошедшая — не отправляется; всё тело — `AdAttribution.safeParse`, не прошло → `null`.
   `AD_CONSENT_VERSION = 'ads-v1' satisfies AdConsentVersion`. Из `shared` наружу больше не
   торчат `firstTouch` / `metaIds` — только `adAttribution`.
3. **`POST /v1/me/ad-attribution`** — `features/cookie-consent/api/ad-attribution-api.ts`
   (`injectEndpoints`; тело `AdAttribution.parse`, ответ `AdAttributionResponse.parse`).
   `model/use-send-ad-attribution.ts`:
   - `useSendAdAttribution` — шлёт, `completeRegistrationEventId` ≠ null →
     пиксель `CompleteRegistration` с этим `eventID`; null → события нет; ошибка — тихо, без повторов;
   - `useAdAttributionOnSignIn` — сразу после входа (`onIdentityChange` + статус `signed-in`),
     не при восстановлении сессии на загрузке, не при выходе; смонтирован в
     `app/session/use-account-session.ts`;
   - выбор вошедшего (баннер, Cookie settings, отзыв) — `useDecide` шлёт сразу.
4. **Оплата картой** — `features/pay/model/card-provider.ts`: `adAttribution` в
   `CardTopUpRequest` при каждом старте, если выбор есть. Повторный старт той же попытки
   (сессия переоткрыта) несёт его снова — BFF считает только новую попытку.
5. **Слова** — `ad-consent-pins.test.ts`: английские `banner.body`, `settings.ads.text`,
   `settings.ads.title` дословно равны `AD_CONSENT_TEXTS[version]`; ключи пинов =
   `AD_CONSENT_VERSIONS`; версия сборки — из них.

## Тесты

`use-send-ad-attribution.test.tsx` (после входа → POST с телом, id → CompleteRegistration,
null → нет; нет выбора → нет вызова; восстановленная сессия и выход → нет; 500 → тихо;
выбор вошедшего → POST, гостя → нет), `ad-consent.test.ts` (тело: нет выбора, accepted,
rejected, невалидная `_fbp` выпадает), `ad-events.test.ts` (поле в старте карты / без выбора нет),
`account-session.test.tsx` — теперь зовёт всех подписчиков `onIdentityChange`.

lint (eslint + steiger), typecheck — чисто; `npm test` — 143 файла, 2432 теста; сборка с
флагом выкл. — `connect.facebook.net` в `dist` нет.

## Дальше

Ревью владельца в IDE → коммиты (бамп контракта отдельно) → мёрж после BFF AURAT-0227 и
только по «да» владельца. NAVIGATION.md и живая проверка на web-dev (§12) — после мёржа.

## Ревью интеграции координатором (2026-12-08) — блокеров нет; правки читаемости и FSD

1. Выбор хранится и разбирается контрактной `AdConsent`; свой тип и схема удалены,
   `AdConsentDecision` — из `@aura/contracts`. Подмены версии в `adAttribution()` больше нет;
   выбор на старой версии даёт null (`isShownVersion` в `isCurrent`).
2. `clickFbc(landing)` в `shared/lib/browser/landing.ts` вместо трёх `fbcOf(…)`; `fbcOf` убран.
3. `shared/lib/browser/local-storage.ts` — `browserStorage`, `readStoredRaw`, `parseStored`,
   `readStored`, `writeStored`, `removeStored`; `shared/i18n/language-choice.ts` берёт
   `browserStorage` оттуда.
4. Один предикат `AD_MEASUREMENT_ON` (флаг и dataset) в `shared/config/ads.ts` — везде вместо
   `META_PIXEL_ENABLED`; `META_DATASET_ID` — строка, читается только при включённом.
   Сборка без флага по-прежнему без `connect.facebook.net`, с флагом — с ним.
5. `firstTouch()` / `metaIds()` приватные; тесты смотрят через `adAttribution()`.
6. `trackPixel(event, { value, eventId })` — валюта USD внутри; три вызова.
7. `AdAttribution.parse` в `query` эндпоинта убран (тело уже проверено); ответ разбирается.
8. `identityChanges` / `sentForChange` + комментарий про порядок событий.

Отдельной чисткой (не в этой задаче): `season-document.ts` и `use-catalog-view.ts` ходят в
`localStorage` напрямую — перевести на `local-storage.ts`.

lint (eslint + steiger), typecheck — чисто; `npm test` — 143 файла, 2432 теста.

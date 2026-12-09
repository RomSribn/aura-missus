# AURAT-0228-011 — ревью кода координатора и правки

Дата: 2026-12-07 · slave-2

## Ревью (manor-1d)

Блокирующих замечаний нет; lint (eslint + steiger) и typecheck координатор
прогнал сам — чисто. «Always on» вместо выключенного переключателя — принято.

Две просьбы:

1. **`_fbc` из запомненного `fbclid`.** Пиксель берёт `fbclid` из адреса только
   при `init`. Пришёл по рекламе, ушёл на `/match`, нажал Accept там — клика у
   событий пикселя нет. Перед `init`: если есть `landing.fbclid`, а `_fbc` нет —
   записать `_fbc = fbcOf(fbclid, firstVisitAt)` на зарегистрированном домене,
   `path=/`, 90 дней, `SameSite=Lax`, `Secure`; только после Accept; тест.
2. **Язык выбора — из `LANGUAGES`**, не сырой `i18n.language` (`en-GB` — 400 на
   `/me/ad-attribution`, а при старте оплаты BFF выбросил бы весь `adAttribution`).

## Сделано (обе — сразу, вторая не ждёт контракта)

1. `shared/lib/browser/meta-cookies.ts` — `writeClickCookie(value)`: домен —
   самый короткий родитель с ≥2 метками (`.aura-app.cc`; на `localhost` — сам
   хост), `path=/`, `max-age=7776000`, `SameSite=Lax`, `Secure` на https.
   `shared/model/ad-consent.ts` → `applyAdConsent`: при принятом согласии, если в
   этом визите был `fbclid` и `_fbc` нет — пишет куку, потом `startPixel`.
   Берётся `fbclid` только этого визита (в памяти), не старый first touch — как
   делал бы сам пиксель.
2. `AdConsentChoice.language: Language`, схема `z.enum(LANGUAGES)` (сохранённый
   выбор с чужим языком считается отсутствующим → баннер спросит снова);
   `useDecide` берёт `currentLanguage()` из `shared/i18n`.

Тесты: `meta-cookies` (атрибуты куки на `web.aura-app.cc` и `localhost`),
`ad-consent` (кука до пикселя; существующую `_fbc` не трогаем; без клика или
без «да» — ничего; язык `en-GB` — выбора нет).

lint, typecheck — чисто; `npm test` — 142 файла, 2418 тестов, всё зелёное.

## Дальше

Как в `010` → «Открыто»: после тега `@aura/contracts` v0.36.0 (ждёт «да»
владельца) — BFF, `CompleteRegistration`, сверка слов. Мёрж — по «да» владельца.

# AURAT-0280-005 — Веб: контекст

Date: 2026-12-15 · slave-1 · web develop `110a668`, BFF develop `a441959`, contracts `v0.46.0`.

## Источники

- `001-initial`, `002-privacy-prompt` (раздел «Что должно быть правдой в коде»).
- Код веба (W1, `AURAT-0228`):
  - `shared/model/ad-consent.ts` — выбор (`aura.ad-consent`, 12 мес. / версия `ads-v1`), landing в памяти,
    first touch (`aura.first-touch`, 90 дн.) пишется только при «accepted», `applyAdConsent()` стартует пиксель только
    при «accepted», `decideAdConsent()` при «rejected» — `revokePixel`, стирание first touch и cookies Meta,
    `adAttribution()` — null без выбора.
  - `shared/config/ads.ts` — флаг, версия, сроки, ключи.
  - `shared/lib/browser/meta-pixel.ts` — `startPixel` / `revokePixel` / `trackPixel` (молчит, если не стартовал).
  - `app/ad-measurement/*` — старт до рендера, PageView на маршрутах с `adPageView` при «accepted», ссылка
    `/#cookie-settings`.
  - `features/cookie-consent` — баннер (`shown = choice === null`), шторка (тумблер = «accepted»), отправка выбора в
    BFF при входе и при смене (`useSendAdAttribution`; CompleteRegistration — только с `eventId` от BFF).
  - `features/pay/model/ad-events.ts` — InitiateCheckout / Purchase с `eventId = paymentId`, без проверки выбора
    (молчат, пока пиксель не запущен).
  - `features/auth-by-phone/model/use-code-step.ts` → `shared/api/firebase.ts` `confirmSignInCode` — единственное
    место входа; результат `signInWithCredential` сейчас выбрасывается.
- BFF (`modules/ad-attribution/ad-attribution.service.ts`):
  - `record()` — регистрация засчитывается только при `accepted`: `claimRegistration` (пользователь создан ≤ 1 ч
    назад, `registrationEventId` ещё пуст) → `eventId` в ответ + задание CAPI `registration`.
  - `deliver()` любого события CAPI (registration / checkout / purchase) требует последнее решение `ACCEPTED`
    → без выбора CAPI не шлёт ничего.

## Выводы

- Без выбора веб в BFF ничего не шлёт → у BFF нет ни решения, ни регистрации → CAPI молчит. Значит, события из
  браузера в режиме «по умолчанию» не дублируются серверными.
- Тексты не меняются → строк и переводов нет (ключи `ads-v1` и пины остаются).
- Тесты `app/__tests__/ad-measurement*.test.tsx`, `shared/model/__tests__/ad-consent.test.ts`,
  `features/cookie-consent/model/__tests__/*` исходят из «баннер для всех» — их регион нужно задавать явно.
- Противоречий между `001`, `002` и кодом нет.

# AURAT-0228-007 — coordinator review

Date: 2026-12-07. Ревьюер — координатор aura-app-manor (`manor-1d`). Итог: спека принята с
правками → v2 (`005-spec.md` правлен на месте, пока кода нет). Код — только после «да» владельца;
«да» и ответ про подвал передаёт координатор.

## Ответы на вопросы

1. Подвал — координатор рекомендует A (только при флаге), решение — за владельцем.
2. InitiateCheckout — 200 на старт новой попытки картой, одно событие на `paymentId`; BFF шлёт
   CAPI в той же точке.
3. Контракт — за BFF (`AURAT-0227`, `@aura/contracts` v0.36.0); свой `registrationEventId` и
   `isNewUser` веб убирает:
   - `POST /v1/me/ad-attribution`, тело `AdAttribution`:
     `{ consent: { version: 'ads-v1', decision: 'accepted' | 'rejected', language, decidedAt },
     firstTouch?: { utmSource…utmTerm?, fbc?, landingPath, firstVisitAt }, fbc?, fbp? }`;
   - ответ `{ completeRegistrationEventId: uuid | null }` — не null → пиксельный
     CompleteRegistration с этим `eventID` (новизну аккаунта решает BFF, CAPI — с тем же id);
   - звать сразу после входа, если выбор уже есть, и при каждом выборе вошедшего (баннер, Cookie
     settings, отзыв); выбора нет — не звать; при `rejected` — только `consent`;
   - `CardTopUpRequest.adAttribution` — то же тело, только у новой попытки;
   - пиксель без `external_id`.
4. PageView только на публичных страницах — да.
5. Тексты — п. 9.

## Правки

6. `fbclid` не обрезать; длиннее 900 символов — отбрасывать. Лимит `fbc` в контракте — 1024. UTM до
   100 — можно.
7. Отзыв: `_fbp` / `_fbc` стоят на `.aura-app.cc` — удалять и с хоста, и с `.aura-app.cc`.
8. Ошибки вызовов атрибуции не ломают вход и оплату; BFF не роняет старт оплаты из-за битого
   `adAttribution`.
9. Тексты `ads-v1` (en, правка координатора; финальные — после «да» владельца) — в спеке §2.
   Privacy Policy → `https://aura-app.cc/privacy/#s12`. Английские тексты `banner.body` и описания
   `ads` лягут в контракт; переводы на 24 языка — пины веба.
10. В проверку на web-dev: «Automatic advanced matching» выключен; в Test events у PageView нет
    полей формы.

Дальше — v2 спеки, сообщение координатору, ждать «да» владельца (008).

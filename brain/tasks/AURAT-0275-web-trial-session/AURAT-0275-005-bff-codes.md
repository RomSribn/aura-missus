# AURAT-0275-005 — Коды BFF и реакция веба

Дата: 2026-12-14. Источник — `AURAT-0273-006`. До тега `v0.45.0` — во временных типах у API-сегмента.

| Ответ | Где | Веб |
|---|---|---|
| 409 `trial_not_started` | extend, extension-pricing, top-ups/card с `termsConsentSessionId` | перечитать сессию; полоса — только при `clockStartedAt ≠ null` |
| 400 `consent_required` | top-ups/card с неподходящим `termsConsentSessionId` | показать обычную коробку Terms (`AURAT-0218`) |
| 409 `trial_unavailable` | бронь с `trial: true` | перечитать `wallet.trial` и цену; шторка — обычные блоки −50% |
| маркер `trial_unanswered` | чат | своя строка на 24 языках (извинение, проба снова ваша) + Book |

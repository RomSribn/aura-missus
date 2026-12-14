# AURAT-0273-006 — Коды BFF и сверка спеки с AURAT-0274-005

Дата: 2026-12-14. Коды передал манор от BFF-слота (контракты `v0.45.0`, пока ветка
`feature/v0.45.0-trial-session`; тег — манор по слову владельца).

- 409 `TRIAL_NOT_STARTED = 'trial_not_started'` — пока `trialClockStartedAt = null` (и `SCHEDULED`): extend
  пробы, `GET /v1/sessions/:id/extension-pricing`, `POST /v1/wallet/top-ups/card` с `termsConsentSessionId`
  пробы до старта отсчёта. Веб: полоса только при `clockStartedAt ≠ null`, на код — перечитать сессию.
- Неподходящий `termsConsentSessionId` (кончилась, чужая, не проба, нет согласия) — поле не в счёт; при
  `STRIPE_TERMS_CONSENT=client` — 400 `consent_required`. Веб показывает обычную коробку Terms.
- 409 `TRIAL_UNAVAILABLE = 'trial_unavailable'` — бронь с `trial: true` без права на пробу. Веб перечитывает
  `wallet.trial` и цену, шторка — обычные блоки с −50%.
- Маркер чата `'trial_unanswered'`.

## Сверка с `aura-bff-manor/…/AURAT-0274-005-decisions.md`

Совпадает: два окна (Р1), `termsConsent` / `termsConsentSessionId` (Р2), маркер (Р3), правило номера (Р4),
продление до ответа (Р5). Довнесено в `002-spec.md`:
- §4: `endsAt` при старте отсчёта = старт + `bookedMinutes`; потолок ожидания — начало + 15 / сообщение + 10;
  без пуша до старта (дословно по правке BFF-слота);
- §3, §4: строка `CARD_TERMS` попытки — версия и язык из записи пробы, время сервера; `trialBarred`; у пробы нет
  возвратов, `SESSION_REFUND`, `refundedMinor`;
- §3, §5, §16: коды `trial_not_started`, `trial_unavailable`, 400 `consent_required` и реакция веба.

Не вносил (решение BFF-слота, видно только чаттерам): переименование значка agent-desk «Trial» → «1st −50%»;
`desk:setup` на каждом окружении после выкатки — шаг манора.

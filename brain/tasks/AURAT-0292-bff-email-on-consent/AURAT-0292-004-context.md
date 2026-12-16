# AURAT-0292-004 — context

Код — develop `a3e6b6c`.

## Как сейчас

- Конец пробы (`sessions.service.ts` `finishIfDue` и др.) → задача `winback-plan` → `WinbackService.plan`:
  строки `email_messages` `WINBACK` шаги 1/2/3 на `finishedAt + 1 ч / 24 ч / 72 ч` (сдвиг в окно 9–20), при
  `UNANSWERED` ещё `TRIAL_UNANSWERED` шаг 0 на +10 мин. План делается **без** проверки согласия; всё решает
  `winbackVerdict` в момент отправки. Ключ строки — `(sessionId, kind, step)`.
- Проба закрыта (`finishedAt` + `trialOutcome`) уже в момент конца; окно «Continue» (AURAT-0286) идёт **после**
  закрытия. Значит, когда человек жмёт блок в карточке конца пробы или в «Continue», строки плана уже есть.
- Без согласия шаг в свой час получает `SKIPPED no_consent` навсегда. Кто дал согласие на +2 ч, теряет шаг 1 и
  ждёт шаг 2 до +24 ч; после +72 ч не получает ничего.
- Согласие пишет `PATCH /v1/me` → `ProfileService.updateProfile` → `users.updateProfile`: строка согласия только
  если переключатель сдвинулся (под блокировкой строки). Блок веба показывается только без `marketingOptIn`,
  так что нажатие всегда сдвигает его.
- `recently_active`: писал в чат за последний час → шаг откладывается до `последнее сообщение + 1 ч`.
  **Находка:** блок жмут сразу после пробы, где человек только что писал. С этим правилом «сразу» превращается в
  «через час после последнего сообщения» — то же, что сейчас. → вопрос владельцу (спека §1, В1).
- Текст шага 1 «As you asked, here's your welcome offer» (`as_you_asked`) выбирается по
  `consentSource === 'TRIAL_END'`. Шаги 2/3 — «still here» / «last reminder».
- Строку под кнопкой веб показывает: «Up to 3 reminders over 3 days, then occasional offers from Aura.» →
  всего писем по пробе не больше трёх.
- `TRIAL_UNANSWERED`: тот же `layout` (фон, карточка, знак «Aura» 28px, кнопка-плашка), фразы
  `unanswered*` + `footerService`; скидки в тексте нет уже сейчас. Тексты в 24 языках.
- `EMAIL_FROM` `send.aura-app.cc` — ровно места из `0287-014`: `env.schema.ts:660`, `.env.example:217`,
  `deploy/env/bff.env.example:126` (комментарий) и `:131`, `resend-mailer.spec.ts:9,43`.

## Противоречий нет

`0289-014`: «Условие показа блока не меняется» (только вошедшему без `marketingOptIn`, пока есть оффер) — BFF
от этого не зависит.

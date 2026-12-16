# AURAT-0284-004 — Контекст

Дата: 2026-12-16. Веб develop `89b674e`, BFF `a441959`, приложение `d6a8252`.

## Веб — как сейчас

- `widgets/chat-thread/model/use-chat-thread.ts`: `running` — живая сессия, проба после первого ответа;
  `freeTrial = isFreeTrial(running)` → `trialBarId` с первой секунды отсчёта; `useExtensionNudge(…, nearEnd
  || freeTrial)` — цена продления читается сразу; кнопка шапки «Extend +N min» — для любой `running`,
  включая пробу.
- `entities/session/lib/live-session.ts`: `nearEnd` = `remaining <= EXTEND_PROMPT_SECONDS` (120 с) — для
  пробы баннер становится коралловым уже на 1:00 отсчёта.
- `widgets/extend-sheet` (`ExtendBar`, `useExtendBar`): сессия Stripe — по первой галочке `extension-v1`
  (`AURAT-0275-008`); `termsConsentSessionId` = id пробы, коробки Terms нет.
- Конец пробы → `live` = null → `trialBarId` = null → полоса **размонтируется**, даже если оплата картой в
  полёте. Деньги, пришедшие после конца, — на балансе; продление получает 409 (`Session is not active`).
  Шторка продления этот случай говорит («The session has ended. $X is on your balance.» — `credited.over`),
  полоса — нет.
- После конца: `TrialAfterCard` `ended` в конце ленты — «Your 50% off is waiting» / «Book a session» →
  шторка Book с `soonest: true` — она уже выбирает «Now» (если можно начать сейчас) и самый короткий блок
  (10 мин) с −50% (оффер не потрачен — проба вида `TRIAL`).

## BFF

- `getExtensionPricing` / `extend`: только `ACTIVE` и `endsAt > now`, иначе 409 «Session is not active»;
  до первого ответа — 409 `trial_not_started`. Окна после конца нет.
- Бронь «Now» после пробы — обычная (`requireStartableNow` по часам чаттеров), с оффером −50%.
- `termsConsentSessionId` засчитывается только пока проба `SCHEDULED` / `ACTIVE` → после конца при оплате
  картой в шторке Book снова коробка Terms (`AURAT-0218`).
- Пуш «скоро конец» (`SESSION_ENDING_LEAD_SECONDS` 120) — на первой минуте отсчёта пробы; веб пушей не
  получает, приложение пробы не бронирует.

## Приложение

`aura-app` `d6a8252`: в `src` нет ни `trial`, ни `clockStartedAt`, ни `?trial=1` — пробы нет (наблюдение
манора подтверждено). Пробу с веба приложение рисует как сессию за $0, своё окно продления — последние
120 с (`EXTEND_PROMPT_SECONDS`, `use-paid-session.ts`), с первой секунды оно ничего не продаёт. Задача —
только веб.

## Прод (от манора, агрегаты 15–16.12)

10 проб, 0 продлений, 0 оплат; 4 галочки на 15–35-й секунде открыли Stripe ($16), PaymentIntent 0; после
конца советник пишет дальше (в `AURAT-0273-011` — ещё 3,5 мин), 409 на цену продления, карточка с Book.

# AURAT-0284-007 — Исполнение, часть 1 (без сервера) и сверка контракта с BFF

Дата: 2026-12-16. Ветка `feature/AURAT-0284-web-extend-at-trial-end`, база develop `89b674e`. Не закоммичено,
застейджено для ревью.

## Сверка контракта с BFF (AURAT-0286, aura-bff-manor slave-1)

Манор сверил `006` («совпадает со словом владельца и правками манора») и дал адрес слота BFF. Пункты 1–6 из
`006` слот BFF принял как есть. Сверено (контракты `v0.47.0`, ветка `feature/v0.47.0-trial-extend-window`, тег
ставит манор по слову владельца):
- поле `SessionTrial.extendableUntil?: string | null`: ISO, только пока окно открыто, иначе `null`; поля нет —
  сервер старше `v0.47.0`;
- новых кодов нет, отказ — 409 как сейчас;
- маркер при продлении в окне — существующий `session_started`;
- окно есть только у пробы, кончившейся сама: `FINISHED` + `EXHAUSTED` + `used` + без продлений. У
  `ENDED_EARLY` окна нет — это вопрос 1 BFF-слота к владельцу. Веб читает только `extendableUntil`;
- окно закрывается раньше срока бронью новой сессии в том же диалоге: `session.updated` с `extendableUntil:
  null`. По времени окно закрывается без события — веб живёт по часам сервера;
- после продления: `ACTIVE`, `endsAt = now + minutes`, `bookedMinutes = 3 + minutes`, `outcome` снова `null`
  на время блока, `finishedAt` / `finishReason` = `null`;
- у пробы, кончившейся сама, `finishedAt == endsAt` (логический конец). Окно = `finishedAt` + 5.

Решение веба для согласованности: «Continue» (10 мин) — тоже только у пробы, кончившейся сама (`EXHAUSTED`).
После «End» закреплённого предложения нет, остаётся карточка в ленте.

## Сделано (часть 1 — от сервера не зависит)

- `entities/session`:
  - `TRIAL_EXTEND_PROMPT_SECONDS = 60`, `TRIAL_CONTINUE_MINUTES = 10` (`config/sessions.ts`);
  - `liveSessionFor`: у непродлённой пробы `nearEnd` — последние 60 с (баннер становится коралловым тогда
    же), у продлённой и платной — 120;
  - `continueAfterTrialFor` (`lib/trial.ts`): проба с советником, кончившаяся сама, < 10 мин назад, и это
    последняя сессия с ним. Отсчёт дошёл до нуля, а сервер ещё не прислал `FINISHED` — уже конец;
  - `useTrialContinue` (`model/use-trial-continue.ts`): эта проба, `canStartNow` (`instantAvailable`
    короткого блока — тот же запрос, с которым открывается шторка Book; читается только в окне), блок и
    процент оффера.
- `widgets/chat-thread`:
  - `trialBarId` — проба в последнюю минуту или только что кончившаяся (`trialBarIdOf`, ранние `return`);
  - «Extend» в шапке у непродлённой пробы — только в последнюю минуту, до неё календарь;
  - цена продления (nudge) — только в последние минуты, `useExtensionPriceAtHand` по-прежнему со старта
    отсчёта;
  - карточка в ленте прячется, пока над полем ввода «Continue».
- `widgets/extend-sheet`:
  - `useExtendBar`: полоса держит последнее предложение, пока оплата в полёте (`sending` / `phase`). После
    конца: поздние деньги — `late`, «Continue» — `continued` (шторка Book `soonest: true`, только при
    `canStartNow`, не во время оплаты);
  - `useExtensionPayment`: сумма пополнения картой не меняется, пока оплата в полёте (`heldTopUp`). Блоки
    уходят с концом сессии, а ответ Stripe ещё ждут;
  - `ExtendBar`: после конца — `TrialContinueBar`.
- `features/extend-session`:
  - `ExtensionBar`: строка `bar.lastMinute` сверху; не пропадает, пока `view.sending`;
  - новый `TrialContinueBar`: заголовок, «Continue now: 10 min <price>», «−50% welcome offer · one time»,
    кнопка «Continue the reading»; поздние деньги — `over` / `overProcessing` (`LateNote`). Под блок «Email
    me this offer» (`AURAT-0287`) оставлено место над кнопкой — комментарием, без кода;
  - стили — в `extension-bar.module.css`, только токены.
- Строки (без имени советника) — в `extend-session`, все 24 языка: `bar.lastMinute`, `continue.title`,
  `continue.now_*` (формы множественного числа каждого языка, как у `banner.nextBlock`), `continue.cta`. В fr
  перед «:» стоит ` `.
- Пиксель и `ad-events` не тронуты.

## Тесты

- `app/__tests__/trial-extension.test.tsx`: полоса — в последнюю минуту (50 с). Новые случаи:
  - первые две минуты: нет полосы и «Extend», нет стартов Stripe и InitiateCheckout;
  - в последнюю минуту — строка и «Extend» в шапке;
  - после конца при «Now» — «Continue» → шторка Book, карточки в ленте нет;
  - без «Now» — карточка;
  - через 11 мин — карточка;
  - после `ENDED_EARLY` — карточка;
  - оплата в полёте на 0:00: полоса держится, деньги пришли, продление 409 → «The session has ended. $10.00 is
    on your balance.» + «Continue».
- `lib/__tests__/live-session.test.ts`: `nearEnd` пробы на 61 / 60 с; продлённой и платной — на 121 / 120 с.
- `lib/__tests__/trial.test.ts`: окно `continueAfterTrialFor` — 10 мин, отсчёт без `FINISHED`, исключения.
- `test-support/top-up-bff.ts`: `pricing` и `availability` в заглушке BFF.

## Проверки

- `npm run lint` (eslint + steiger) — чисто;
- `npm run typecheck` — чисто;
- `npx vitest run` — 181 файл, 2978 тестов зелёные;
- `npm run build` — собирается;
- `prettier --check` — чисто.

## Документы

`AURAF-0020-057`: полоса — в последнюю минуту, «Continue» после конца, окно BFF — `AURAT-0286`.

## Дальше

1. Ревью манора по этому шагу (код не закоммичен; коммит — после ревью).
2. После тега контрактов `v0.47.0`:
   - бамп отдельным коммитом;
   - полоса в окне 0–5 мин по `extendableUntil` со строкой `bar.ended` (24 языка);
   - `termsConsentSessionId` в окне;
   - 409 → перечитать → «Continue» / карточка.
3. Мёрж — только по слову владельца.

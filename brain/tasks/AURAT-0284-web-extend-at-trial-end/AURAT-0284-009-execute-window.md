# AURAT-0284-009 — Исполнение, часть 2: окно продления после конца (контракты v0.47.0)

Дата: 2026-12-16. Манор: тег контрактов `v0.47.0` опубликован, начинать часть 2. BFF `AURAT-0286` ещё не в
develop: манор вольёт его и проверит на `bff-dev`, веб — против dev после этого коммита. В develop ничего не
влито.

## Коммиты (ветка `feature/AURAT-0284-web-extend-at-trial-end`)

- `95e004d` — `@aura/contracts` `v0.47.0`, отдельно: `package.json` и `package-lock.json`, resolved
  `a3d1404`.
- `d62feb9` — окно продления после конца.

## Сделано

- `entities/session/lib/trial.ts`:
  - `trialExtendableUntil(session, now)` — `extendableUntil` против часов сервера. `null` — окна нет, оно
    прошло или сервер старше `v0.47.0`. Правило не пересчитывается;
  - `afterTrialStageOf` — `closing` (отсчёт дошёл до нуля, `FINISHED` ещё не пришёл), `extendable` (окно),
    `over`.
- `useTrialContinue`: `stage`; таймер до `extendableUntil` — при закрытии окна по часам события нет
  (`AURAT-0286`).
- `features/extend-session/model/use-extend-session.ts`:
  - `open` = идёт или проба в окне — цена продления, кнопки и `sessionOver` работают и в окне;
  - 409 в окне (например «следующая бронь советника»), когда окно ещё открыто, — как у идущей сессии,
    `refused`; иначе — конец;
  - после отказа «сессия кончилась» хук теперь сбрасывает `sending` и попытку. Шторка в этом месте и так
    закрывалась, а полоса остаётся.
- `widgets/extend-sheet/model/use-extend-bar.ts`:
  - в окне та же полоса (`nudge` по `open`), строка `bar.ended`;
  - «Continue» — только на стадии `over`;
  - согласие с Terms пробы (`termsConsentSessionId`) уходит и в окне.
- `widgets/chat-thread`: карточка в ленте ждёт, пока над полем ввода что-то стоит — стадии `closing` /
  `extendable` или «Continue» (`pinnedAfter`).
- Строка `bar.ended` — «Your free minutes are over — you can still keep the conversation going», 24 языка,
  без имени советника.

## Тесты

- `trial-extension.test.tsx`:
  - в окне: полоса со строкой `bar.ended`, без «Continue» и карточки; галочка → старт с
    `termsConsentSessionId`; кошелёк → продление → «Paid session», полоса уходит;
  - 409 в окне при закрытом окне → перечитывание → «Continue»;
  - окно закрылось по часам → «Continue».
- `trial.test.ts`: `trialExtendableUntil` (открыто, граница, `null`, старый сервер), `afterTrialStageOf`.

## Проверки

- `npm run lint` (eslint + steiger) — чисто;
- `npm run typecheck` — чисто;
- `npx vitest run` — 181 файл, 2983 теста;
- `npm run build` — собирается;
- prettier — чисто.

## Дальше

Проверка манором на web-dev против `bff-dev` с `AURAT-0286`:
- последняя минута;
- окно 0–5 мин (2 нажатия);
- «Continue» после окна при «Now»;
- карточка.

Мёрж — только по слову владельца.

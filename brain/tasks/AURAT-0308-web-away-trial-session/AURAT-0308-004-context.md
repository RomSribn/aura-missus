# AURAT-0308-004 — Контекст

## Как сейчас (код)

- **`unanswered` и `no_show` показаны так же, как `away`, — как состоявшиеся.** BFF закрывает все три одинаково:
  `status: FINISHED`, `finishReason: EXHAUSTED`, отличие только в `trial.outcome`. `trial.outcome` на вебе читает
  только тред чата (`entities/session/lib/trial.ts`, `trialAfterFor`); `/sessions` его не читает. Образца «честного»
  показа, на который ссылается бриф, на вебе нет.
- Список: `past-session-row.tsx` — `past.line` с `pastMinutes` (= `finishedAt − startedAt`): у away это часы ожидания
  («68 min»), не сессия. `sessions-page.tsx` `PastItem` — `ReviewAction` для любой строки.
- Экран: `session-detail.tsx` — «Completed» для всего, что не scheduled / active; `bookedMinutes` в дате;
  `sessionSavingMinor` = цена минут − 0 → зачёркнутая цена и «You saved $7.80»; `ReviewAction` при `FINISHED`.
- «Луна» (`firstMoonAfter`) у пробы не показывается: `discountKind: 'trial'` — не оффер. Правка не нужна.

## Контракт (v0.51.0, `session.ts`)

- `away` — советник ответил, человек не вернулся; проба возвращается **один раз**. `unanswered` — советник не успел;
  проба возвращается. `no_show` — проба потрачена: человек не писал **или** это второй away. Причину `no_show` клиент
  не знает, поэтому писать её нельзя.
- Можно ли взять пробу снова, говорит кошелёк (`trial`), не сессия. Старая строка в Past живёт долго, поэтому
  «забронируйте снова» (`after.away.text` треда) на экране сессии со временем станет неправдой.
- `outcome` — строка на проводе: неизвестное значение читается как раньше (состоялась).

# AURAT-0284-008 — Ревью манора части 1, две правки, коммит

Дата: 2026-12-16. Ревью манора `manor-1d` пройдено. Слово владельца (передал манор): «Передать замечания,
потом коммит (Recommended)» — исправить две мелочи и закоммитить в ветку, в develop не вливать.

## Правки

1. Правило «проба ещё не продлена» стояло в трёх местах. Теперь это одна функция `isUnextendedTrial(session)`
   в `entities/session/lib/trial.ts`, её вызывают `isFreeTrial`, выбор `TRIAL_EXTEND_PROMPT_SECONDS` в
   `liveSessionFor` и `ranFree`. Окно части 2 поменяет правило в одном месте.
2. У `TrialContinueBar` название области вместо `aria-label` теперь `aria-labelledby` на видимый заголовок
   (`useId`): экранная читалка не читает «Your free minutes are over» дважды.

Остальное манор принял без замечаний (список — в сообщении манора).

## Проверки

- typecheck — чисто;
- lint (eslint + steiger) — чисто;
- vitest затронутого — 28 файлов, 220 тестов;
- prettier на изменённых файлах — чисто.

## Коммит

Код: `c0f80a1` на `feature/AURAT-0284-web-extend-at-trial-end` («AURAT-0284: a free trial's extension in its
last minute, then Continue the reading»). Missus (шаги 001–008, `AURAF-0020-057`) — не закоммичен, как
положено до конца задачи. В develop ничего не влито.

## Дальше

Часть 2 — после тега контрактов `v0.47.0` (тег ставит манор по слову владельца, когда AURAT-0286 готова): бамп
отдельным коммитом, полоса в окне по `extendableUntil`, `bar.ended` на 24 языках.

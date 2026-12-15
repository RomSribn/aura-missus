# AURAT-0281-008 — Ревью манора, мелочь поправлена, коммит

Date: 2026-12-15 · slave-1.

## Ревью манора

Блокеров нет. Манор сам перепроверил в слоте:
- lint (eslint + steiger) и typecheck — чисто;
- ad-measurement, ad-measurement-off, quiz-funnel — 30 из 30;
- код совпадает со спекой `005`.

Отмечено как хорошее:
- изменения только в `app`;
- шаг читается через `parseStartSearch`;
- `adSubPage` — общий механизм;
- `expectBareEvents`.

Слово владельца (дословно): «Мелочь → develop → прод (Recommended)».

## Мелочь — сделано

- Тест «the rest of the query is the same page» теперь проверяет счётчик после каждого перехода:
  - `topic=` — 1;
  - `?step=abc` — 2 (это intro, другая страница, чем step=1);
  - `/start` — 2.
- По желанию манора «Назад» вынесен в отдельный тест «Back to a step counts it again»: 1 → 2 → назад даёт 3 PageView.
- Prettier — только на `ad-measurement.test.tsx`. Файл тестов: 22 из 22. lint и typecheck — чисто.

## Коммит

Код и missus (шаги 002–008) закоммичены на ветке задачи, без Co-Authored-By. SHA — в докладе манору. Дальше мёрж в
develop, проверка и прод — у манора.

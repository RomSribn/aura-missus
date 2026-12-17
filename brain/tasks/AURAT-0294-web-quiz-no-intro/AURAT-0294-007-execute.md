# AURAT-0294-007 — Код

Date: 2026-12-17 · slave-3. Ветка перемотана на develop `566e56b` (с `AURAT-0293`, пересечений нет). Не закоммичено —
застейджено на ревью манора.

## Файлы (`pages/start` и тесты; 35 файлов, +219 / −432)

- `config/start.ts`: `STEPS` без `'intro'`, `FIRST_STEP = 'name'`; `STEP_EVENTS` как был.
- `lib/steps.ts`:
  - `stepNumber` = место в `STEPS` + 1 (name 1 … card 7);
  - новый `stepInUrl` — `null` у имени;
  - `resolveStep(null)` и запасной шаг → `name`;
  - `progressOf` — по шагам пути.
- `model/use-quiz-route.ts`: `/start` и `/start?step=1` не переписываются; `backHome` на имени; переходы через
  `stepInUrl`.
- `model/types.ts`, `model/use-start-page.ts`: уходят `start()` и `withCard` (без потребителей), новый
  `offer: QuizOfferView`.
- `ui/intro-steps.tsx`: `IntroStep` → `OfferTicket` (ранний `return` вместо тернарника); `NameStep` рисует eyebrow и
  билет над вопросом, `autoFocus` снят.
- `ui/start-page.tsx`: ветка intro ушла, полоса прогресса всегда.
- `ui/start-page.module.css`: `.intro`, `.note` → `.offer`.
- `config/locales/*.ts` (24): уходят `intro.title|text|cta|note`; `intro` → `offer` (eyebrow, trial — переводы те же).
- Тесты:
  - `lib/__tests__/steps.test.ts`: номера 1–7, `stepInUrl`, `name` по умолчанию;
  - `app/__tests__/ad-measurement.test.tsx`: PageView `0281` и события `0282` под путь без заставки; новый тест —
    `QuizStep1` при входе, utm и `fbclid` в адресе не тронуты, Back возвращает на них;
  - `app/__tests__/quiz-funnel.test.tsx`: без «Start»; новый тест первого экрана — eyebrow, билет, прогресс, нет
    фокуса в поле, «Home» → `/`.

## Прогон (на `566e56b`)

`lint` (eslint + steiger) — чисто; `no-nested-ternary` по тронутым файлам — чисто; `typecheck` — чисто;
`test` — 199 файлов / 3193 теста, все зелёные; `build` — собран.

Один прогон раньше (на `727e0dc`) упал на `profile.test.tsx` («Notifications: the offers switch…», 4 с, таймаут под
нагрузкой). Этот тест задача не трогает. Отдельно он прошёл 2 из 2, повторные полные прогоны зелёные — флейк.

## Решения по ходу

- Повтор `QuizStep1` после Back отсекает сам пиксель (`trackPixelCustom`, один раз на загрузку, `meta-pixel.test.ts`);
  в app-тесте пиксель замокан, поэтому тест проверяет адрес, а не число вызовов.
- Имя файла `intro-steps.tsx` оставлено (в нём name/birth/sign) — переименование было бы лишним шумом.

Дальше — ревью манора.

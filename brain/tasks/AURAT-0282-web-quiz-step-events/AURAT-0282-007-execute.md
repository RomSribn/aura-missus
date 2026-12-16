# AURAT-0282-007 — Код

Date: 2026-12-16 · slave-1, ветка `feature/AURAT-0282-web-quiz-step-events` (от develop `e4628f1`). Не закоммичено —
всё staged, ждёт ревью манора.

## Что сделано (по спеке `005` и правке манора из `006`)

- `src/shared/lib/browser/meta-pixel.ts`:
  - `PixelCustomEvent` — литеральный союз `QuizStep1` … `QuizStep7` | `QuizCompleted`;
  - `trackPixelCustom(event)` → `fbq('trackCustom', event)`, только имя;
  - ничего до `startPixel` и после `revokePixel`;
  - одно событие на загрузку (`sentCustom`); событие, придержанное отзывом, не запоминается;
  - `'trackCustom'` добавлен в `PixelCommand`.
- `src/shared/lib/index.ts` — `export type { PixelCustomEvent }`.
- `src/shared/model/ad-consent.ts` + `index.ts` — `useAdEvent(event | null)`: при `AD_MEASUREMENT_ON` и измерении
  `'on'`, эффект на `[event, on]`.
- `src/pages/start/config/start.ts` — `STEP_EVENTS` (1–7 → имя); `lib/steps.ts` — `quizStepEvent(step)`: номер не
  из 1–7 (intro) → `null`, без `as`.
- `src/pages/start/model/use-start-page.ts` — `useAdEvent(quizStepEvent(quiz.step))`: показанный шаг, а не шаг из
  адреса.
- `src/pages/start-result/model/use-start-result-page.ts` — `useAdEvent(question === null ? null : 'QuizCompleted')`.
- `app`, PageView, `CompleteRegistration`, строки и переводы не тронуты.

Отступление от буквы спеки: таблица номер → событие лежит не в `lib`, а в `config/start.ts` — правило 4 (константы
только в `config/`). Функция `quizStepEvent` осталась в `lib/steps.ts`.

## Тесты

- `src/shared/lib/__tests__/meta-pixel.test.ts` (файл уже был) — 3 новых теста:
  - до запуска пикселя ничего не уходит;
  - уходит только имя, один раз на загрузку;
  - отзыв придерживает событие и не запоминает его — после нового Accept оно уходит.
- `src/pages/start/lib/__tests__/steps.test.ts` — 2 новых теста:
  - соответствие всех `STEPS` событиям (intro → `null`);
  - ключи `STEP_EVENTS` — ровно 1–7, для 0, 8, 1.5 и −1 событий нет.
- `src/app/__tests__/ad-measurement.test.tsx`, `describe('Quiz events (AURAT-0282)')`, 6 тестов:
  - шаги 1 / 2 / 4 и PageView (4, как прежде);
  - `?step=5` без ответов → только `QuizStep4`;
  - результат с вопросом → `QuizCompleted`;
  - результат без вопроса → уход на `/start`, событий нет;
  - без «да» событий нет, Accept на шаге отправляет этот шаг;
  - вне Европы — события с первого визита.

  Прежние тесты PageView не менялись.

## Проверки

- `npm run lint` (eslint + steiger) — чисто.
- `npm run typecheck` — чисто.
- `prettier --check` по изменённым файлам — чисто.
- `npm run build` — собран.
- `npm test`: 2963 прошли, 4 упали. Все 4 — в `src/entities/tarot/model/__tests__/use-daily-card.test.tsx`.
  - Те же 4 падают на чистом develop `e4628f1` (проверено в манор-чекауте). К задаче не относятся.
  - Похоже на зависимость от даты: лишний `daily`, чужая карта дня.
  - Отдельно `profile.test.tsx` («Notifications: offers switch») один раз упал по таймауту 4 с в полном прогоне. Сам
    по себе проходит — это нестабильность под нагрузкой.

## Открыто

- Падения `use-daily-card` на develop — сказать манору, отдельная задача.
- Дальше:
  1. ревью манора;
  2. коммит (только код, master);
  3. merge в develop с одобрения владельца;
  4. проверка §7 на web-dev;
  5. прод — по слову владельца.

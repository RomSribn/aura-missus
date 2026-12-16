# AURAT-0282-004 — Контекст

Date: 2026-12-16 · slave-1, ветка от develop `e4628f1`.

## Код сейчас

- `shared/lib/browser/meta-pixel.ts`: `trackPixel(event: PixelEvent, …)` → `fbq('track', …)`; `PixelEvent` — 4
  стандартных события. Ничего не уходит, пока пиксель не запущен на этой странице или после отзыва согласия
  (`started`, `revoked` — состояние модуля). `fbq.disablePushState = true`, `autoConfig` выключен.
- `shared/model/ad-consent.ts`: `useAdMeasurement()` — `'on'` после «Accept» в Европе или по умолчанию вне её
  (`AURAT-0280`); `AD_MEASUREMENT_ON` — флаг сборки.
- `app/ad-measurement/use-ad-page-views.ts` + `app/router/route-handle.ts` (`adPageOf`, `adSubPage`) +
  `router.tsx` (`quizStep`): PageView по пути и номеру шага из адреса (`AURAT-0281`).
- Квиз, `pages/start`:
  - `config/start.ts`: `STEPS = intro, name, birth, sign, area, situation, question, card` — номер шага в `?step=`
    это индекс (1–7, intro — без `?step=`).
  - `lib/steps.ts`: `resolveStep` — шаг, который реально показан. `?step=`, до которого ответы не дошли (ссылка,
    вкладка старше 60 мин), заменяется на первый шаг без ответа. `sign` (3) — только при полной дате, `card` (7) —
    только пока BFF раздаёт карты.
  - `model/use-quiz-route.ts`: вперёд — новая запись истории; Back квиза — `navigate(-1)`.
  - `model/use-start-page.ts`: держит `quiz.step` — показанный шаг.
- `pages/start-result/model/use-start-result-page.ts`: без вопроса квиза в этой вкладке (`loadQuestion() === null`)
  страница уходит на `/start` (`replace`).
- Пиксельные события из слоёв ниже `app` уже есть: `features/pay/model/ad-events.ts` (`InitiateCheckout`,
  `Purchase`).
- `CompleteRegistration` шлют `features/cookie-consent/model/use-send-ad-attribution.ts` и
  `shared/model/ad-consent.ts` — к квизу не относится, не трогаем.

## Что из этого следует

- Адресная схема `AURAT-0281` (route handle в `app`) знает только `?step=` из адреса. Она посчитала бы:
  - `QuizStep5` по ссылке `?step=5`, когда страница покажет шаг 4;
  - `QuizCompleted` при открытии `/start/result` без квиза (страница сразу уходит на `/start`).
  Если на `QuizCompleted` потом оптимизировать рекламу, ложные срабатывания вредны. Показанный шаг и «результат
  действительно показан» знают только страницы.
- Тесты: `app/__tests__/ad-measurement.test.tsx` рендерит настоящий router с замоканным пикселем — сюда же ложатся
  тесты событий. Отдельных тестов у `meta-pixel.ts` нет.

## Privacy (сверено по `AURAT-0281-004`)

- §02 и §12: «… tell Meta when you view a page, sign up, start a card payment and complete a payment …».
- §02: «We never send Meta your name, email address, messages, files or anything about your readings.»
- Шаг квиза — страница со своим URL; `QuizStepN` говорит Meta то же, что адрес `/start?step=N` (который она теперь
  срезает): номер шага. Нюанс шага 3 (введена полная дата) владелец уже принял в `AURAT-0281-006`.

## Риск со стороны Meta

У набора Aura Web Meta убирает параметры и путь (`012`) — признак ограниченного набора. Примет ли Meta custom events
в таком наборе, видно только в Events Manager (Test Events / прод). Проверка манора на web-dev доказывает лишь, что
браузер их отправляет.

Дальше: 005-spec.

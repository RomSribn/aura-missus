# AURAT-0281-004 — Контекст

Date: 2026-12-15 · slave-1. Код — develop `646c134`.

## Как PageView уходит сейчас

- `app/ad-measurement/use-ad-page-views.ts` (в `AppLayout`): при `useAdMeasurement() === 'on'` и `adPageView` в
  `handle` маршрута шлёт `trackPixel('PageView')`, если `pathname` изменился («One per path»). Запрос (`?…`) не
  учитывается: диалог или фильтр — не новая страница.
- `app/router/route-handle.ts`: `adPageView?: boolean`, `isAdPageView(matches)`. В `router.tsx` `adPage` стоит на
  Home, `/match`, `/advisors`, `/advisors/:id`, `/start`, `/start/result`.
- `shared/lib/browser/meta-pixel.ts`: `fbq('track', 'PageView', {})` — без параметров. URL страницы Meta берёт сама
  (`fbevents.js` читает `location.href` в момент события; `disablePushState` — своих PageView на `pushState` нет).
  Значит, в Meta уходит ровно то, что в адресной строке.

## URL квиза

- `shared/config/routes.ts`: `/start?topic=&step=`; `parseStartSearch` берёт `step` только из 1–2 цифр. Комментарий
  контракта: «The answers never ride in the URL: only the step's number does».
- `pages/start/model/use-quiz-route.ts`: шаг вперёд — `navigate(paths.start({ topic, step }))`, новая запись истории;
  назад — `navigate(-1)` или `replace` на предыдущий шаг. `topic` — только из входной ссылки, ответ «area» его не
  меняет.
- `?step=`, до которого ответы ещё не дошли (ссылка, вкладка старше 60 мин), заменяется (`replace`) на первый
  недостающий шаг — эффектом страницы, после первого рендера.
- `pages/start/lib/steps.ts`: `sign` (3) есть на пути только при полной дате рождения, `card` (7) — только пока BFF
  выдаёт гостевые карты. Без ответов можно открыть intro, 1, 2, 4.

## Privacy (сверено с живой `aura-app.cc/privacy/`, 15.12)

- §02 и §12: «… tell Meta when you view a page, sign up, start a card payment and complete a payment …».
- §02: «We never send Meta your name, email address, messages, files or anything about your readings.»
- Шаг квиза — страница со своим URL и своей записью истории; PageView шага — это «view a page». Ответов в URL нет.
  Покрывает. Нюанс — в спеке (§5): по номерам шагов видно, был ли открыт шаг `sign`, то есть ввёл ли человек полную
  дату рождения (не саму дату).

## Тесты

- `app/__tests__/ad-measurement.test.tsx`, `describe('PageView')`: «once per page», `/advisors?cat=love` — не новая
  страница. Рендерит настоящий `routes` с моками пикселя и fetch — сюда ложатся тесты шагов.

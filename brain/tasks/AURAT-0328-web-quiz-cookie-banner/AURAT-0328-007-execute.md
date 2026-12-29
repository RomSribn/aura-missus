# AURAT-0328-007 — Сделано

Date: 2026-12-29 · slave-1 · `feature/AURAT-0328-web-quiz-cookie-banner` · не закоммичено, ждёт ревью

## Отклонение от таблицы спеки

`/booked/:sessionId` — плашки нет (замечание координатора, `006`). По разметке для 390×664: «Go to session» примерно
на 444–488 px, «Add to calendar» на 498–542, плашка над таб-баром — на 379–596. Закрыты обе кнопки; страница короче
экрана, прокрутка не помогает. Это расчёт по CSS, не снимок.

## Код

- `app/router/route-handle.ts` — `consentBanner` в `RouteHandle` (`pinned` по умолчанию / `inPage` / `none` или функция
  от query), `consentPlaceOf`.
- `app/router/router.tsx` — `/start` по шагу; `/start/result`, `/booked/:sessionId`, `/chats/:advisorId` — `none`.
- `pages/start` — `CONSENT_STEPS` (`name`, `birth`) в `config/start.ts`, `hasConsentRoom` в `lib/steps.ts` и в
  публичном API; высота и нижний отступ страницы читают `--page-min-h` и `--page-end`.
- `app/ad-measurement/use-consent-place.ts` (новый) — место плашки, пока она спрашивает; иначе `none`.
- `app/layouts/app-layout` — передаёт место плашке; `.consentInPage` ставится только вместе с ней.
- `features/cookie-consent` — `CookieBanner` принимает `place`; `.inPage` — часть страницы, прижата к низу.
- `NAVIGATION.md` §1.3 (вне git) — где плашки нет.

Строки, переводы, контракт, BFF, `ads-v1`, Privacy не тронуты.

## Проверено в слоте

- Новый `app/__tests__/consent-place.test.tsx`: каждый экран из таблицы, `/booked`, список чатов, Home после квиза,
  Reject, путь от рекламы до Accept на имени (до него ничего не записано, после — клик, UTM, PageView, `QuizStep2`),
  США на всех шагах.
- Полный vitest: 214 файлов, 3502 теста, все прошли. Линт, typecheck, prettier, обычная сборка и сборка с измерением
  рекламы — без ошибок.

## Не проверено

Вёрстка вживую: jsdom высоты не считает. Манору: 390×664, 375×548, немецкий и греческий, дата с открытой клавиатурой,
США без отличий от прода.

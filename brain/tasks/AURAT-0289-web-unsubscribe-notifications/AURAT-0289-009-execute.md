# AURAT-0289-009 — execute: часть 1, страница `/email/unsubscribe`

Дата: 2026-12-16. Ветка `feature/AURAT-0289-web-unsubscribe-notifications` (веб), не закоммичено —
ждёт ревью владельца.

## Файлы

- `package.json`, `package-lock.json` — `@aura/contracts` v0.47.0 → **v0.48.0**: отдельный коммит, правило 6.
- `src/shared/config/routes.ts` — `ROUTES.emailUnsubscribe = EMAIL_UNSUBSCRIBE_PATH` из контрактов.
- `src/app/router/router.tsx` — маршрут внутри `AppLayout`, без `PrivateRoute` и без `adPageView`.
- `src/app/config/i18n.ts`, `vitest.setup.ts` — namespace `email-unsubscribe-page`.
- `src/pages/email-unsubscribe/`:
  - `api/unsubscribe-api.ts` — `POST /v1/email/unsubscribe`, тело через `EmailUnsubscribeRequest.parse`,
    `public: true`;
  - `lib/unsubscribe-token.ts` (+ тест) — токен из `#t=`, проверка контрактом;
  - `model/use-email-unsubscribe-page.ts` — токен читается один раз, фрагмент сразу стирается
    (`navigate(..., { replace: true })`). Отправка только по нажатию. Любой 200 → `done`; вошедшему профиль
    перечитывается.
  - `ui/email-unsubscribe-page.tsx` + `.module.css` — варианты `Ask` / `Done` / `BrokenLink` с ранним
    возвратом. Ссылка «в профиль» ведёт на `/me?section=notifications`, при ошибке — `mailto:` поддержки.
  - `config/locales/*` — 12 строк × 24 языка.
- `src/app/__tests__/email-unsubscribe.test.tsx` — 4 сценария:
  - гость: одно нажатие, фрагмент стёрт, при открытии ничего не отправлено, тело `{ token }`;
  - вошедший: профиль перечитан;
  - 404 → ошибка, повтор → успех;
  - нет токена → ничего не отправлено.

## Проверки

`npm run lint` ✓, `npm run typecheck` ✓, `npm test` ✓ (183 файла, 3015 тестов), `npm run build` ✓.

## Решения по ходу

- Переводы — в регистре, который уже есть у каждого языка в `me-page` и `booked-page`.
- Названия «пробы» и «сессий» взяты из `book-session` и `sessions`.
- Где фраза выдавала бы пол (hr, lv, cs и др.), выбрана нейтральная форма.
- fr — U+00A0 перед «?».
- Состояние истории при стирании фрагмента не переносится: со ссылки из письма его нет.

## Дальше

Ревью владельца → коммиты (контракты отдельно, страница) → мёрж в develop по слову владельца через манор →
проверка манора на web-dev: письмо → ссылка → «You're unsubscribed», запись согласия `WITHDRAWN` с каналом `WEB`.
Потом часть 2.

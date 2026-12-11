# AURAT-0240-008 — Fix: ревью манора (clean code / FSD)

Date: 2026-12-11
Источник: манор (сессия «Ответ Apple на апелляцию (2)»), владелец: «передай».

## Правки

1. **Место `'me'` ушло из модели** (`model/use-get-app.ts`): ключ строки выводится из таблицы —
   `onComputer = showsOnComputer(placement) && !android` → `` `${placement}.textDesktop` `` / `` `${placement}.text` ``.
   Тип `ComputerPlacement` строится из `APP_PLACEMENTS` (места с `shownOn: 'android-or-desktop'`),
   `showsOnComputer` — type guard; `GetAppTextKey = ${AppPlacement}.text | ${ComputerPlacement}.textDesktop`.
   Строки `'me'` в модели нет.
2. **Имена:** поле `on` → `shownOn` (`config/get-app.ts`), `SHOWN_ON` → `DEVICE_CHECKS`.
3. **Французский:** перед «:» — U+00A0 в `booked.text` (было в проде с 0239), `me.text`, `me.textDesktop`.
- `pages/me/ui/me-page.tsx`: `@/features/get-app` перед `@/shared`, одной группой.
- `get-app-card.test.tsx`: убрана проверка `playStoreUrl('me')` (её покрывает `play-store-url.test.ts`).

Не трогал (по ревью — хорошо): `canGetAndroidApp` и предикаты, их тесты, `dismissible: false` у `me`,
sticky от 880px, 24 языка.

## Проверки

`npm run typecheck` ✓, `npm run lint` (eslint + steiger) ✓, prettier ✓. `npm test` — 149 / 2536 ✓ в 5 из 7
прогонов; в 2 прогонах падал 1 тест вне файлов задачи (по файлам изолировано), поймать его JSON-репортером
в 4 повторах не удалось — нестабильный тест под нагрузкой, не связан с правкой. Тесты `get-app` и
`platform` — 34 / 34 стабильно.

Не закоммичено. Мёрж в develop — по «да» владельца.

# AURAT-0239-008 — Fix: ревью манора (clean code / FSD)

Date: 2026-12-10
Источник: ревью манора, передано по слову владельца («передай»). Ревью — не одобрение мёржа.

## Замечания и правки

1. **Свойства места — одна таблица в config.** `APP_PLACEMENTS = { booked: { icon: 'bell', dismissible:
   false }, home: { icon: 'phone', dismissible: true } } as const satisfies …`, `AppPlacement = keyof typeof
   APP_PLACEMENTS`. `useGetApp(placement)` — один аргумент; `ICONS` из ui и проп `dismissible` убраны;
   страница пишет `<GetAppCard placement="home" />`. Тест `play-store-url` — `it.each(Object.keys(APP_PLACEMENTS))`.
2. **Страница не знает, что карточки может не быть.** У `GetAppCard` проп `className` на корень; обёртка
   `<div>` и `.getApp:empty` на `/booked` убраны, `.getApp` (`align-self: stretch`, `margin-top: var(--s12)`)
   идёт классом в карточку.
3. **Стиль не лезет в общую кнопку.** `ExternalButtonLink` получает `block`; правило `.cta > a` убрано, на
   телефоне остаётся `.cta { width: 100% }`. На десктопе `.cta` — `flex: none`, ширина по содержимому, кнопка
   с `block` — по ширине текста.
4. Мелочь: схема `Dismissed` → `DismissedSchema`.

## Проверки

`npm run typecheck` ✓, `npm run lint` (eslint + steiger) ✓, `npm test` — 149 файлов / 2517 тестов ✓
(после правки типа `className?: string | undefined` для `exactOptionalPropertyTypes` — затронутые 32 файла /
575 тестов ✓), `npm run build` ✓.

Не закоммичено — снова на ревью владельца в IDE. Мёрж в develop — только по «да» владельца.

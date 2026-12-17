# AURAT-0293-007 — Сделано: рейтинг только у советника с отзывами

Дата: 2026-12-17. Ветка `feature/AURAT-0293-web-hide-empty-rating` (от develop `3725c1b`), **застейджено, не
закоммичено** — ждёт ревью манора.

## Код

- `entities/advisor/lib/rating.ts` — `hasReviews(advisor)` = `reviewsCount > 0` (как `reviewed` приложения),
  экспорт из `@/entities/advisor`. Компоненты сами не сравнивают.
- Без отзывов нет ни звезды, ни числа, ни счётчика, ни текста для чтеца экрана:
  - `entities/advisor/ui/advisor-row.tsx` — строка каталога;
  - `entities/advisor/ui/advisor-tile.tsx` — плитка каталога: нет значка на фото, под именем только роль;
  - `pages/match/ui/match-card.tsx` — карточка `/match`;
  - `pages/start-result/ui/match-hero.tsx` — экран результата квиза;
  - `widgets/advisor-rail/ui/advisor-rail.tsx` — рельса у чата: в блоке фактов только цена;
  - `widgets/book-sheet/ui/book-sheet.tsx` — подзаголовок шторки: «формат · цена».
- `pages/advisor/ui/advisor-page.tsx` — ячейка рейтинга вынесена в `RatingStat` с ранним возвратом (правило 10).
  Без отзывов: подпись «No reviews yet», значение «—» (`aria-hidden`, чтец читает подпись). Итог «· 4.9 from
  N reviews» у заголовка отзывов — только при `hasReviews`.
- Строка `stats.noReviews` в `pages/advisor/config/locales` — все 24 языка + en.

## Тесты

- Новые: `entities/advisor/lib/__tests__/rating.test.ts` (`hasReviews`),
  `entities/advisor/ui/__tests__/advisor-rating.test.tsx` (плитка, строка),
  `pages/match/ui/__tests__/match-card.test.tsx`, `pages/start-result/ui/__tests__/match-hero.test.tsx`;
  `app/__tests__/advisors.test.tsx` — страница советника без отзывов (подпись + «—», нет «0.0», «Rated»,
  «N reviews»), шторка брони без отзывов и с ними, у Мии с отзывами ячейка и итог на месте;
  `app/__tests__/chats.test.tsx` — рельса без отзывов (Sol) и с ними (Mia, `reviewsCount: 12` в фикстуре).
- Проверено, что тесты не пустые: с `hasReviews`, который всегда отдаёт true, падают все 8 новых
  отрицательных тестов.
- Старый тест языка каталога (`AURAT-0175`) искал «Роль ·» — матчер теперь `^Роль(?: ·|$)`: без отзывов в
  плитке только роль.

## Прогон

`npm run lint` (eslint + steiger) — чисто; `npm run typecheck` — чисто; `npx vitest run` — 189 файлов,
3066 тестов, все зелёные; `npm run build` — собрано; prettier — чисто.

## Не трогали

Фильтр «рейтинг от …» и сортировку (`features/advisor-filters`), отзывы, контракты, BFF.

## Дальше

Ревью манора → мёрж по слову владельца → проверка на web-dev (May Lacosta: каталог плитки и строки, `/match`,
`/start/result`, профиль, шторка брони, рельса в чате).

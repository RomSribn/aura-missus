# AURAT-0293-004 — Контекст

Код — develop `3725c1b` (ground truth). Приложение — `aura-app-manor/project/manor/master/aura-app`.

## Места на вебе, где рисуется рейтинг

| Место | Что сейчас | Источник |
|---|---|---|
| `pages/start-result/ui/match-hero.tsx` | ★ 4.9 (12) + sr «Rated … , N reviews» | бриф |
| `pages/match/ui/match-card.tsx` | то же | бриф |
| `widgets/advisor-rail/ui/advisor-rail.tsx` | ★ 4.9 + «N reviews» | бриф |
| `entities/advisor/ui/advisor-row.tsx` | ★ 4.9 (N reviews) | бриф |
| `widgets/book-sheet/ui/book-sheet.tsx` | ★ 4.9 · формат · цена | бриф |
| `pages/advisor/ui/advisor-page.tsx` | ячейка: подпись «N reviews», значение ★ 4.9; заголовок отзывов «· 4.9 from N reviews» | бриф |
| **`entities/advisor/ui/advisor-tile.tsx`** | значок ★ 4.9 на фото + «роль · N reviews» | **нет в брифе** — плитка каталога, тоже `formatRating` |

Других вызовов `formatRating` нет. `features/advisor-filters` — порог и сортировка, не трогаем.

## Приложение (образец)

- `TopAdvisorRow.tsx`, `AdvisorRow.tsx` — `<Stars>` только при `advisor.reviewsCount > 0`, иначе ничего.
- `StatsCard.tsx` — `reviewed = advisor.reviewsCount > 0`; ячейки рейтинга и отзывов показывают `NOT_YET = '—'`
  («прочерк держит три колонки дизайна и ничего не утверждает»).
- Общего хелпера в приложении нет — сравнение в каждом компоненте.

## Страница советника на вебе отличается от приложения

В приложении три ячейки (рейтинг · отзывы · цена), на вебе две: «N reviews / ★ 4.9» и «Price». Прочерк «как в
приложении» на вебе значит: одна ячейка с прочерком вместо «★ 0.0» — и её подписи нужен текст без нуля. Это
единственное место с новой строкой (24 языка) — вопрос владельцу в спеке.

## Тесты

Компонентных тестов на эти места нет; `entities/advisor/lib/__tests__/rating.test.ts` — формат.
`src/app/__tests__/advisors.test.tsx` — экранный тест каталога/профиля (Testing Library), фикстуры с отзывами.

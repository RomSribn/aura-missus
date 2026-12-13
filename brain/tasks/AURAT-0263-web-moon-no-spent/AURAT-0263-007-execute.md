# AURAT-0263-007 — Execute

2026-12-13. Код по спеке 005 (с поправкой манора), в индексе без коммита.

## master (29 файлов, +11 −77)

- `entities/moon/ui/moon-card.tsx` — `MoonCard` теперь сам диспетчер (уровень 0 / убывает / держится,
  ранние `return`), без обёртки `.root` и карточки «Spent»; JSDoc — без «spent», со ссылкой на `AURAT-0263`.
- `entities/moon/ui/moon-card.module.css` — удалены `.root`, `.spent`, `.spentAmount`.
- `entities/moon/lib/moon-view.ts` — без `MoonView.spent30dMinor`.
- `entities/moon/config/locales/*.ts` — `card.spent` удалён во всех 24 языках. `en.ts` JSDoc — фраза
  приложения: «…the level follows what was **topped up** in the last 30 days (as the Top Up button); a
  session paid by card or through the store is a top-up too; a step down is only "wane".»
- Тесты: `moon-card.test.tsx` — фикстура `MoonView` без поля, вместо `$41.20` — строки «Spent in the
  last 30 days» нет; `moon-view.test.ts` — без проверки `view.spent30dMinor`. Фикстура `WalletLoyalty`
  (`moon-view.test.ts:19`) и другие фикстуры контракта остаются: поле в контракте обязательное.

Обёртка снята без последствий для вёрстки: `MoonCard` в `pages/me/ui/me-sections.tsx:199` — тот же
элемент на том же месте, у `.root` с одним ребёнком gap не работал.

## Проверки

`typecheck`, `lint` (eslint + steiger) — чисто; prettier на изменённых — чисто; `no-nested-ternary` на
`moon-card.tsx` / `moon-view.ts` — чисто; `build` — ок. `npm test`: 2668/2668 при повторном прогоне; в
одном из трёх полных прогонов упал `app/__tests__/guest-funnel.test.tsx` › «from /match: the guest's
sheet, sign-in at the pay button…» — Луны не касается, сам файл 3/3 зелёный: флак под нагрузкой полного
прогона.

## Brain

`AURAF-0025` не трогается — все правки про «spent» делает `AURAT-0262` (манор).

Дальше: ревью манора → коммит по слову владельца.

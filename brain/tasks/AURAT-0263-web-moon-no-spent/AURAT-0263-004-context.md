# AURAT-0263-004 — Context

Код (develop `84c9279`):
- `src/entities/moon/ui/moon-card.tsx:209-226` — `MoonCard` = обёртка `.root` (flex, gap) над
  `MoonState` + `div.spent` (`t('card.spent')`, `formatUsdMinor(moon.spent30dMinor)`). Без «Spent» у
  обёртки один ребёнок — она лишняя.
- `src/entities/moon/ui/moon-card.module.css` — `.root` (1-5), `.spent` (142-153), `.spentAmount` (155-158).
- `src/entities/moon/lib/moon-view.ts:46, 92` — `MoonView.spent30dMinor`; кроме карточки не читается.
- `src/entities/moon/config/locales/*.ts` — `card.spent` по одной строке в каждом из 24 файлов.
- `en.ts:1-6` JSDoc: «sessions are "spent"» — после удаления слова «spent» в неймспейсе нет.
- Тесты: `ui/__tests__/moon-card.test.tsx:23, 40` (`$41.20`), `lib/__tests__/moon-view.test.ts:19, 44`.
  Фикстуры `WalletLoyalty` (`spent30dMinor` в `moon-level-up`, `card-top-up-api`, `first-moon`) —
  тип контракта, остаются.
- Потребитель `MoonCard` один: `pages/me/ui/me-sections.tsx:199`.

Холст: `AURAT-0255-001` п.1 — «Spent in the last 30 days» на отдельной белой карточке (Main.dc.html,
экран профиля). Значит — отступление от холста по решению владельца.

Brain: `AURAF-0025` — «Профиль: … «Потрачено за последние 30 дней: $X»» (общий для app и web пункт),
абзац «Вид веба подогнан под холст — `AURAT-0255`» (веб), контракт `spent30dMinor` (остаётся).

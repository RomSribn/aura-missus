# AURAT-0256-004 — Контекст

- Холст (`project/Main.dc.html`, `project/LevelUp.dc.html`, версия `1797105057-7e24`): у текущей фазы поверх
  луны `<circle cx=12 cy=12 r=11.3 fill=none stroke=#D9B26A stroke-width=1.4>` в том же viewBox 24×24 — край
  кольца ровно по краю viewBox (11.3 + 0.7 = 12). Будущие фазы: в карточке opacity .4, в поздравлении .35;
  в приложении везде `DIM = 0.35` — по брифу оставляем. Ряд: в карточке 22 px (как у нас), в поздравлении
  24 px с gap 4 (у нас 22) — вне задачи. Ссылка: 14 px, 600, цвет `#1E726B` = `theme.colors.tealInk`, без
  подчёркивания, по центру под кнопкой.
- `src/entities/moon/ui/MoonGlyph.tsx` — диск, освещённая часть, обод (r=10, gold, opacity .55, 0.8).
  `MoonSteps.tsx` — 8 глифов по 22 px, будущие `opacity 0.35`, ряд — одно изображение для диктора.
- `src/features/moon-level-up/ui/MoonLevelUpSheet.tsx` — `BottomSheet` с `footer` = «Got it». Показ помечается
  виденным, когда лист появляется (`use-moon-level-up.ts`), значит закрытие ссылкой запоминается так же, как
  «Got it». Хук держит `useWalletLoyalty()` — `levels` там.
- Лист монтируется в app-слое: `src/app/providers/MoonLevelUpHost.tsx`, рядом с навигатором (`navigationRef`).
  `SCREENS.MOON_LADDER` живёт только в стеке Профиля (`ProfileStackNavigator`). В `navigation-ref.ts` уже есть
  `openProfile` (вложенная навигация `MAIN → PROFILE → …`, `{ pop: true }`).
- Профиль: «How it grows» рисуется при `(loyalty?.levels?.length ?? 0) > 0` (`use-profile.ts`).
- Веб: `moon:levelUp.ladder` = «How the moon grows» во всех 24 языках (aura-web develop `e7b0a09`,
  `src/entities/moon/config/locales/*.ts`); в приложении ключа нет.

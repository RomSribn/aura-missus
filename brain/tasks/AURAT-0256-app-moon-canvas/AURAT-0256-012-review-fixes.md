# AURAT-0256-012 — Замечания ревью манора (владелец: «передай»)

2026-12-13. Исправлено в задаче, всё в индексе, не закоммичено:

1. Тест `navigateToMoonLadder` в `app/navigation/__tests__/navigation-ref.test.ts`: MAIN → PROFILE →
   MOON_LADDER, `initial: false`, `{ pop: true }` — закрепляет «Назад» на Профиль.
2. `theme.ts`: градиенты Луны (`moon`, `moonTicket`, `moonOrb`) перенесены выше JSDoc `tarotSpread` — у
   `tarotSpread` снова своё описание.
3. `MoonGlyph`: проп `glow` → `glowRadius` (радиус в px); вызовы в `MoonCard`, `MoonLevelUpSheet`,
   `MoonAfterOfferNote`.
4. `colors.plum2` `#241634` (веб `--plum-2`); подставлен во все шесть мест `theme.ts`.
5. Android 7–8 без внешней тени и свечения — записано в `011-execute.md` как принятое владельцем.

Вне задачи (манор): общий `TextLink` в `shared/ui` — отдельная чистка.

Проверки: tsc — чисто; lint `--max-warnings 0` — чисто; Jest — 306 наборов, 3896 тестов, зелёные.

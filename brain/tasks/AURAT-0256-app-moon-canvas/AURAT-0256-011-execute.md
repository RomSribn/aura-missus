# AURAT-0256-011 — Execute

2026-12-13, slave-2, ветка `feature/AURAT-0256-moon-canvas`. Код **не закоммичен**, всё в индексе — на ревью
манора; мёрж только по «да» владельца.

## Сделано (по `005` ред. 2 + решения `009`)

- **theme:** `colors.moonLight` `#E8C783` (свет Луны — заливка и свечение), `colors.goldEdge` `#E6C989`;
  `gradients.moon` (plum → `#241634`, 150°), `gradients.moonTicket` (goldLight → card, 100°, до 85%),
  `gradients.moonOrb` (радиальный `#3E2858` → plum 60% → `#241634`); `moon.cardShadow`, `moon.orbShadow`,
  `moon.glowAlpha` (.55).
- **lint:** `moonLight` и `goldEdge` — только заливка (`FILL_ONLY_COLOR`), пробы в `palette-lint-probe.tsx`.
- **MoonGlyph:** свет — `moonLight` (диск и Path), обод gold .55; `ringed` — кольцо r 11.3, gold, 1.4; `glow` —
  радиус `drop-shadow` холста: круг под диском с нативным `boxShadow` (blur ×2, moonLight .55).
- **MoonSteps:** `ringed={step === level}` (на 0 нет), `DIM` 0.35 → 0.4, 22 px.
- **MoonCard (экран 1):** свечение 9 у луны 56; фон `gradients.moon`; тень `moon.cardShadow`; черта 1px.
- **MoonPriceCard (экран 2):** `Gradient moonTicket`, рамка `goldEdge`, луна 40 в поле 44.
- **MoonLevelUpSheet (экран 3):** круг `moonOrb` + `orbShadow`, свечение 14 у луны 84, плашка ряда
  `gradients.moon`; ссылка «How the moon grows» (tealInk 14/600, role link) под «Got it» при `onOpenLadder`.
  `useMoonLevelUp` → `hasLadder` (`levels` не пусто). `MoonLevelUpHost`: `close()` + `navigateToMoonLadder()`
  (`navigation-ref.ts`: MAIN → PROFILE → MOON_LADDER, `initial: false`, `{ pop: true }`).
- **MoonAfterOfferNote (экран 4):** луна 34, уровень 1 (первая луна), свечение 5.
- **MoonChip (экран 5):** пилюля, паддинг 4 10 4 5, зазор 6, луна 16, body 700 12.5.
- **MoonLadderScreen (экран 6):** луна 34, рамка своей фазы `goldEdge`, примечание 12 / 17.
- **Строка:** `moon:levelUp.ladder` (`@max 30`) — 24 языка, переводы веба `moon:levelUp.ladder` как есть.

## Тесты

Новые: кольцо в карточке (одно у текущей, нет на 0), `MoonLevelUpSheet.test.tsx` (ссылка есть / нет / нажатие,
кольцо в ряду), `hasLadder` в хуке. Тест «gold на плашке» — на `gradients.moon`.
`npx tsc --noEmit` — чисто; `npm run lint` (`--max-warnings 0`) — чисто; `jest --no-watchman` — **306 наборов,
3895 тестов, зелёные**.

## OTA

Только `src/` и `.eslintrc.js`; `npx hot-updater fingerprint create` — `fingerprint.json` не изменился →
обновление по воздуху. Данных не трогаем.

## Попутно

В слоте `node_modules` были старые (`@aura/contracts` 0.38.0 при пине v0.41.0) — `npm ci`.

## Для живой проверки в маноре

Экраны 1–6 рядом с холстом: свечение лун (iOS и Android — нативный `boxShadow`), кольцо и 0.4 в обоих рядах,
градиенты карточки / круга / плашки брони, ссылка в поздравлении → лестница во вкладке Профиль, «Назад» → Профиль,
без `levels` ссылки нет.

## Android 7–8 — принято владельцем (2026-12-13)

Внешний `boxShadow` RN рисует только с Android 9 (`MIN_OUTSET_BOX_SHADOW_SDK_VERSION = 28`), а minSdk — 24. На
Android 7–8 у карточки Луны и круга поздравления нет тени, у лун нет свечения; падений нет. Владелец принял.

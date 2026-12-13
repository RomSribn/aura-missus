# AURAT-0255-004 — Context

Источники: холст (артефакт 285f534e-…, версия 1797105057-7e24: Main / LevelUp / Ladder / Book),
aura-app `fbda0aa` (`entities/moon/ui/MoonCard.tsx`, `MoonSteps.tsx`, `MoonGlyph.tsx`,
`features/moon-level-up/ui/MoonLevelUpSheet.tsx`), код веба на `e7b0a09`, tokens.css,
contrast.test.ts, shared `Sheet`.

Находки:
- Веб: `shared/ui/moon-phase` рисует луну (диск plum, освещённое --gold, ободок --moon-rim);
  кольца нет. Холст: кольцо `circle r=11.3 stroke=#D9B26A (= --gold) stroke-width=1.4`.
- Приложение (MoonCard): три каркаса. Уровень 0 — шапка без пилюли, строка `card.first`,
  ряд лун, мелкая строка `toppedUp`, справа внизу ссылка. Убывает — eyebrow шапки
  `card.waningEyebrow`, пилюля, текст `waning`/`waningEnds`, ряд, ссылка справа. Держится —
  как холст. На вершине приложение пишет `card.atTop`; в вебе такого ключа нет — правый
  столбец пуст (тексты не трогаем).
- Sheet веба всегда ставит заголовок в шапку рядом с ×; на холсте поздравления Луна над
  eyebrow и заголовком, всё по центру → нужен вариант шапки Sheet (картинка сверху).
- Иконка `clock` в shared есть. Токены: --gold-light, --gold-ink, --on-plum-2/3,
  --on-plum-tile (белый 12% — черта холста), --plum-hi. Нет: золотой рамки плашки
  (#E6C989 / #EEDDB5 на холсте) и тени сливового круга.
- contrast.test: золото — текст только на plum; --gold-ink и --teal-ink держат 4.5:1 на
  --gold-light и --card (белом).
- На холсте поздравления есть ещё карточка цены («20 min with Mia») — в списке владельца её
  нет и данных под неё в шторке нет — не делаем.
- В брони холст выделяет сумму «You save **$1.99**» teal — это разрезать строку на части
  (Trans), то есть менять текст во всех языках — не делаем (рамки задачи).

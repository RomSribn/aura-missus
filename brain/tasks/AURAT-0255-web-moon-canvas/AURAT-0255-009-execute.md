# AURAT-0255-009 — Execute

Код в slave-3 (`feature/AURAT-0255-web-moon-canvas`), не закоммичен — на ревью.
Проверки: lint (eslint + steiger), `no-nested-ternary` по тронутым файлам, typecheck, `npm test`
(155 файлов, 2651 тест), build — зелёные. Сервер не запускался.
Слот стоял на старых контрактах (0.35) — `npm ci`, теперь v0.41.0 по package.json.

## Пункты 1–4 (005/006)
- `shared/ui/moon-phase`: проп `ring` — `circle r=11.3`, `--gold`, 1.4 (как AURAT-0256).
- `shared/ui/sheet`: проп `hero` — картинка над eyebrow и заголовком, шапка столбцом по центру,
  × в углу (`.heroHead`, × в обёртке `.close`). Остальные шторки не меняются.
- `entities/moon/ui/moon-steps.*` (новый, внутри слайса): ряд из 8, 22 px, приглушение 0.4,
  кольцо у текущей, на 0 — нет.
- `moon-card.*`: три каркаса с ранними return (NoMoon / Waning / Holding), плашка «−N%»
  (--accent-strong, белый), perk строкой, мелкая строка в два столбца, черта, часы + «holds»
  слева и «How it grows» справа; «Spent» — белая карточка.
- `moon-level-up-sheet.*`: Луна 84 в сливовом круге 112 (hero), eyebrow --gold-ink, ряд на
  сливовой плашке, «Got it», «How the moon grows» — кнопка-ссылка --teal-ink.
- `moon-ladder-sheet.*`: белые карточки (min-height 54), Луна 34, своя — --gold-light +
  рамка --gold-edge, «YOU» — сливовая пилюля с золотым текстом; скидка достигнутых
  --accent-ink, будущих --ink-2.
- `moon-ticket.*`: градиент --gold-light → белый, рамка --gold-edge, Луна 40, «✓ Applied» —
  справа, --teal-ink.

## Дополнение Д1–Д6 (007/008)
- Д1 `features/book-session/ui/booking-total.tsx`: фаза — текстом (`MoonName`, новый экспорт
  `entities/moon`) в --teal-ink, как «You save»; чипа нет.
- Д2 `moon-after-offer.*`: без плашки, --ink-2 13.5, Луна 34 уровня 1 со свечением 5px; без
  выделений.
- Д3 `moon-chip.*`: Луна 16, паддинг 4/10/4/5, зазор 6.
- Д4 `shared/ui/off-chip` (moon): пилюля, Hanken 700 11, Луна 14, паддинг 2/7/2/3.
- Д5 `card.atTop` в `moon` — en + 23 языка дословно из aura-app `fbda0aa`; правый столбец
  только на верхней фазе (`level = 8`). Пустой `next` ниже вершины (порог пройден, уровень
  ещё не поднят сервером) — столбец пуст, а не «fullest».
- Д6 токены `--moon-light: #e8c783`, `--moon-glow: rgba(232, 199, 131, 0.55)`: `.lit` в
  MoonPhase и свечения (9 / 14 / 5 px). Обод, кольцо, текст — --gold.

Новые токены всего: `--gold-edge`, `--shadow-moon-orb`, `--moon-light`, `--moon-glow`.

## Тесты
`moon-card.test.tsx`: заголовок без «−5%», плашка отдельно; кольцо только у текущей и нет на
0 (по `circle[r="11.3"]`); убывание — eyebrow в шапке, `status` — текст, perk нет; поздравление
(диалог, eyebrow, кольцо, ссылка открывает лестницу); Full Moon — `atTop`, ниже вершины без
`next` — пусто; строка после оффера — New Moon (есть освещённая часть).

## Дальше
Ревью владельца в IDE → коммит → манор снимает скриншоты рядом с холстом → мёрж по «да».

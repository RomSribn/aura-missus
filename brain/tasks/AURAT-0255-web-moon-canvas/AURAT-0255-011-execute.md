# AURAT-0255-011 — Execute (правки ревью 010)

Все 7 замечаний манора исправлены, не закоммичено, в индексе обоих репо.

1. `--shadow-moon-card: 0 10px 24px rgba(52, 32, 74, 0.25)` — тень карточки Луны.
2. `--plum-surface: linear-gradient(150deg, var(--plum), var(--plum-2))` — карточка Луны, ряд в
   поздравлении, `pages/home/ui/next-session-card` (вид не меняется).
3. `--moon-orb-core: #3e2858` — центр круга поздравления.
4. `MoonSteps` без пропа `size`: `SIZE = 22` внутри.
5. `MoonName` → `MoonDiscountName`; `MoonChip` = луна 16 + `MoonDiscountName`; `index.ts`,
   `booking-total.tsx`.
6. Тест Full Moon и тест «порог пройден, уровень не поднят» — раздельно.
7. `--r-badge: 8px` — плашка «−5%»; `off-chip .root` не тронут.

Проверки: lint + steiger, `no-nested-ternary` (тронутые TS), typecheck, `npm test`
(155 / 2652), build — зелёные.

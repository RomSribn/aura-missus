# AURAT-0255-010 — Ревью манора: правки

2026-12-13, манор (владелец: «передай»), 7 замечаний:
1. Тень карточки Луны — не `--shadow-tarot`, а новый `--shadow-moon-card: 0 10px 24px rgba(52, 32, 74, 0.25)` (как `moon.cardShadow` приложения).
2. Сливовый градиент `linear-gradient(150deg, plum, plum-2)` в трёх местах (карточка Луны, плашка поздравления, `pages/home/ui/next-session-card`) — один токен `--plum-surface`.
3. Центр круга поздравления — `#3e2858` (холст), новый токен вместо `--plum-hi`.
4. `MoonSteps`: проп `size` убрать, 22 — константа внутри.
5. `MoonName` → `MoonDiscountName` («Waxing Crescent −5%»); `MoonChip` рисует луну + `MoonDiscountName`; поправить `index.ts`, `booking-total.tsx`.
6. Тест Full Moon / порог пройден — два теста, без `unmount` посередине.
7. Радиус плашки «−5%» — новый `--r-badge: 8px` вместо `--r-check`; `off-chip .root` не трогать.

Не здесь: общий вариант кнопки-ссылки — отдельная чистка.

# AURAT-0265-005 — правки по ревью манора

2026-12-13 · slave-3. Ревью манора (review-slave): две правки и одна мелочь. Слово владельца, переданное манором: «Передать; потом в develop (Recommended)» — слот правит и коммитит, манор перепроверяет и вливает в develop; голос строки советника — в `AURAT-0266` вместе с приглашением в чате; OTA — по слову владельца.

## Правки

1. Правило 3: одно число — один токен. `theme.offer.chipText` (`fontSize` 11, `lineHeight` 14) и `theme.offer.chipPaddingVertical` (2) рядом с `chipRadius`. `OffChip` и `MoonOffChip` берут их из темы, `GLYPH` = `chipText.lineHeight`. Внешний вид не изменился.
2. `catalogDiscountLine` — явный `case 'moon': return null` вместо `default`: новый вид скидки поймает tsc.
3. `use-quick-book.ts` — комментарий называет `AURAT-0266`.

Голос строки советника (`AdvisorRow`, «Имя, роль») не тронут — `AURAT-0266`.

## Гейт

prettier только на изменённых; lint (`--max-warnings 0`), `tsc --noEmit` — чисто; `jest --no-watchman` — 312 сюитов, 3985 тестов, все прошли.

## Коммит

Код — `f1474fa` в `feature/AURAT-0265-app-moon-discount-advisors` (одним коммитом: работа шага 004 и эти правки). Без push. Дальше — перепроверка манора и слияние в develop.

# AURAT-0308-008 — Правки по ревью манора

Дата: 2026-12-18. Ревью по review-slave: блокеров нет, 5 замечаний. Владелец: «Передать всё обоим (Recommended)».

1. Пустые обёртки действий (проба не состоялась, советника нет в каталоге): `PastItem` и `SessionDetail` рисуют блок,
   только если в нём есть действие. Тест страницы — ни одного пустого `div` в строке и на экране.
2. `SessionDetail` считает `trialNeverRan` один раз; `HeroStatus` и `HeroDate` получают флаг; отзыв — по `reviewable`.
3. Новый `widgets/session-detail/lib/__tests__/not-held.test.ts`.
4. `saving.test.ts` — два теста вместо одного.
5. `labels.test.ts` — «a trial whose countdown never began runs from its start» отдельно.

## Круг 2

Правка 1 вложила тернарник в ветку другого (правило 10 — и в JSX). Кнопки вынесены: `FinishedActions` (виджет, ранний
возврат) и `PastActions` (страница). В списке о пустоте решает `PastItem`: `PastSessionRow` рисует обёртку по
`children`, а элемент, который вернёт `null`, всё равно истинный.

По той же мерке разобраны два старых места в `session-detail.tsx`: `ScheduledActions` и `SavedRow`. Разметка та же.

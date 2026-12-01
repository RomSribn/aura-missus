# AURAT-0226-012 — pay-actions cleanup

Date: 2026-12-01. Владелец при ревью в IDE: «что за пиздец это в pay actions?» — вложенные
тернарники `balanceLine` (с `AURAT-0107`, df67883), так же — текст кнопки и выбор действий.

Сделано в `features/pay/ui/pay-actions.tsx`, поведение то же:
- `BalanceAmount` — сумма баланса ранними return (неизвестен / не хватает / сумма / останется).
- `PayLabel` — слова кнопки: прогресс, «Pick a time», «Confirm & pay $X» / «Pay $X & start now».
- `PayButtons` — что платит: карта, сверх максимума карты, «пополните в приложении», кнопка
  баланса — ранними return.
- `PayActions` — гость (ранний return) и вошедший, без вложенных тернарников.

lint ✓, prettier ✓, typecheck ✓, vitest 134 / 2313 ✓. Файл тот же, что у slave-1 (0216) — при
конфликте согласовать через манор.

## Правило (владелец: «запиши это в свои общие правила»)

- `aura-web-manor/.claude/aura-web-build-rules.md` — hard rule 10 «Branching reads top to
  bottom»: без вложенных тернарников; три и больше исхода — функция / компонент с ранним
  return или таблица в `config/`; компонент с вариантами — ранний return на вариант; код,
  который задача трогает, приводится к правилу в этой задаче. Файл вне git; копия до правки — в
  scratchpad сессии.
- По правилу почищены ещё четыре старых места в файлах этой задачи: `use-book-session.ts`
  (`statusOf`), `use-advisor-page.ts` (`moreReviewsOf`), `use-home-page.ts` (`homeSide`).
  `eslint --rule no-nested-ternary` по файлам диффа — 0.
- В lint правило не включено: на develop 70 мест — отдельная задача (ID — в aura-app-manor).
- Правила приложения (`aura-app-manor/.claude/aura-build-rules.md`) — близнец; сообщено манору.

## Ответ манора (manor-1d)

- Правило перенесено в приложение: hard rule 6 в `aura-app-manor/.claude/aura-build-rules.md`,
  коммит воркспейса `d5b77d1`. Формулировку правила 10 веба не менять.
- `no-nested-ternary` в lint — позже, на обоих клиентах, по команде владельца; не в 0226.
- Разнос (`BalanceAmount`, `PayLabel`, `PayButtons`, `statusOf`, `moreReviewsOf`, `homeSide`) — ок.

# AURAT-0279-007 — Код

Date: 2026-12-15. Коммит веба `6acc793` на `feature/AURAT-0279-web-quiz-own-daily-card` (от develop `3efd061`).

## Что сделано

- `pages/start/model/use-quiz-card.ts` (новый) — `useQuizCard()`:
  - вошёл → карта `useDailyCard()`, при ошибке — `off`;
  - гость → `useGuestCard()`;
  - `auth = loading` → `loading`, запросов нет.
- `use-start-page.ts` и `use-card-step.ts` берут `QuizCardView` (тот же вид, что `GuestCardView`).
- Ритуал всегда (`skip` — только `cardSeen`), `markDrawn` квиз не зовёт (владелец, `006`).
- `entities/tarot`:
  - `useGuestCard` — только при `auth = guest`; иначе `loading`, запроса нет.
  - `useClaimGuestCard` возвращает `claiming`:
    - `claim` с общим `fixedCacheKey` (`GUEST_CLAIM_KEY`);
    - карту вкладки *забирает* (`takeGuestCard`: прочитать и стереть) до запроса — кто первым забрал, тот шлёт
      единственный `claim`;
    - ждём, пока `claim` идёт или ещё не начат при карте во вкладке.
  - `useDailyCard` сам зовёт `useClaimGuestCard` и не читает `/daily`, пока `claiming`. Ожидание не вечно:
    - карты во вкладке нет → не ждём;
    - карта есть → `claim` начинает этот же хук, ожидание кончается с его ответом или ошибкой.
  - Ответ `claim` кладётся в кэш `getDailyCard` — `GET` после него не уходит.
  - `app/session` по-прежнему зовёт `useClaimGuestCard` для экранов без карты (бронь).
- Мелочь: карта вкладки стирается в начале `claim`, а не в `finally`. Перезагрузка посреди `claim` карту
  больше не повторит — «одна попытка на карту», как и было.

## Тесты

- `entities/tarot/model/__tests__/use-daily-card.test.tsx` (новый):
  - вошёл, гостевой карты нет → `/daily` сразу;
  - карта во вкладке → сначала `claim`, `/daily` не уходит вовсе, карта — из ответа `claim`;
  - `claim` 400 → `/daily` после него;
  - гость → ни чтения, ни `claim`.
- `pages/start/model/__tests__/use-quiz-card.test.tsx` (новый):
  - гость — гостевая, `/daily` не просится;
  - вошёл — карта `/daily`, гостевая не просится;
  - ошибка `/daily` → `off`;
  - `auth = loading` → `loading`, ноль запросов.
- Прогоны:
  - `npm run lint` (eslint + steiger) — чисто;
  - `npm run typecheck` — чисто;
  - prettier на изменённых — чисто;
  - `npm test` — 180 файлов / 2874 теста, зелёные.

## Документы

`AURAF-0020-056` — дописана фраза про `AURAT-0279`. Missus не закоммичен (по wts-task — один коммит при закрытии).

## Дальше

SHA манору на ревью. Мёрж — только по слову владельца. На web-dev проверить:
- номер №4: квиз показывает «Three of Wands» и шлёт `quizCardId` `wands-03`;
- гость — гостевая, как раньше;
- вход посреди квиза — карта не подменяется случайной.

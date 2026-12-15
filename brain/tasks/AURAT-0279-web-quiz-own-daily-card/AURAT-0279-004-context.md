# AURAT-0279-004 — Контекст (код develop `3efd061`)

- `pages/start/model/use-start-page.ts` — `useGuestCard()` всегда; `withCard = status !== 'off'`;
  `useQuizFinish(card)`; `useCardStep({ guestCard, … })`.
- `entities/tarot/model/use-guest-card.ts`:
  - `useGuestCard` — карта из вкладки (`sessionStorage`) или `GET /v1/tarot/daily/guest`; статусы
    `loading | off | ready`; `off` (404 или ошибка) — квиз идёт без шага карты. Запрос уходит и при
    `auth = loading` / `signed-in` — лишний для вошедшего.
  - `useClaimGuestCard` (из `app/session`) — после входа `POST /daily/claim`, ответ кладётся в кэш
    `getDailyCard({ tz, language })`, карта вкладки забывается в `finally`.
- `entities/tarot/model/use-daily-card.ts` — `GET /v1/tarot/daily` при `signed-in`; статусы
  `none | loading | ready | error`; `drawn`, `markDrawn` (`POST /daily/drawn`, оптимистично в кэше).
  Потребители: Home, `/daily`.
- `pages/daily/model/use-daily-page.ts` — `skip` ритуала = `drawn`, замороженный в момент прихода карты;
  `onRevealed = markDrawn`.
- `pages/start/model/use-quiz-finish.ts` — `cardId: card !== null && done.cardSeen ? card.id : null`,
  черновик пишется в `sessionStorage` при выходе из квиза (до входа).
- BFF `tarot.service.ts`: `GET /daily` сдаёт карту, если на день её нет (`dealDailyCard`), — **гонка**: вошёл
  посреди квиза → `GET /daily` раньше `claim` → сдана случайная карта, `claim` уходит в «своя побеждает», и
  только что открытая гостем карта пропадает. Сейчас её нет только потому, что `useDailyCard` смонтирован лишь
  на Home и `/daily`, а вход из квиза обычно в шторке брони.

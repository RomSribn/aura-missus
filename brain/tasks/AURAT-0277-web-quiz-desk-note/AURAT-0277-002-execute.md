# AURAT-0277-002 — Исполнение

2026-12-15. Слот aura-web-manor `slave-3`, ветка `feature/AURAT-0277-web-quiz-desk-note` (от develop `fffd22c`).

## Коммиты (master)

- `08771f7` — `@aura/contracts` `v0.46.0` (отдельный коммит, правило 6).
- `49f5e13` — задача.

## Что сделано

1. **Вопрос — только вопрос.** `use-quiz-finish.ts`: `question` = готовый вопрос на языке человека или его
   текст. `lib/compose.ts`, его тест и ключи `compose.*` (24 языка) удалены. Шторка брони и
   `/start/result` показывают `AskedQuestion.text` — то есть только вопрос.
2. **`quiz`.** `lib/desk-quiz.ts` (`deskQuizOf`): `topic` — `area.options.<area>`, `situation`,
   `pickedQuestion` — по-английски (`t(key, { lng: 'en' })`), `cardId` — только при `cardSeen` и по форме
   `TarotCardId`. Пустое поле — нет поля; без полей — нет `quiz`. Метки — одной строкой и в пределах
   `SESSION_QUIZ_*_MAX_LENGTH`, чтобы `BookSessionRequest.parse` не уронил бронь.
3. **Хранение.** `AskedQuestion.quiz?` в том же `aura.ask.question` (`sessionStorage`), срок — вопроса
   (30 мин), битый/старый `quiz` отбрасывается без вопроса. Путь: шторка → `usePay` / `useTrialStart` →
   `PayAttempt.quiz` → `bookSession` (`...(quiz === null ? {} : { quiz })`); для карты — в записи
   `PendingBooking` (sessionStorage) и на `/checkout`. Ни URL, ни аналитики, ни логов.
   Попутно: `/checkout` после брони теперь тоже делает `forgetQuestion()` — иначе вопрос и `quiz`
   доехали бы до следующей брони в табе в пределах 30 мин.
4. **Владелец (Б):** крестик в шторке убирает только `question`; `quiz` уходит всё равно.
5. **`card.note`** — «Your advisor will see this card and look at it with you.» на всех 24 языках. Другие
   строки, обещающие карту или ситуацию в вопросе, не найдены («Leave your question out of this booking»
   верна — убирается именно вопрос; раскрытие квиза — в политике, §9 спеки 0276).
6. **Знак** — `zodiacSignOf` из контрактов; своя таблица `SIGN_DATES`, `ZODIAC_SIGNS`, `lib/sign.ts` и его
   тест удалены, тип `ZodiacSign` — из контрактов. Ключи `ARIES…PISCES` и картинки `AURAT-0278` не
   тронуты (`SIGN_ART`, `SIGN_GLYPHS` остались).
7. **`OWN_QUESTION_MAX_LENGTH`** удалён: свой вопрос ограничен `QUESTION_MAX_LENGTH` (250).

## Проверки

- `npm run lint` (eslint + steiger) — чисто; `npm run typecheck` — чисто; `npm run build` — собирается.
- `vitest run` — 2865/2865 (два полных прогона подряд; в первом прогоне один тест упал разово и не
  воспроизвёлся).
- Новые/правленые тесты: `desk-quiz.test.ts`, `model/__tests__/use-quiz-finish.test.tsx` (немецкий:
  вопрос по-немецки, `quiz` по-английски), `question.test.ts` (`quiz` в черновике), `pending.test.ts`
  (`quiz` в записи карты), `quiz-funnel.test.tsx` (sessionStorage, шторка без ситуации и карты, тело брони
  пробы с `quiz` и **без** `question` после «leave it out»), тест переводов (`app/config`).

## Порядок выкатки

По §8 спеки 0276: BFF `AURAT-0276` — на bff-dev раньше, чем этот код попадёт в develop веба. Старый BFF
`quiz` молча срезает — бронь не ломается, но ситуация и карта до стола не дойдут.

## Дальше

Ревью манора → слово владельца → мёрж (манор).

# AURAT-0276-003 — Контракт v0.46.0 и BFF сделаны

2026-12-15, slave-1. По одобренной спеке `001` с правками `002`.

## Контракт — `aura-contracts`, ветка `feature/v0.46.0-quiz-desk-note`, коммит `dec641b`

Локально, **не запушено, тега нет** (ждёт слова владельца на публикацию).

- `session.ts`: `SessionQuizContext` (`topic` ≤ 60, `situation` ≤ 120, `pickedQuestion` ≤ 250 — trim, одна
  строка: запрещены `[\p{Cc}\p{Zl}\p{Zp}]`; `cardId: TarotCardId`), `SESSION_QUIZ_*_MAX_LENGTH`,
  `BookSessionRequest.quiz` — необязательное. `Session` не менялся.
- `zodiac.ts` (новый): `ZODIAC_SIGNS` / `ZodiacSign` (значения как в приложении и вебе), `ZODIAC_SIGN_DATES`
  (таблица веба, месяцы с 1), `zodiacSignOf(birthDate)` — несуществующий день, не `YYYY-MM-DD` → `null`.
- `package.json` 0.46.0, README: таблица модулей, абзац `v0.46.0`, `zodiac` в списке исключений «без логики».
- typecheck, build — чисто; проверка на собранном `dist`: стыки знаков, 29.02, Козерог через год, мусор,
  переносы строк, U+2028, длины.

## BFF — ветка `feature/AURAT-0276-quiz-desk-note`, коммит `728bfba` (от develop `c8bb644`)

- Миграция `20261215120000_session_quiz`: четыре nullable `TEXT` в `sessions` — `quizTopic`,
  `quizSituation`, `quizPickedQuestion`, `quizCardId`. Только `ADD COLUMN`, без default и бэкфилла.
  `prisma migrate diff` миграций против схемы — пусто.
- `sessions/session-quiz.ts`: `SessionQuiz`, `toSessionQuiz` (пустая метка — нет поля, пустой квиз — `null`).
  `SessionRecord.quiz`, `book` пишет колонки рядом с `question`; повтор не пишет (как вопрос). Для окон пробы
  квиз не вопрос — `trialHeldMinutes` / `askedAt` смотрят только `question`.
- `notices/desk-client-note.ts`: блоки «About the client» (`Name`, `Born: 21 May 1994 (32) · Gemini`) и «Web
  quiz» (`Topic`, `Situation`, `Picked question`, `Card of the day: <имя> — <ключевые слова>`); каждая строка
  в `> `, управляющие символы, U+2028, U+2029 → пробел; нет значения — нет строки, нет строк — нет блока.
- `DeskNoteChannel`: при `booked` / `started` (платная и проба) читает профиль (`UsersService.findById`) и
  карту (`TarotService.deskCard` — новый метод, английские имя и ключевые слова). Сбой профиля — задача
  падает и повторяется (заметка позже, не теряется); сбой карты — заметка без строки карты, warn только с
  `sessionId` и именем ошибки. Блок профиля — у всех сессий (`002` п. 1, вариант А); квиз — и без вопроса
  (`002` п. 2, вариант Б). `SessionsModule` импортирует `TarotModule` (цикла нет).
- Стирание аккаунта: `removePersonalRows` обнуляет четыре колонки вместе с `question`.
- `src/contracts`: реэкспорт `SessionQuizContext` (тип), `SESSION_QUIZ_*`, `zodiacSignOf`. OpenAPI —
  `BookSessionRequest.quiz` «never returned». README — строка о блоках заметки.
- Тесты (чистые): заметка — оба блока под `booked` / `started`, проба, без вопроса, без квиза (только
  профиль), сбой карты, сбой профиля, прочие виды ничего не читают; блоки — пропуски, переносы строк всех
  видов, возраст в день рождения и накануне, стыки знаков, не-день; контракт — trim, отказы, максимумы;
  сервис — `quiz` в репозиторий, пустые метки, не возвращается; репозиторий — запись и чтение колонок;
  стирание.
- `tsc`, `eslint`, `nest build`, `jest` — 242 набора, 3835 тестов, всё зелёное. Prettier — только
  изменённые файлы.

## Не сделано намеренно

- **Пин `@aura/contracts` в `package.json` BFF — всё ещё `v0.45.0`.** Проверено с собранным `dist` v0.46.0,
  подложенным в `node_modules`. До тега и пина ветка **не собирается из чистого клона** (`npm ci`, Docker):
  в develop — только после тега и `npm install …#v0.46.0`.
- Живая проверка (миграция на базе, заметка в Chatwoot) — в маноре после мёржа.

## Дальше

Манор: `review-backend` по `728bfba` и контракту `dec641b`. Слово владельца на публикацию контракта → push
`main` + тег `v0.46.0` → пин в BFF отдельным коммитом. develop — после ревью и слова владельца.

# AURAT-0238-008 — Правки ревью манора

Дата: 2026-12-14. Слот `slave-1`, ветка `feature/AURAT-0238-web-quiz-funnel`. Ничего не закоммичено.

## Ревью и слова владельца

Манор (скилл review-slave): поведение без ошибок, отступления `007` (дата одним полем, свой вопрос до
160, шесть проверок разом) приняты; шесть правок кода.

Владелец (AskUserQuestion манора, дословно): «Всё до коммита (Recommended)». Текст варианта: «Слот
разбивает хук квиза на узкие, берёт схему контракта, оставляет один источник числа проверок, выносит
хранилище во вкладке в shared/lib для трёх новых и правит две мелочи. Манор перепроверяет. Потом вопрос
про коммит и мёрж.»

## Что сделано

1. **Хук квиза разбит** (`pages/start/model/`, был один на 358 строк):
   - `use-quiz-route.ts` — шаг из `?step=`, `go`, `back`, замена устаревшего `?step=`, уход к подбору,
     если карта пропала на её шаге;
   - `use-quiz-answers.ts` — ответы, хранение во вкладке, тема из рекламы, `markCardSeen`;
   - `use-profile-steps.ts` — имя, дата, знак;
   - `use-own-question.ts` — свой вопрос (`open`, текст до 160);
   - `use-choice-steps.ts` — тема, ситуация, вопрос;
   - `use-quiz-finish.ts` — `composeQuestion`, `saveQuestion`, `saveProfileDraft`, переход;
   - `use-card-step.ts` — ритуал карты;
   - `types.ts` — виды шагов; `useStartPage` (77 строк) собирает тот же `StartPageView`, `ui` не менялся.
2. **Схема карты из контракта:** `GuestCard = GuestDailyCardResponse`, хранится как
   `GuestDailyCardResponse.extend({ savedAt })` (`entities/tarot/lib/guest-card.ts`).
3. **Одно число проверок:** `PROBE_LIMIT` удалён; число — длина списка вызовов `useSoonest`,
   комментарий объясняет, почему вызовы выписаны руками (правила хуков).
4. **Хранилище во вкладке:** `shared/lib/browser/tab-storage.ts` — `readTabItem`, `writeTabItem`,
   `forgetTabItem` (всё с try/catch), экспорт через `@/shared`, тест (запись/чтение/забывание,
   бросающее хранилище, недоступное хранилище). Лежит рядом с `browser/local-storage.ts` — там же
   живут остальные обёртки браузерных API. Подключены три новых хранилища: `quiz-store`,
   `profile-draft`, `guest-card-store`.
5. `optionIdOf(key)` в `lib/answers.ts` рядом с `situationKey` / `questionKey`, с тестом.
6. `MAX_DISPLAY_NAME_LENGTH` из контракта вместо `max(200)` — в черновике профиля и в ответах квиза.

## Проверки

`npm run lint` (eslint + steiger) — чисто; `npm run typecheck` — чисто; `npm test` — 172 файла,
2809 тестов, все зелёные; `npm run build` — собирается.

## Бэклог (не в этой задаче)

Шесть старых хранилищ во вкладке со своей копией `storage()` + try/catch перевести на
`shared/lib/browser/tab-storage.ts`: `entities/session/model/question-draft.ts`,
`features/auth-by-phone/model/pending-sign-in-store.ts`, `features/book-session/model/draft-store.ts`,
`features/extend-session/model/attempt-store.ts`, `features/pay/model/pending-store.ts`,
`features/pay/model/fake-psp.ts`. ID — в `aura-app-manor`.

## Дальше

Перепроверка манора, затем вопрос владельцу про коммит и мёрж. Коммиты: сначала бамп
`@aura/contracts` `v0.44.0` (`package.json`, `package-lock.json`), затем код квиза.

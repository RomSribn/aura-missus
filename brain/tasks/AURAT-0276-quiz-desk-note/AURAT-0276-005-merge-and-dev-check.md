# AURAT-0276-005 — Ревью, контракт v0.46.0, мёрж в develop BFF и проверка на bff-dev

Date: 2026-12-15 · Манор `manor-1d`.

## Ревью манора (`review-backend`)

Код хороший. Две правки, слово владельца на передачу — «Передать оба (Recommended)»:
1. Тест `zodiacSignOf` на все границы знаков: был обещан спекой §6, а стояло пять дат через `born()`.
2. Четыре позиционных параметра у `clientBlocks`.

Слот — `004`: `045b7d6` (таблица 48 случаев + 29.02 + мусор; `clientBlocks({ client, quiz, card }, today)`) и
`decde43` (пин `#v0.46.0`). Перепроверка манора на чистом пине: 15 наборов / 302 теста, включая
`app.module.spec`; lint, typecheck, build и prettier — чисто.

## Контракт

Слово владельца: «Опубликовать (Recommended)».
- aura-contracts main `8e08aa6` (merge `feature/v0.46.0-quiz-desk-note`), тег `v0.46.0` на origin.
- Lock BFF указывает на `8e08aa6`.

## Мёрж

Слово владельца: «Влить (Recommended)».
- `wts-finish slave-1` (aura-bff-manor): develop `c8bb644..a441959`.
- Шаги слота 001–004 ещё не закоммичены. Они придут при `wts-release`.

## bff-dev

- Развёрнут из `a441959` (Coolify, 10:15:46 UTC).
- Dev-база: колонки `quizTopic`, `quizSituation`, `quizPickedQuestion`, `quizCardId` на месте;
  `20261215120000_session_quiz` применена.
- Номер №4 (Ana: имя и дата рождения в профиле — из квиза) пополнен в песочнице. Бронь у Marta Nebula на 17.12 08:00 UTC,
  10 минут:
  - вопрос «What does the future hold for us?»;
  - `quiz`: Love & relationships / I'm single / What does the future hold for us? / `wands-03`.
- Ответ — 201 `SCHEDULED`, данных квиза в нём нет. В dev-базе у сессии — все четыре значения и вопрос.
- Журнал bff-dev без warn/error.
- Заметка `booked` ушла в разговор #44 (Marta ↔ Ana). Ожидаемый вид:
  - «Client's question»;
  - «About the client: Name: Ana; Born: 15 Apr 1990 (36) · Aries»;
  - «Web quiz: Topic / Situation / Picked question / Card of the day: Three of Wands — …».
  Глазами смотрит владелец в Chatwoot dev.
- Бронь отменена: баланс вернулся полностью, $40.50.

## Дальше

- Взгляд владельца на заметку.
- Веб `AURAT-0277` (веб slave-3) — после ревью манора и слова владельца. BFF на bff-dev уже стоит.
- Приёмка 0276 и `wts-release slave-1` (BFF) — по слову владельца.
- Прод: после юрпроверки (§9) — вместе с выкаткой пробы и квиза. BFF раньше веба.

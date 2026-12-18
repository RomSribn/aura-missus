# AURAT-0303-004 — Контекст

## Код (develop `0016527`)

- `trial-policy.ts` — чистые функции окон: `trialWaitLimit`, `trialLimitOutcome`, `isWaitingTrial` и т. д.
- `PrismaSessionsRepository.advanceTrial` — сердце правила: под замком советника ищет первое сообщение человека
  с начала (`trialAskedAt`), потом первое сообщение советника после него до лимита → `trialClockStartedAt = now`,
  `endsAt = now + минуты` (не дальше следующей сессии советника, `nextBoundary`).
- `activate`: у пробы с вопросом брони `trialAskedAt = now` (начало слота) — **это и есть причина бага**: вопрос
  задан при брони (`createdAt`), а засчитывается как сообщение в момент начала.
- Вызовы: хук сохранённого сообщения (`chat.onMessageStored` → `advanceTrialIn`), подстраховка `sweepDue`
  (`listWaitingTrials`), `finishIfDue` перед закрытием.
- Календарь: занятость советника и человека — `[startsAt, endsAt)` у `SCHEDULED`/`ACTIVE`; в базе
  **EXCLUDE-ограничение `sessions_no_overlap_per_advisor`** (gist, `tsrange(startsAt, endsAt)`), плюс уникальный
  индекс «одна `ACTIVE` на диалог». Значит «ждать человека» сутки с длинным `endsAt` нельзя — советник стал бы
  недоступен для записи; ожидание должно выпасть из календаря (см. `005` §3).
- `trialBarred` (`trial-eligibility.query.ts`): проба запрещена, если была проба не `UNANSWERED` или платная
  сессия. `erased-phones` хранит тот же флаг.
- Исходы: `TrialOutcome` в Prisma — `USED | UNANSWERED | NO_SHOW`; на проводе `SessionTrial.outcome` — **строка**,
  новое значение старый клиент парсит.
- Письма после пробы (`winback`): план на любой исход; `UNANSWERED` — ещё письмо-извинение; строка «проба снова
  ваша» — только при `UNANSWERED`.
- Стол: атрибут `session_state` = `active | scheduled | waiting | none` (`desk-attributes.ts`), заметки
  `postPrivateNote` по-английски, время по Киеву (`AURAT-0296`).

## Пуши

- A (`message.new`) — data-only, текст рисует клиент. D (`session.ending`) — data-only, текст в клиенте.
- **B (`sendAnnouncement`) — заголовок и текст с сервера**, тап `{ advisorId }` открывает чат советника; ходит на
  Android, iOS и веб (`AnnouncementWebPushData`), и старые версии его уже показывают. Значит пуш «ждём вас» можно
  сделать без работы в клиентах, тексты — в BFF.
- Тексты на 24 языках в BFF уже есть — письма (`src/modules/email/texts`, правила голоса и рода в `index.ts`);
  язык письма — язык согласия брони, иначе английский.

## Контракты (main `5cb5c11`, `v0.50.0`)

- `SessionTrial { minutes, clockStartedAt, outcome, extendableUntil? }`. В ожидании `Session.endsAt` — лимит
  ожидания; клиент показывает «советник подключается…».
- `MESSAGE_MARKERS` — строка, неизвестный маркер старый клиент рисует по `content`.

## Ассистент

В BFF его ещё нет (`AURAT-0300` — бриф). Наше правило считает только сообщения `direction = ADVISOR`; когда
ассистент появится, его сообщения не должны попадать в этот счёт — требование к `AURAT-0300`, в `005` §9.

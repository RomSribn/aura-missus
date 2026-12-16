# AURAT-0286 — 004 context

Код: BFF develop `a441959` (слот), контракты main `8e08aa6` (`v0.46.0`, следующий — `v0.47.0`).

## Как сейчас (факты кода)

- `getExtensionPricing` и `extend` (сервис + `extendLocked`): `status !== 'ACTIVE' || endsAt <= now` → 409
  `SessionNotActiveError`; проба без отсчёта → 409 `trial_not_started`. Продление: `endsAt = old endsAt + minutes`,
  проверка пересечения окна `[startsAt, endsAt]` с советником и с самим человеком, номер продления под замками,
  оффер на №1 у пробы (`offerAvailable`), `updateMany where status ACTIVE`.
- Финиш: `finishIfDue` по `endsAt` → `finish(EXHAUSTED, finishedAt = endsAt, trialOutcomeAtEnd)` → USED у пробы с
  отсчётом; `finishEarly` → `ENDED_EARLY`, USED.
- Задачи: `finish-<id>-<endsAt>`, `ending-push-<id>-<endsAt>`, `sync-<id>-<startsAt>-<endsAt>-<status>` —
  перевзводятся по новому `endsAt`. **`announce-<kind>-<id>` — без времени**: второй `finished` той же сессии
  схлопнется с первым (выполненные задачи держатся сутки) — маркер конца после продления в окне потеряется.
  Повторный `started` — так же.
- Маркеры: `session_started` / `session_finished` / `trial_unanswered` — строгий список в контракте.
- Desk: `syncConversation` — `kind: active.trial ? 'trial' : 'paid'` → метка `free-trial` и у продлённой пробы.
  Заметка `extended` (`desk-note.channel`): с `previousEndsAt` считает «extended by N min», без — «extended — now
  until».
- БД: `sessions_one_active_per_conversation` (уникальный, `status = 'ACTIVE'`), `sessions_no_overlap_per_advisor`
  (EXCLUDE, `SCHEDULED`/`ACTIVE`) — закончившаяся проба советника не держит, его могут занять в паузе.
- Согласие Terms пробы в пополнении: `findTrialTermsConsent` → `waiting` / `running` / `over`; `over` (FINISHED) — не
  в счёт.
- `sumPaidMinutes` = `bookedMinutes − trialMinutes` — продление в окне посчитается как оплаченное, как надо.
- Метрики `AURAT-0274-006`: `extended_share` (ext №1 FIRST_SESSION) учтёт продление в окне сам.

## Расхождения

- Веб (`0284-006` п. 3) ждёт `isFreeTrial = false` после продления — у нас desk-метка продлённой пробы всё ещё
  `free-trial`. Поручение манора: атрибуты desk `paid-session`. Решаю в спеке (§6).

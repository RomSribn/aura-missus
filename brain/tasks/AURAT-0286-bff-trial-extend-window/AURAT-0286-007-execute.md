# AURAT-0286-007 — Исполнение: контракты v0.47.0 и BFF окна продления пробы

Дата: 2026-12-16. Слот `slave-1`, ветка `feature/AURAT-0286-bff-trial-extend-window` (BFF от develop `a441959`).
Основа — `005-spec.md` с правками `006-approval.md`. Всё застейджено, **ничего не закоммичено**: коммит — после
ревью, мёрж, тег контрактов и выкладка — словом владельца через манора.

## Проверки в слоте

- `npm run typecheck` (сервер + клиент agent-desk), `npm run lint`, `npm run build` — чисто.
- `jest` — 243 набора, 3929 тестов, все зелёные.
- Контракты: `npm run typecheck`, `npm run build` — чисто. Собранный `dist/` подложен в
  `node_modules/@aura/contracts` слота. Пин BFF в `package.json` по-прежнему `#v0.46.0`; после тега — `#v0.47.0`
  (шаг манора).
- Runtime (миграция на живой БД, проба → окно → продление, Chatwoot) — только в маноре.

## Контракты (`aura-contracts`, ветка `feature/v0.47.0-trial-extend-window` от main `8e08aa6`)

- `session.ts`: `SessionTrial.extendableUntil?: string | null`; doc `SessionTrial` (окно, переоткрытие, `outcome`
  null на время блока), `ExtendSessionRequest`, `SessionPricing` (extension-pricing в окне).
- `card-top-up.ts`: doc `termsConsentSessionId` — засчитывается и в окне.
- README — абзац `v0.47.0`; `package.json` → `0.47.0`. Новых кодов и маркеров нет.
- Версии согласованы с `AURAT-0287` (slave-2): у него `v0.48.0` поверх, файлы не пересекаются.

## BFF — что сделано

- **Схема и миграция** `20261216120000_trial_extend_window`: `sessions."trialExtendableUntil"` (nullable, без
  заполнения). `prisma format` выровнял колонки модели `Session` — без смысловых правок.
- **Env** `TRIAL_EXTEND_GRACE_MINUTES` (0–30, по умолчанию 5; 0 — окна нет): `env.schema.ts`, `.env.example`,
  `deploy/env/bff.env.example`.
- **Правило** (`trial-policy.ts`): `trialExtendWindowEnd` (только `EXHAUSTED`, отсчёт был, без продлений, grace > 0),
  `trialResumable` (FINISHED — по колонке; ACTIVE с вышедшим временем до задачи финиша — тем же правилом от
  `endsAt`), `trialStillFree` (метка desk).
- **Финиш**: `finishIfDue` пишет окно и передаёт `expectedEndsAt` — `finish` закрывает только тот блок, который
  признан вышедшим (гонка с продлением в окне и с обычным продлением на последней миллисекунде закрыта).
- **Бронь**: в транзакции брони закрывается окно пробы этого диалога (`updateManyAndReturn`, под замком
  советника); устройство получает `session.updated` пробы с `extendableUntil: null`.
- **Цена** (`getExtensionPricing`): в окне — как у идущей пробы (продление №1 с оффером).
- **Продление** (`extendLocked`): ветка «возобновление» — проверки пересечений `[startsAt, now + minutes]` с
  советником и человеком, деньги и строка продления как обычно; запись `ACTIVE`, `endsAt = now + minutes`,
  `finishedAt` / `finishReason` / `trialOutcome` / окно → null; `where` принимает и `FINISHED` в окне (финиш мог
  пройти между чтением и записью); P2002 индекса «один ACTIVE на диалог» → 409.
- **После возобновления** (`afterResumed`): задачи финиша и ending-push по новому концу; announce `resumed` →
  маркер `session_started` и синхронизация desk; уведомление `resumed` вместо `extended`; WS.
- **Маркеры**: ключ announce `finished` — с `finishedAt` (`announce-finished-<id>-<ms>`), задача молчит, если
  конец уже не тот (проба переоткрыта раньше, чем маркер ушёл); старые задачи без `finishedAt` работают как были.
- **Что видит чаттер** (правка манора): приватная заметка с упоминанием назначенного — «🔔 Client is back and paid
  after the free trial — paid session until HH:MM UTC. Answer now.» (уведомление Chatwoot); маркер «started» в
  ленте; метка `paid-session` / `aura_session_kind = paid`. Staff-чат: «▶️ Resumed (paid, after the free trial) ·
  <советник> · N min» (N — купленные минуты), «until HH:MM UTC», ссылка на диалог.
- **Desk-метка** продлённой пробы — `paid` с первого продления (ответ владельца 3), и в пробе, и в окне.
- **DTO**: `trial.extendableUntil` — ISO, пока окно открыто по часам сервера, иначе null.
- **Пополнение картой**: `findTrialTermsConsent` — `running` и у `FINISHED` с открытым окном.
- **OpenAPI** и описания 409 у `extension-pricing` / `extend` — про окно.

## Тесты (новые)

`trial-policy.spec` (окно, возобновляемость, метка), `prisma-sessions.repository.spec` (переоткрытие с оффером и
обнулениями, окно закрыто, без окна, советник занят в паузе, просроченная ACTIVE, P2002, обычное продление;
бронь закрывает окно; `finish` с охраной `endsAt`), `sessions.service.spec` (DTO окна, цена в окне и вне,
переоткрытие → задачи/announce/уведомление/WS, маркер «started», молчание старого «finished», desk `paid`,
пуш при брони), `prisma-card-top-ups.repository.spec` (согласие в окне и после), `desk-note` / `staff-chat`
(`resumed`).

## Брейн

- `AURAF-0017-013` — дописано окно продления (2026-12-16, `AURAT-0286`, `v0.47.0`).

## Риски (из спеки §7)

- «Советник не ответил» у платных — защиты нет, принято (`006`); возобновлённая ведёт себя как платная.
- Гонка финиша и возобновления: WS `FINISHED` может прийти после `ACTIVE` — редкий край, веб перечитывает сессию.
- Без назначенного чаттера заметка уходит без упоминания — как все заметки BFF.

## Шаги манора (не слота)

1. Ревью (`review-backend`).
2. Слово владельца → коммит в ветки слота (BFF, контракты); тег контрактов `v0.47.0`; пин BFF `#v0.47.0`,
   `npm install`, повторный прогон.
3. Мёрж в develop → миграция → bff-dev: приёмка по §11 спеки. `desk:setup` не нужен.
4. Прод — по слову владельца; `TRIAL_EXTEND_GRACE_MINUTES` можно не задавать (по умолчанию 5).

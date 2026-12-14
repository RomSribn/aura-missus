# AURAT-0268-007 — Исполнение: контракты v0.43.0 (локально) и BFF

Date: 2026-12-14. По спеке `005`, одобрена в `006`. Ничего не закоммичено и не запушено: изменения в индексе
(BFF, брейн) и в рабочем дереве (контракты).

## Контракты — `aura-contracts`, ветка `feature/v0.43.0-session-ending-push` от `main` `667939e`

Без коммита, тега и push.

- `src/session.ts`:
  - `SESSION_ENDING_LEAD_SECONDS = 120`;
  - `SessionEndingPushData`: `type: 'session.ending'`, `advisorId: AdvisorId`, `sessionId: z.string().min(1)`,
    `endsAt: z.string().datetime({ offset: true })`;
  - `toSessionEndingPushWire`;
  - doc `Session.endsAt`: «there is no server warning» заменено ссылкой на пуш.
- `package.json` → `0.43.0`. README: абзац `v0.43.0` и строка модуля `session`.
- `typecheck` и `build` — ок. `dist` подложен в `node_modules/@aura/contracts` слота, пин BFF пока `#v0.42.0`.

## BFF — slave-2, ветка `feature/AURAT-0268-bff-session-ending-push`

- `contracts/session.ts` — реэкспорт: `sessionEndingPushDataSchema`, `SESSION_ENDING_LEAD_SECONDS`,
  `toSessionEndingPushWire`, тип `SessionEndingPushData`.
- `jobs/queues.ts`:
  - `SESSION_ENDING_PUSH_JOB = 'ending-push'`;
  - `SessionEndingPushJobData { sessionId, endsAt (мс), tokens? }`.
- `sessions/sessions.service.ts`:
  - `scheduleEndingPush` — в `afterActivated` (оба пути старта) и в `extend` (не для повтора запроса);
    `jobId ending-push-<id>-<endsAt>`, `delay = endsAt − 120 с − now`, не меньше 0;
  - `pushEndingIfDue` — ничего не шлёт, если: нет сессии; не ACTIVE; `endsAt` другой; `now ≥ endsAt`. Иначе
    `FcmSender.sendSessionEnding(userId, провод, ttl = endsAt − now, tokens)`;
  - `sweepDue` перевзводит ACTIVE с `endsAt` в `(now, now + 120 с]`; сбой одного пункта — `warn` с `sessionId`, обход
    идёт дальше.
- `sessions/sessions.repository.ts` и `prisma-sessions.repository.ts` — `listActiveEndingWithin`. Индекс
  `[status, endsAt]` уже есть.
- `delivery/fcm.sender.ts`:
  - `sendSessionEnding` — только `platform === 'android'`, data-only, `android.ttl` не меньше 1 с; повтор — по
    `tokens`, и только по устройствам этого человека;
  - `sendPing` принимает `android`, `priority: 'high'` остаётся всегда.
- `jobs/sessions.processor.ts`: `ending-push` → сервис. При `retryTokens` — `updateData({ tokens })` и ошибка, как в
  `fcm-fanout`.
- README: абзац в разделе сессий, строка `sessions/` в дереве.
- `SessionsModule` не менялся: `DeliveryModule` уже импортирован и экспортирует `FcmSender`.

## Отступления от спеки

1. **Правило «не взводить, если до конца ≤ 120 с» убрано.** Первый взвод и перевзвод подстраховкой — один вызов,
   иначе подстраховка взвела бы то, что взвод пропустил. Короче 10 минут блоков нет (`SESSION_BLOCK_MINUTES`), так что
   на деле задержка при взводе всегда больше нуля.
2. **`AURAT-0269-001` не трогал**: это путь чужой задачи. Манору для `AURAT-0269`: данные — `SessionEndingPushData`
   (`type: 'session.ending'`), «2 минуты» — `SESSION_ENDING_LEAD_SECONDS`; время отправки — `RemoteMessage.sentTime`.

## Тесты (чистый Jest)

- `sessions.service.spec`:
  - взвод при старте «сейчас» (`delay` 8 мин), при старте по расписанию и при продлении (новый `endsAt`);
  - нет взвода при брони на будущее и при повторе продления;
  - `pushEndingIfDue`: провод разбирается схемой контракта, `ttl`, сужение по `tokens`; молчит, если нет сессии,
    сессия кончилась, продлена или срок прошёл;
  - подстраховка перевзводит с `delay: 0` тем же `jobId` и переживает сбой одного пункта.
- `fcm.sender.spec`:
  - только Android (iOS и `platform: null` — нет);
  - `{ priority: 'high', ttl }`, без `notification` и `apns`;
  - `ttl` не меньше 1 с;
  - удаление устаревших и `retryTokens`;
  - повтор только по своим Android-токенам;
  - в логах нет токенов, пользователя и сессии.
- `sessions.processor.spec` (новый): передача задачи сервису, сужение повтора и ошибка.
- `prisma-sessions.repository.spec`: `where` и `orderBy` у `listActiveEndingWithin`, без отвязанных сессий.
- Мутации: без проверки `endsAt` падает 1 тест, без взвода в `afterActivated` — 2.
- Гейт: `jest` — 238 наборов, 3638 тестов, всё зелёное; `lint`, `typecheck`, `build` — ок. Prettier — на изменённых
  файлах.

## Дальше

1. Ревью манора: diff BFF (слот) и diff контрактов (рабочее дерево `aura-contracts` на ветке).
2. По слову владельца:
   - коммит контрактов, `main` + тег `v0.43.0`, push;
   - перепин BFF на `#v0.43.0`, `npm ci`, `tsc`, jest;
   - коммит BFF.
3. Мёрж в develop — по «да» владельца. Проверка в маноре на bff-dev:
   - сессия 5 минут — пуш в `T−120 с`;
   - продление переносит пуш;
   - досрочный конец — пуша нет.

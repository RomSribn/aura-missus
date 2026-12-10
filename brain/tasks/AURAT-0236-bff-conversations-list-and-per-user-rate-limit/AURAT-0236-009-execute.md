# AURAT-0236-009 — Execute

Date: 2026-12-10 · slave-2, ветка `feature/AURAT-0236-bff-conversations-rate-limit` (BFF) и
`feature/v0.37.0-conversations` (`aura-contracts`, общий клон `ai-manors/aura-contracts`). Ничего не закоммичено —
всё в индексе на ревью.

## aura-contracts `v0.37.0`

- `src/chat.ts` — `ConversationSummary { advisorId, lastMessage: Message }`, `ConversationsResponse { conversations }`
  (форма слота веба `0237`). README: строка `chat` и абзац `v0.37.0`. `package.json` → `0.37.0`. typecheck + build — ок.

## BFF

- **Список**: `GET /v1/conversations?lang=` — `ConversationListController` (модуль `chat`, свой контроллер: `ChatController`
  живёт под `/advisors`) → `ChatService.listConversations` (`ensureUser` + тот же `toDto`, что у треда) →
  `MessagesRepository.listLastVisibleByUser`: `$queryRaw` тегированным шаблоном с `JOIN LATERAL … LIMIT 1` +
  `findMany` с `MESSAGE_INCLUDE` — два запроса. Предикат «видимое сообщение» — `VISIBLE_MESSAGE` (Prisma, его берёт
  `listPage`) и `VISIBLE_MESSAGE_SQL` рядом, с комментарием. Удалённое между двумя чтениями — разговор выпадает из
  этого ответа. OpenAPI — `conversationsResponseOpenApi`; ре-экспорт `conversationsResponseSchema`.
- **Лимит**: `src/common/web/rate-limit.ts` — `keyGenerator` (Firebase только на `/v1/*` и только с `Bearer`; успех —
  `user:<uid>`, иначе `ip:<адрес>`; ничего не логирует), `max` 300 / 600 из env, `onExceeded` — `ExceededLog`: одна
  строка `warn {bucket, route}` на ключ на окно, отметки старше окна вычищаются при следующей записи.
  `src/common/auth/id-token-verification.ts` — `verifyIdTokenOnce`: исход (decoded или ошибка) на запрос в `WeakMap`,
  никогда не отклоняется. `FirebaseAuthGuard` берёт этот исход; ответы и лог — прежние. `app.setup.ts` — проводка.
  Env `RATE_LIMIT_USER_PER_MINUTE` (300) и `RATE_LIMIT_IP_PER_MINUTE` (600), целые > 0; пустое = по умолчанию.
  `@NoRateLimit()` (`RouteConfig({ rateLimit: false })`) на `receive` вебхуков chatwoot / stripe / apple / play.
- **Доки**: README (абзац «Request budget», маршрут, язык), `.env.example`, `deploy/env/bff.env.example`,
  `TECH-DEBT.md` (#12 закрыт; #39 — пересмотреть 300 после перехода клиентов; #40 — лимит в памяти процесса).

## Проверки (слот)

- `jest` — 214 наборов, 3309 тестов, все зелёные; `tsc`, `nest build`, `eslint` по изменённому — чисто (eslint по всему
  `src` ругается на `agent-desk/assets/*.js` — было и до задачи).
- Новые: `rate-limit.spec.ts` (ключ, потолок, лог раз на окно, чистка карты); `rate-limit.smoke.spec.ts` — 16 сценариев
  на `configureApp` (двое за одним IP, один с двух IP, гость 600, поддельный токен → ведро IP, сбой Firebase → 401 не
  500, `agent-desk` без Firebase, `OPTIONS` и вебхук не тратят, `429` с CORS и `Retry-After`, одна проверка токена на
  запрос, все ветки гарда); мутация ключа uid → IP роняет 4 из 16; `no-rate-limit.decorator.spec.ts` (все 4 вебхука);
  `conversation-list.smoke.spec.ts` (401, ответ парсится схемой контракта, порядок, без id Chatwoot);
  `listConversations` в `chat.service.spec.ts` (lastMessage == сообщение треда поле в поле); репозиторий —
  параметр `userId`, предикат, порядок, выпавшая строка; env-схема.

## Открыто

- В слоте `node_modules/@aura/contracts/dist` подменён сборкой `v0.37.0` (оригинал — в scratchpad). `package.json` BFF
  всё ещё `#v0.36.0`: после публикации тега — `#v0.37.0` и `npm install` (lock).
- В маноре после мёржа: `lastMessage` против последнего сообщения треда на реальной базе (удалённое последнее, все
  удалены, `system`, `sessionInvite`, вложение); живая проверка на bff-dev с вебом `0237`; манор снимает `429` по ведрам.

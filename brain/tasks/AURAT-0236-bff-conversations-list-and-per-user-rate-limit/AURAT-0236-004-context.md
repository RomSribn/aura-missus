# AURAT-0236-004 — Context

Date: 2026-12-10

## Лимит сейчас

- `src/app.setup.ts:29` — `@fastify/rate-limit` 10.3.0, `max: 120`, `timeWindow: '1 minute'`, ключ по умолчанию
  `req.ip`, хранилище в памяти (один инстанс, `AURAD-0005`). Глобальный: срабатывает на `onRequest` до гарда Nest.
- `trustProxy: 1` (`fastify.options.ts`) — `req.ip` = адрес, который видел прокси. Не трогаем.
- CORS (`@fastify/cors` 11.2.0, `web-origins.ts`, `maxAge: 600`) отвечает на preflight в своём глобальном хуке
  `onRequest`, а хук лимита — уровня маршрута и идёт позже. Проверено на установленных версиях (inject): четыре
  `OPTIONS` при `max: 2` — все `204`, без заголовков лимита, следующий `GET` — `remaining 1`. Preflight в лимит
  **не входит** уже сейчас; закрепим тестом.
- Кого лимит касается сегодня (все в одном ведре адреса):
  - вебхуки `webhooks/{chatwoot,stripe,apple,play}` — подпись проверяется в контроллере. Chatwoot ходит по
    внутренней сети без `X-Forwarded-For`, его адрес — один, при потоке сообщений он может получить `429`
    (молча, вебхук без повторов; спасает только опрос сверки);
  - `agent-desk` (свой bearer-токен, не Firebase; опрос раз в 60 с на чаттера), `backoffice` (cookie);
  - `/health`;
  - сокет `/ws` — **не** касается: `WsAdapter` принимает upgrade мимо маршрутов Fastify.
- Гард `FirebaseAuthGuard` (`APP_GUARD`) проверяет токен через `FirebaseAdminService.verifyIdToken`.
  Гостевые маршруты: `@Public()` `GET /v1/advisors`, `GET /v1/app-config`; `@OptionalAuth()` —
  доступность и цены сессий советника. Анонимного входа Firebase на вебе нет — у гостя токена нет.
- Вложения и аватары (`GET /v1/attachments/:id`, `GET /v1/avatars/:id`) — bearer, кэш браузера
  `private, max-age=86400, immutable`; открытие треда с картинками — по запросу на картинку.

## Разговоры

- `conversations` — уникальный `(userId, advisorId)`; `messages` — уникальный `(conversationId,
  chatwootMessageId)`, порядок треда — `chatwootMessageId`, удалённые — `deletedAt` не null (в тред не попадают).
- Тред: `ChatController.getHistory` → `ChatService.getHistory` → `toDto(record, advisorId, language)`
  (язык нужен только карте закрытого расклада). Маппер общий — его и берём.
- `ConversationsRepository.listAdvisorIdsByUser` уже есть; последнего сообщения нет нигде.
- Вложенный `take: 1` в Prisma на отношении — не гарантирует один запрос на всё; надёжный вариант —
  `SELECT DISTINCT ON ("conversationId") … ORDER BY "conversationId", "chatwootMessageId" DESC` через
  `$queryRaw` (покрыт уникальным индексом) + чтение этих строк с вложениями одним `findMany`.
- Контракт: `aura-contracts` `src/chat.ts` — `Message`, `HistoryResponse`, `EnsureConversationResponse`.
  Последний тег `v0.36.0`; BFF ставит `github:RomSribn/aura-contracts#v0.36.0`.

## Веб сегодня (только чтение, `aura-web` манор)

- `entities/message/model/use-conversations.ts` — тред каждого советника каталога; строка списка — последнее
  сообщение и `unread` (клиентский, «пришло за этот визит»). Серверного непрочитанного не нужно.

- `@fastify/rate-limit` 10.3.0: `keyGenerator` и `max` могут быть асинхронными функциями от запроса и ключа;
  `config: { rateLimit: false }` на маршруте (в Nest — `@RouteConfig`) снимает лимит с маршрута целиком;
  `keyGenerator` вызывается раньше `allowList`.

## Противоречий нет

Бриф манора совпадает с кодом. Уточнение: preflight уже вне лимита — менять нечего, только тест.

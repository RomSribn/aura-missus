# AURAT-0237-009 — Execute: этап 2 — список чатов одним запросом, догон по списку

Date: 2026-12-10. Ветка `feature/AURAT-0237-web-chats-one-request`.

## Коммиты / индекс

- `084917f` — `@aura/contracts v0.37.0` (отдельный коммит, правило 6). Тег опубликован BFF-слотом `0236`.
- Код этапа 2 — не закоммичен, в индексе (ждёт ревью).

## Сделано (§2–3 спеки)

- `entities/message/api/message-api.ts` — `getConversations` (`GET /v1/conversations`,
  `ConversationsResponse.parse`), кэш как у тредов (30 мин).
- `entities/message/lib/conversations.ts` (чистые): `withLastMessage` (замена / новая строка / пересортировка,
  старшее не трогает), `newestConfirmedId` (без своих `pending` / `failed`), `threadsBehind` (тред в кэше с другим
  последним подтверждённым или пропавший из списка непустой), `advisorNewsOutside` (новое от советника вне кэша;
  первое чтение — не новость).
- `model/chat-sync.ts` — `syncConversations()` вместо `syncAllThreads()` (удалён — потребителей нет):
  список (принудительно) → значок `+1` для новостей вне кэша → `syncThread` только для отставших. Список не
  ответил — больше ничего не читается. `message.new` и своя отправка — `updateQueryData` списка без запроса;
  `message.deleted` последнего сообщения списка — список перечитывается.
- `model/use-conversations.ts` — один `useGetConversationsQuery` (гостю — `skipToken`), строки только для
  советников каталога, превью — из треда в кэше, иначе `lastMessage`. Тредов не читает.
- `app/session/use-live-socket.ts` — догон зовёт `syncConversations()`.
- `AURAF-0020-023` — UI ✓ (BE ✓ — после мёржа `0236`).

## Тесты

- `lib/__tests__/conversations.test.ts` (12): порядок и новая строка, маркер, старшее; подтверждённый id; отставшие,
  своя упавшая отправка, удалённый целиком тред; новости вне кэша.
- `model/__tests__/chat-sync.test.ts` (+7): догон — 1 запрос списка + только сдвинутый тред (`?after=`); ничего не
  сдвинулось — 1 запрос; своя упавшая отправка — 1 запрос; новость вне кэша — значок; список не ответил — ничего;
  `message.new` (известный и новый разговор) и своя отправка — список обновлён и пересортирован без запросов;
  удаление последнего — перечитывание, не последнего — нет.
- `app/__tests__/chats.test.tsx` (+2): `/chats` на десктопе — 1 `/v1/conversations`, тред только открытого
  разговора; на телефоне — 0 запросов к `/messages`.
- Заглушки BFF в тестах приложения отвечают на `/v1/conversations` (`test-support/conversations.ts` —
  `conversationsOf(threads)`).
- `lint` ✓, `typecheck` ✓, `npm test` — 2476 ✓ (два прогона), `build` ✓.

## Важно для выкатки

Без маршрута BFF (`0236` ещё не в develop / не на bff-dev) список чатов на вебе — ошибка «Try again». Живая
проверка — в маноре после мёржа `0236` на bff-dev; прод веба — только после прода BFF.

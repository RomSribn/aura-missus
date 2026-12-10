# AURAT-0237-004 — Context

Date: 2026-12-10. Код — develop `e9bcfe0`; BFF — manor `fda09f2`; контракты — `v0.36.0`.

## Откуда 14–23 запроса на одно открытие

Каждое открытие у владельца — перезагрузка страницы (новый JS, пустой кэш). Вошедший человек на главной:

| Запрос | Где |
|---|---|
| каталог, `/v1/me`, кошелёк, сессии, карта дня, цены первого советника | общие данные экрана |
| `GET /v1/advisors/:id/messages` × 8 | `useConversations` — тред **каждого** советника каталога (долг `AURAT-0009`) |
| ещё × 8 (catch-up `?after=`) | сокет открылся → `onOpen: catchUp` → `syncAllThreads()` по всем треды в кэше |
| сессии ещё раз | тот же `catchUp` → `refreshSessions()` (`invalidateTags(['Session'])`) |

6 + 8 + 8 (+1) ≈ 23 — это и есть «тред дважды»: **двойное чтение — первый `onOpen` сокета сразу после загрузки**
(`app/session/use-live-socket.ts`). Тот же `catchUp` — на каждом `visibilitychange` и `online`: на iPhone каждое
возвращение в Safari из другого приложения = 8 тредов + сессии + кошелёк (`use-account-session.ts` инвалидирует
`Wallet` на каждом возврате во вкладку). Порога нет.

7 перезагрузок × ~22 ≈ 154 > 120/мин на IP → `429`.

## Остальное

- RTK Query: `setupListeners` не вызывается — `refetchOnFocus/Reconnect` выключены; `refetchOnMountOrArgChange` —
  по умолчанию `false`; `keepUnusedDataFor` — по умолчанию 60 с (тред 30 мин, страница истории 0). Внутри SPA
  при смене экрана общие данные перечитываются, только если пролежали без подписчика > 60 с.
- `429` в вебе: `base-query.ts` кладёт `retryAfterSeconds`; читают его только оплата картой
  (`card_top_up_too_many_starts`) и промокод — оба мутации со своим кодом. Запросы чтения на `429` просто падают →
  «Couldn’t load advisors» (`pages/{home,match,advisors}`).
- CORS: `429` дойдёт до JS. `@fastify/cors` — хук экземпляра `onRequest`, `@fastify/rate-limit` — хук маршрута
  (`onRoute`), хуки экземпляра идут раньше — заголовки CORS уже стоят; `Retry-After` в `exposedHeaders`
  (`web-origins.ts`). Тело ответа лимита без `code`.
- Открытый тред: `refreshThread` при открытии (не раньше 5 с после загрузки), опрос `syncThread` раз в 30 с, пока
  вкладка видна (`widgets/chat-thread`). Не трогаем.
- Значок Chats (`chatLive.unread`) — «пришло за этот визит» (`AURAT-0105-006` §1); счётчиков на сервере нет и не
  будет (вне `0236`).
- Контракта `GET /v1/conversations` ещё нет; BFF-слот `0236` (сессия «Rate limit conversations в BFF») только
  начал. Форму предлагаем отсюда — `005-spec.md`.

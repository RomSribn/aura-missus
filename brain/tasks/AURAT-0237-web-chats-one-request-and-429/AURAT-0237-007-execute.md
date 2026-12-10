# AURAT-0237-007 — Execute: этап 1 (без BFF) — 429, склейка догона, кэш 10 мин

Date: 2026-12-10. Ветка `feature/AURAT-0237-web-chats-one-request` (от develop `e9bcfe0`), не закоммичено — в индексе.

## Сделано

**§6 — `429`** (`shared/api/rate-limit.ts`, новый):
- общая пауза страницы: `pauseForRateLimit(retryAfter)` (нет заголовка — 3 с, кап 60 с; `shared/config/rate-limit.ts`),
  `waitOutRateLimit(signal)` — ждёт конца паузы, растущую паузу тоже, прерывается `AbortSignal`;
  `useRetryingSoon()` (`useSyncExternalStore`); `retryAfterOf` — один на оба транспорта.
- `base-query.ts`: `GET` ждёт паузу перед отправкой; `GET` + `429` без кода → пауза, ожидание, **один** повтор
  (токен берётся заново — ожидание могло пережить первый); второй `429` — ошибка и продление паузы. `429` с кодом и
  любая мутация — как было, сразу.
- `bff-file.ts` (`fetchBffFile` — вложения, аватары): то же ожидание и один повтор.
- Строка: app layout, `aria-live="polite"`, всегда в DOM, пустая без паузы — «Lots of requests right now — we’ll
  retry automatically.» (`app.retrying`, 24 языка).
  - Отступление от спеки: строка в namespace `app` и компонент в `app-layout.tsx`, а не `shared/ui` — один
    потребитель. `aria-live`, а не `role="status"`: второй `status` рядом со статусами экранов ломал
    `findByRole('status')` в тестах промокода и профиля — и был бы двусмысленным для ассистивных технологий.

**§3 — склейка поводов** (`app/session/catch-up.ts`, `app/config/catch-up.ts`): `createCatchUpScheduler(run)` —
правило из спеки: поглощение во время догона и < 2 с после его начала; ≥ 30 с от отметки — сразу; в окне — один
отложенный в конце окна; первый сокет до любого догона — `chats` (только чаты), иначе `full` (чаты + сессии +
кошелёк); повод в окне поднимает ожидающий `chats` до `full`. `use-live-socket.ts`: сокет, вкладка, `online` → `ask`;
при смене человека — `stop` и новый планировщик; при размонтировании/выходе — `stop`. Инвалидация `Wallet` на
возврате во вкладку убрана из `use-account-session.ts` — теперь в догоне.
- На этапе 1 «чаты» в догоне — по-старому `syncAllThreads()` (треды в кэше); на этапе 2 — `syncConversations()`.

**§5 — кэш**: `baseApi.keepUnusedDataFor = API_CACHE_SECONDS` (10 мин, `shared/config/cache.ts`); слоты —
`AVAILABILITY_CACHE_SECONDS = 60` (`entities/session/config/booking.ts`).

## Тесты

- `shared/api/__tests__/rate-limit.test.ts` (9): один повтор через `Retry-After`; второй 429 — ошибка, третьего нет;
  параллельный `GET` ждёт; отмена во время ожидания — запроса нет, промис завершён; `POST` и 429 с кодом — сразу;
  без заголовка 3 с, 600 → 60 с; `useRetryingSoon`; файл ждёт и повторяет.
- `app/session/__tests__/catch-up.test.ts` (6): сокет сразу после загрузки → 0, в конце окна `chats`; iPhone
  «2 мин в другом приложении» (вкладка + сеть + сокет за 1 с) → один `full` сразу; поводы в окне → один в конце;
  повод после первого сокета → `full`; догон в процессе поглощает; `stop` — ничего не стреляет.
- `lint` ✓, `typecheck` ✓, `npm test` — 145 файлов / 2447 тестов ✓, `build` ✓.

## Дальше

Этап 2 — после тега `v0.37.0` (BFF-слот: написан, ждёт «да» владельца на публикацию): бамп тега отдельным
коммитом, `getConversations`, `useConversations` на списке, `syncConversations` в догоне, обновление списка из
`message.new` / отправки, тесты из §7.

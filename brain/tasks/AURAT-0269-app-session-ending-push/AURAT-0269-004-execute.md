# AURAT-0269-004 — Код по спеке `002` и правкам `003`

Date: 2026-12-14. Слот slave-1, ветка `feature/AURAT-0269-app-session-ending-push` (от develop `ad69780`). Код в
индексе слота (`git add -A`), **не закоммичен** — до слова манора.

## Что сделано

**Контракты.** `@aura/contracts#v0.43.0` (lock: `bc9eb1c`). `EXTEND_PROMPT_SECONDS = SESSION_ENDING_LEAD_SECONDS`.

**Сущность `entities/session`.**
- `model/session-reads.ts` — `subscribeToSessionReads` и `publishSessionRead`.
- `fetchSessions` / `fetchActiveSession` публикуют каждый успешный ответ с `requestedAt` (`Date.now()` до
  запроса). Ошибка не публикуется. Слушатель, который бросил исключение, не ломает ни чтение, ни других.
- Сущность только сообщает, что прочитала; решает `features/push`.

**`features/push`.**
- `lib/session-alarm.ts`: `setsLocalAlert(settings, os)`. iOS — всегда. Android — только при `alarm === ENABLED`,
  будильник тогда всегда точный. Без точных будильников `armAlert` не взводит сигнал и снимает прежний.
- `lib/session-notice-data.ts`: метка в `data` каждого `session-*` — `notice` (`timer` / `alert`), `endsAt`,
  `drawnAt`. Чтение метки назад; уведомления до этой сборки узнаются по каналу.
- `model/session-notifications.ts`:
  - `alertOf` — один сигнал для будильника и для пуша; в заголовке число минут, оставшихся на самом деле
    (`ceil`, от 1 до 2);
  - реестр «тред на экране» по `advisorId` (`markThreadWatched` / `isThreadWatched`);
  - метки в таймере и сигнале.
- `model/session-ending-push.ts`: `handleSessionEndingPush` (фон — первым в `handleBackgroundMessage`) и
  `subscribeToSessionEndingPushes` (передний план). Пуш отбрасывается:
  - никто не вошёл;
  - поздний (по `serverNow`);
  - тред консультанта на экране;
  - сигнал на этот `endsAt` уже в шторке;
  - нет права на уведомления.
  Иначе — `cancelTriggerNotification`, затем `displayNotification`.
- `model/advisor-name.ts` — имя консультанта из каталога (догрузка в холодном JS), `null` → «Your advisor».
- `lib/session-reconcile-plan.ts` — чистый план сверки:
  - судит только при `requestedAt > drawnAt` (правка 1); без `drawnAt` — всегда;
  - чтение одного консультанта судит только его уведомления;
  - сессии нет / кончилась → `end`, другой `endsAt` (или нет `endsAt`) → `redraw`, тот же → ничего.
- `model/session-reconcile.ts`:
  - `reconcileSessionNotifications(read)` — в общей очереди `enqueue`;
  - `redraw` — снять будильник; таймер (Android) или снять показанный сигнал (iOS); взвести сигнал, если тред
    не на экране;
  - `checkSessionNotificationsWithServer` — свой `fetchSessions` только при `BILLING_ENABLED`, входе и хоть одном
    `session-*` на телефоне; ошибка → ничего; при живой подписке сверку делает она (без двойной);
  - `handleSessionNoticeDelivered` — DELIVERED только сигнала (правка 2); фон — через
    `handleNotificationBackgroundEvent`, передний план — `onForegroundEvent` в подписке;
  - `subscribeToSessionReconcile` — чтения, вход, возврат из фона, DELIVERED на переднем плане.
- `use-session-notification` отмечает тред на экране (`appActive && onScreen`), снимает отметку при
  размонтировании.
- `PushBootstrap` — `subscribeToSessionEndingPushes`, `subscribeToSessionReconcile`.

**Jest-мок notifee** (`jest.setup.js`): `getTriggerNotifications`, `cancelDisplayedNotification`,
`EventType.DELIVERED`.

## Тесты

- `session-ending-push.test.ts` (15): показ на месте таймера, снятие будильника до показа, «1 minute left» у
  опоздавшего, без имени, фон и передний план. Отбрасывание: чужой `type` и битый `endsAt`, поздний, поздний по
  часам сервера при отстающем телефоне, тред на экране, сигнал уже показан (и старый — по каналу), выход, нет права.
  Таймер в шторке сигнал не останавливает.
- `session-reconcile.test.ts` (24):
  - сессии нет / `FINISHED` / прошёл конец → снято;
  - другой `endsAt` → таймер и сигнал под новый конец; тред на экране → без сигнала;
  - iOS → снят показанный сигнал;
  - старое уведомление без `endsAt` → перерисовано;
  - тот же `endsAt` → ничего;
  - чтение консультанта не трогает чужие и снимает его прежнюю сессию;
  - **гонка (правка 1):** запрошено до рисования → ничего; после → как обычно; учитывается самая поздняя часть;
  - сервер не ответил → ничего; без `session-*` → нет запроса; вышел → нет запроса;
  - подписка: любое чтение сверяет, вход и возврат из фона спрашивают, своё чтение — одна сверка;
  - **DELIVERED (правка 2):** сигнал → чтение и сверка (фон, передний план, старый — по каналу); таймер и чужие →
    запроса нет.
- Проверено ломанием кода: убранное правило `requestedAt > drawnAt` роняет 2 теста; DELIVERED на любом
  `session-*` роняет тест таймера.
- `sessions-api.test.ts` (+4): публикация списка и сессии консультанта, ошибка не публикуется, сломанный
  слушатель.
- `session-notifications.test.ts`: метки в `data`; без точных будильников сигнал не взводится и прежний снимается;
  iOS взводит без них.
- `use-session-notification.test.tsx` (+2): отметка тред на экране / в фоне / под другим экраном / ушёл.

## Гейт

`npm run lint` (max-warnings 0) ✓, `tsc --noEmit` ✓, `jest --no-watchman` — 317 наборов, 4081 тест ✓, prettier на
изменённых файлах ✓.

## Выпуск

Только JS: `android/`, манифест, `fingerprint.json`, натив не тронуты. Нового хранилища нет — только поля `data`
уведомления, старый JS их не читает → **OTA** на Android, iOS — со следующей сборкой. Новых строк нет.

## Для живой проверки манора

1. Android 14+, точные будильники не разрешены, экран выключен, bff-dev. Сигнал приходит из пуша вовремя, звенит
   один раз, тап открывает шторку продления.
2. Точные разрешены — звенит один раз (будильник или пуш, кто первый).
3. Сессию завершили раньше или продлили не из приложения, пока оно закрыто. После старта нет ни старого сигнала, ни
   старого счётчика. Продление → таймер под новый конец.
4. Тред сессии открыт — пуш не звенит.

# AURAT-0268-004 — Контекст (код develop `8210fd8`, приложение develop `05deabb`, контракты `v0.42.0`)

## BFF

- Отложенные задачи сессий — одна очередь `sessions`, разбор по имени задачи в `jobs/sessions.processor.ts`.
  Образцы: `finish` (`finish-<id>-<endsAt>`, устаревшая после продления видит новый `endsAt` и ничего не делает),
  `remind` (`remind-<id>-<startsAt>`, `startsAt` в данных задачи, подстраховка в `sweepDue` перевзводит её тем же id).
  Очередь: 5 попыток, экспонента от 1 с.
- Сессия становится ACTIVE двумя путями, оба сходятся в `afterActivated` (`scheduleFinish` там же). Продление —
  `extend` → `scheduleFinish`. Досрочный конец — `finishEarly`, по сроку — `finishIfDue`.
- FCM — `delivery/fcm.sender.ts`:
  - `message.new` — data-only, на iOS `content-available`, `apns-priority: 5`; текст рисует приложение.
  - `wallet.changed` (`AURAT-0248`) — data-only, **только Android** (`platform === 'android'`), `priority: high`.
  - `announcement` — единственный пуш с текстом, текст пишет оператор, канал `announcements`.
  - Отказы по токенам: устаревшие удаляются, конфигурация — `error`, временные — `retryTokens`; логи: код, платформа,
    число.
- Язык человека на сервере — только `users.chatLanguage`: пишется при отправке сообщения, до первой отправки `null`.
  Строк пушей на сервере нет. Имя советника — в каталоге `advisors`.
- `BILLING_ENABLED`: без флага сессий нет, пуш естественно спит.

## Приложение

- `features/push/model/background-message-handler.ts`: `wallet.changed`, иначе `advisorId` → уведомление о сообщении.
  `advisorIdFromPushData` разбирает `MessagePushData` (`type: 'message.new'`), так что сборка без `AURAT-0269`
  молча бросит пуш с другим `type` — не покажет «новое сообщение».
- Сигнал `AURAT-0264`: `createTriggerNotification`, id `session-<sessionId>`, канал `session-ending`, срок
  `конец − EXTEND_PROMPT_SECONDS` (`entities/session/config/constants.ts`, 120). На iOS — тот же локальный триггер
  (`UNTimeIntervalNotificationTrigger`), его система не откладывает; опаздывает только Android без точных будильников.

## Контракты

- `chat.ts`: `MessagePushData` (`type: 'message.new'`), `AnnouncementPushData`; `loyalty.ts`: `WalletChangedPushData`
  + `toWalletChangedPushWire` — образец «схема + сборщик провода». Виды пушей — через точку.
- Публикация: ветка `feature/vX.Y.Z-…` в общем клоне, тег — по слову владельца, затем перепин BFF (`AURAT-0254-008`).

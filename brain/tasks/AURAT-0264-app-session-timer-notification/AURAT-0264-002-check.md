# AURAT-0264-002 — Сверка с кодом develop `863a0e1` и спека

Date: 2026-12-13. Слот slave-1, ветка `feature/AURAT-0264-app-session-timer-notification`. Кода ещё нет.

## Что есть в коде

- `@notifee/react-native` 9.1.8. Нужное есть в типах: `showChronometer`, `chronometerDirection: 'down'`, `timestamp`,
  `ongoing`, `onlyAlertOnce`, `timeoutAfter`, `AlarmType.SET_AND_ALLOW_WHILE_IDLE` / `SET_EXACT_AND_ALLOW_WHILE_IDLE`,
  `getNotificationSettings().android.alarm`.
- Ядро notifee (AAR) уже объявляет `SCHEDULE_EXACT_ALARM` и `POST_NOTIFICATIONS`. Своё в манифест не добавляю —
  **натива нет, только JS → OTA**.
- `features/push`: каналы `messages` / `announcements` / `moon` (moon создаётся лениво, переименуется с языком),
  напоминания Луны через `createTriggerNotification`, цели тапа `TapTarget` + `tapDataOf` / `tapTargetFromData`,
  `subscribeToNotificationTaps(TapNavigation)` из `app/providers/PushBootstrap`.
- Живую сессию знает тред: `usePaidSession` (`features/paid-session`) → `session` (`id`, `endsAt` по часам сервера),
  `live`, `openExtend`. Вызывает его `screens/chat-thread/model/use-chat-thread`, там же имя советника
  (`useAdvisor`). Фичи друг друга не импортируют → связывает экран.
- Список чатов (`useActiveSessions`) знает живые сессии всех советников, но отдаёт только минуты — не трогаю.
- `serverNow()` (сдвиг часов), `formatClockTime(date, language)` — в `@/shared`.
- Образец «параметр-метка с экрана»: `HOME.promoSheet { code, at }` → `use-home` открывает и сбрасывает `setParams`.

## Находки

1. **Неточный будильник может опоздать на минуты.** `SET_AND_ALLOW_WHILE_IDLE` — неточный `AlarmManager`: при
   выключенном экране система вправе отложить его на долю оставшегося времени (у 30-минутной сессии — на
   минуты). Предлагаю: если точные будильники разрешены (`settings.android.alarm === ENABLED` — Android < 12 всегда,
   12–13 обычно сразу, т.к. ядро notifee объявляет разрешение), брать `SET_EXACT_AND_ALLOW_WHILE_IDLE`, иначе —
   неточный. Разрешение **не просим**. Главный сигнал всё равно — таймер в шторке, его рисует система, он не
   опаздывает. Задержку проверяет манор на эмуляторе (Android 14+, экран выключен); если хуже ~1 мин — вопрос
   владельцу: серверный пуш BFF «осталось 2 минуты» (отдельная задача BFF).
2. **Часы телефона ≠ часы сервера.** `endsAt` — время сервера; хронометр и будильник идут по часам телефона.
   Конец на телефоне: `Date.parse(endsAt) − (serverNow() − Date.now())`.
3. **Таймер не снимается при уходе из треда** — только когда тред увидел, что сессия этого советника кончилась
   (досрочно, по времени, чтение сказало «нет»). Значит, разрыв из `AURAT-0252-002` п. 3 закрыт: вышел в список и
   свернул — таймер и сигнал остаются. Остаётся только сессия, начатая или продлённая на другом устройстве
   (тихий пуш BFF — вне задачи).
4. **Сигнал «2 минуты» в открытом треде дублирует баннер** (и звенит посреди переписки — против `AURAD-0002`).
   Поэтому сигнал взведён, пока тред с этой сессией не на экране: приложение в фоне или тред размонтирован;
   вернулся в тред при активном приложении — сигнал снят, таймер остаётся.
5. **Android 14+**: `ongoing` без foreground-сервиса человек может смахнуть. Это нормально — заново не навязываем,
   пока сессия не изменится (продление, язык).
6. Имя советника может прийти позже сессии → до него заголовок с `message.fallbackTitle` («Your advisor»),
   потом уведомление перерисуется.

## Спека

### Android — таймер в шторке

- Как только тред видит живую сессию — `displayNotification`, id `session-<sessionId>`:
  - канал `session-timer`, `importance: LOW` (без звука и всплытия, есть в шторке и строке состояния),
    создаётся лениво с первым таймером, переименуется с языком (как `moon`);
  - `showChronometer`, `chronometerDirection: 'down'`, `timestamp: конец на телефоне`, `ongoing`, `onlyAlertOnce`,
    `autoCancel: false`, `timeoutAfter: до конца` — по концу система убирает его сама, даже если приложение убито;
  - заголовок `sessionTimer.title` «{{name}} · Session in progress», текст `sessionTimer.body`
    «Ends at {{time}}. Tap to return to the chat.»; тап — тред.
- Перерисовывается при продлении (новый `endsAt`), смене языка, приходе имени. Снимается (`cancelNotification` — и
  показанное, и будильник), когда тред видит конец сессии этого советника. Размонтирование треда и смена советника
  в нём ничего не снимают.

### Обе платформы — сигнал за 2 минуты

- `createTriggerNotification` на `конец − EXTEND_PROMPT_SECONDS` (один источник с баннером), **тот же id**
  `session-<sessionId>`: на Android сигнал заменяет таймер на месте (одна запись в шторке, отсчёт продолжается,
  теперь со звуком и всплытием), на iOS это обычное уведомление.
  - Android: канал `session-ending`, `importance: HIGH`, тот же хронометр, `timeoutAfter` = `EXTEND_PROMPT_SECONDS`.
  - Будильник: точный, если разрешён, иначе `SET_AND_ALLOW_WHILE_IDLE` (находка 1).
  - Заголовок `sessionEnding.title` «{{name}} · {{count}} minutes left» (`_one` / `_other` и формы языка,
    `count = EXTEND_PROMPT_SECONDS / 60`), текст `sessionEnding.body` «Your session ends at {{time}}. Tap to add more
    time.» — по спеке `AURAT-0249-004`.
- Взводится, когда приложение уходит в фон или тред размонтируется; снимается (`cancelTriggerNotification`), когда
  тред с этой сессией на экране при активном приложении. Не взводится, если до конца ≤ 2 минут.
- Тап сигнала — тред **со шторкой продления**; тап таймера — просто тред (открыть оплату за 20 минут до конца —
  навязчиво).

### Тап

- Новая цель `{ kind: 'session-ending', advisorId }`, данные `{ action: 'session-ending', advisorId }`.
- `TapNavigation.openExtend(advisorId)` → `app/navigation`: тред с `params.extendAt: Date.now()` (в контракт
  навигации, `ChatsStackParamList[CHAT_THREAD].extendAt?: number`, метка как `promoSheet.at`).
- Тред: при `extendAt` ждёт первого чтения сессии; живая — `openExtend()` (через `useExtendCheckout`, как кнопка в
  шапке), нет — просто тред; метку сбрасывает `setParams`. Для этого `usePaidSession` отдаёт `sessionRead: boolean`
  (первое чтение для этого советника завершилось).

### Разрешение и выход

- `getNotificationSettings().authorizationStatus` < `AUTHORIZED` (кроме `PROVISIONAL` на iOS) — ничего не ставим и не
  просим.
- Выход из аккаунта: снимаем все `session-*` (рядом с `unregisterCurrentDevice` в `use-profile`) — чужой таймер на
  телефоне после выхода недопустим.

### Где код

- `features/push/model/session-notifications.ts` — показать / снять таймер, взвести / снять сигнал, снять все;
  очередь, как у Луны, чтобы вызовы не переплетались.
- `features/push/model/use-session-notification.ts` — `useSessionNotification({ advisorId, advisorName, session,
  live, sessionRead })`: AppState, размонтирование, язык. Публичный API `@/features/push`.
- `features/push/model/channels.ts` — два канала, ленивые, переименование.
- `features/push/lib/parse-push-data.ts`, `model/notification-taps.ts` — цель `session-ending`.
- `features/paid-session` — `sessionRead`.
- `screens/chat-thread/model/use-chat-thread.ts` — вызов хука и `extendAt`.
- `shared/config/navigation.ts` — `extendAt`; `app/navigation/navigation-ref.ts`, `app/providers/PushBootstrap.tsx`.

### Строки (`push`, 24 языка)

`channels.sessionTimer` «Session time», `channels.sessionEnding` «Session ending», `sessionTimer.title`,
`sessionTimer.body`, `sessionEnding.title_one` / `_other` (+ формы языков), `sessionEnding.body`. Имя — отдельно
(«{{name}} · …»). Не `@sensitive`: о деньгах и скидках ни слова.

### Тесты

- Модель: таймер с хронометром и концом по часам телефона; перерисовка при новом `endsAt`; снятие при конце;
  сигнал — тот же id, точный / неточный по разрешению, не взводится при ≤ 2 мин; без разрешения — ничего.
- Хук: фон → взведён, активное → снят; размонтирование → взведён, таймер не снят; смена советника ничего не снимает.
- Тап: `session-ending` → `openExtend`; тред с `extendAt` открывает шторку при живой сессии, без неё — нет.
- i18n: ключи во всех 24 языках, плюралы.

### Выпуск

Только JS → Android по OTA, iOS — со следующей сборкой. Проверка в маноре (эмулятор, Android 14+): таймер в шторке
при свёрнутом приложении, сигнал с выключенным экраном (5 и 15 минут), тап сигнала → шторка продления.

## Вне задачи

Тихий пуш BFF «сессия изменилась» и серверный пуш «2 минуты»; Live Activity (iOS) и Live Updates (Android 16);
общее состояние живых сессий (`AURAT-0231`).

## Вопросы манору / владельцу

1. Точный будильник, когда он уже разрешён (находка 1), — ок? Иначе только неточный, как в спеке.
2. Тап таймера — просто тред, тап сигнала — тред со шторкой. Ок?
3. Сигнал не звенит, пока тред с сессией открыт на экране (находка 4). Ок?

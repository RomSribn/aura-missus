# AURAT-0268-005 — Спека: пуш «сессия скоро кончится» (BFF + контракты v0.43.0)

Date: 2026-12-14. Слот `slave-2`. Status: **draft** — ждёт ревью манора и слова владельца. Кода нет.

Вид работы — задача, без отдельной фичи: продолжение `AURAT-0264` в рамках `AURAF-0007` (сессии за `billing_enabled`).

## Итог в трёх строках

- За 120 с до `endsAt` каждой ACTIVE-сессии отложенная задача BullMQ шлёт data-пуш FCM высокого приоритета
  `session.ending` на Android-устройства человека. Перед отправкой она перечитывает сессию: если та продлена,
  кончилась или завершена, ничего не шлёт.
- Контракт `@aura/contracts` v0.43.0: `SessionEndingPushData`, сборщик провода и `SESSION_ENDING_LEAD_SECONDS = 120`.
  Это один источник «2 минут» для BFF и приложения.
- iOS — **вопрос 1 владельцу**. Рекомендую не слать пуш: локальный сигнал на iOS не опаздывает, а alert с текстом
  от сервера тянет за собой строки на 24 языках и двойной сигнал.

## 1. Контракт — `aura-contracts`, ветка `feature/v0.43.0-session-ending-push` от `main` `667939e`

В `src/session.ts`:

```ts
/** How long before a paid session's end the "ends soon" alert fires (AURAT-0264, AURAT-0268). */
export const SESSION_ENDING_LEAD_SECONDS = 120;

/**
 * FCM `data` of the "your paid session ends soon" push (Android, high priority, data-only):
 * the BFF sends it SESSION_ENDING_LEAD_SECONDS before `endsAt` of an ACTIVE session that was not
 * extended since. The app shows it as the AURAT-0264 alert in its own words (id
 * `session-<sessionId>`); `endsAt` lets it drop one that arrives after the end.
 * A client built before it drops it as an unknown `type`.
 */
export const SessionEndingPushData = z.object({
  type: z.literal('session.ending'),
  advisorId: AdvisorId,
  sessionId: z.string().min(1),           // поле от сервера, как Session.id — не SessionId
  endsAt: z.string().datetime({ offset: true }),
});
export type SessionEndingPushData = z.infer<typeof SessionEndingPushData>;

/** Builds the FCM `data` — the one encoding both sides share. */
export function toSessionEndingPushWire(input: {
  advisorId: string; sessionId: string; endsAt: string;
}): SessionEndingPushData;
```

- `type` пишется через точку, как `message.new` и `wallet.changed`. Слово `session-ending` остаётся за каналом
  Android и за `action` нажатия в приложении: это разные пространства имён.
- Время сервера на момент отправки в данные не кладу: у `RemoteMessage` уже есть `sentTime` от FCM.
- Изменения аддитивные: `package.json` → `0.43.0`, абзац `v0.43.0` в README, строка в таблице модулей (`session`).
- Проверка: `typecheck` и `build`. `dist` подкладываю в `node_modules` слота, пин BFF остаётся `#v0.42.0`. Коммит,
  тег и push — по слову владельца, затем перепин BFF на `#v0.43.0` (как в `AURAT-0254-008`).

## 2. BFF — когда слать

- **Взвод.** `scheduleEndingPush(session)` вызывается рядом с каждым `scheduleFinish`:
  - в `afterActivated` — для обоих путей старта: из расписания и «сейчас»;
  - в `extend` — новый срок.
  - Задача `ending-push` в очереди `sessions`, данные `{ sessionId, endsAt }` (`endsAt` в мс эпохи).
  - Отложена на `endsAt − 120 с − now`, `jobId` = `ending-push-<sessionId>-<endsAt>`.
  - Если `endsAt − now ≤ 120 с`, задачу не ставим (то же правило в приложении).
- **Продление.** Ставит новую задачу под новым `endsAt`. Старая сработает в свой срок, увидит другой `endsAt` и
  ничего не сделает: тот же приём, что у `finish` и `remind`, без удаления задач из Redis.
- **Отправка** (`SessionsService.pushEndingIfDue`) уходит, только если сессия есть и при этом:
  - статус ACTIVE;
  - `endsAt` в строке равен `endsAt` в задаче;
  - `now < endsAt`.
  Иначе задача тихо ничего не делает. Досрочный конец и конец по сроку сюда не попадают: статус уже не ACTIVE.
- **Подстраховка** в `sweepDue`, раз в минуту, по образцу напоминаний:
  - ACTIVE-сессии с `endsAt` в `(now, now + 120 с]` перевзводятся тем же `jobId`;
  - задачу, которая уже отработала, BullMQ отбросит как дубль (выполненные хранятся сутки);
  - потерянная задача (сброс Redis) уйдёт с опозданием не больше минуты.
  - Новый метод репозитория `listActiveEndingWithin(from, to)`.

## 3. BFF — как слать

- `FcmSender.sendSessionEnding(userId, data, tokens?)`:
  - только устройства с `platform === 'android'` (см. вопрос 1);
  - data-only, `android.priority: 'high'` — пробуждает телефон в Doze, как тихий пуш о кошельке;
  - `android.ttl` = `endsAt − now`, не меньше 1 с: пуш, застрявший в FCM до конца сессии, не доставится.
- **Повтор** — как у `fcm-fanout`:
  - временные отказы возвращают `retryTokens`;
  - процессор пишет их в `job.data.tokens` и бросает ошибку;
  - следующая попытка шлёт только им. Устройство, которое уже получило пуш, второй раз не звенит.
  - Попыток 5, экспонента от 1 с, суммарно около 15 с, — укладывается в 120 с. Проверку `now < endsAt` повтор
    проходит заново.
- Устаревшие токены удаляются. Отказ конфигурации — `error`. Как сейчас, логи несут только код, платформу и число,
  без токенов.
- **Слои.**
  - Решение (статус, срок) — `SessionsService`.
  - Провод — `FcmSender` (уже экспортирован из `DeliveryModule`, его использует бэк-офис).
  - Процессор только раскладывает задачу по имени и ведёт учёт повторов.
  - Chatwoot не участвует.
- **Логи.** Ни текстов, ни телефонов, ни UID. В `warn` подстраховки — только внутренний `sessionId`, как у соседних
  пунктов `sweepDue`.

## 4. Текст и платформы — как сейчас и что предлагаю

Сейчас на сервере нет ни одной строки пушей:

- `message.new` — data-only; на iOS `content-available` с `apns-priority 5`. Имя и текст рисует приложение
  (`push.message.*`, 24 языка).
- `wallet.changed` — только Android.
- Текст есть только у пушей оператора, и его пишет человек.
- Язык человека сервер знает только из `users.chatLanguage`. Он пишется при отправке сообщения, до первой отправки
  его нет.

**Android.** Data-пуш, текст рисует приложение строками `AURAT-0264`: `sessionEnding.title_*` / `.body`, канал
`session-ending`, id `session-<sessionId>`, тот же хронометр. Сервер текста не шлёт.

**iOS — вопрос 1.** Рекомендую на iOS **не слать** (вариант A):

- Локальный сигнал `AURAT-0264` на iOS — `UNTimeIntervalNotificationTrigger`. Система его не откладывает: замер
  `AURAT-0264-006` показал опоздание только у Android без точных будильников.
- Alert-пуш с сервера (вариант B) на iOS показывается системой, приложение его не перехватит. Значит:
  - второй сигнал рядом с локальным. Можно схлопнуть через `apns-collapse-id = session-<sessionId>`, но это не
    проверено, и тогда локальный на iOS надо снимать;
  - строки `sessionEnding.*` и плюралы на 24 языках на сервере — копия строк приложения, которая будет расходиться;
  - язык из `chatLanguage`: кто ещё не писал в чат, получит английский;
  - имя советника на языке человека.
- Пробел варианта A, тот же, что сейчас: на iOS сессия, начатая или продлённая на другом устройстве, не получит
  верного сигнала. Это вне задачи, как и в `AURAT-0264`.

## 5. Тесты (чистый Jest, без Nest, Postgres, Redis и Chatwoot)

- `sessions.service.spec`:
  - взвод при старте из расписания, при старте «сейчас» и при продлении: `jobId`, `delay`, данные;
  - нет взвода при `≤ 120 с`;
  - `pushEndingIfDue` молчит: сессии нет, статус не ACTIVE, `endsAt` другой (продлена), `now ≥ endsAt`;
  - иначе шлёт провод, который разбирает `SessionEndingPushData`;
  - подстраховка перевзводит тем же `jobId`.
- `fcm.sender.spec`:
  - только Android;
  - `priority: high`, `ttl`, data без `notification`;
  - повтор только по `tokens` и только своих устройств;
  - удаление устаревших;
  - в логах нет токенов.
- `sessions.processor` (в `processors.spec`): `ending-push` → сервис; `retryTokens` → `updateData` + ошибка.
- `prisma-sessions.repository.spec`: `where` у `listActiveEndingWithin`.
- Гейт: jest, lint, typecheck, build.

## 6. Документы

- README BFF: абзац о пуше в разделе сессий и доставки.
- В брейне: `007-execute`. В `AURAT-0269-001` дописать, что данные — `SessionEndingPushData`, а «2 минуты» —
  `SESSION_ENDING_LEAD_SECONDS`.

## 7. Выкладка

1. Контракты v0.43.0: тег — по слову владельца.
2. BFF: мёрж в develop — по «да» владельца. Затем манор проверяет на bff-dev: сессия 5 минут, пуш в `T−120 с`;
   продление переносит срок; досрочный конец — пуша нет.
3. Прод — сначала BFF, потом приложение (`AURAT-0269`). Пока у людей старая сборка, пуш приходит и молча
   отбрасывается: схема `message.new` его не примет, `wallet.changed` тоже. Вреда нет, лишний трафик — один пуш на
   сессию.
4. Флага не добавляю: без `BILLING_ENABLED` сессий нет, и пуша тоже.

## Вопросы владельцу (через манор)

1. **iOS.**
   - (A, рекомендую) Пуш только на Android, iOS остаётся на локальном сигнале.
   - (B) На iOS тоже, alert с текстом от сервера на языке `chatLanguage` (английский, если человек не писал): строки
     на сервере на 24 языках, схлопывание с локальным через `apns-collapse-id`.
2. **Подстраховка в `sweepDue`** — да (рекомендую) или хватит одной отложенной задачи?

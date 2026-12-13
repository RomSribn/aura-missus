# AURAT-0264-004 — Код по спеке

Date: 2026-12-13. Слот slave-1, ветка `feature/AURAT-0264-app-session-timer-notification` от develop `863a0e1`. Код в
индексе слота, не закоммичен (манор: «код не коммить, пока не скажу»).

## Что сделано

- **`features/push/model/session-notifications.ts`.** Модель уведомлений сессии, вызовы идут через очередь, как у Луны:
  - `showSessionTimer` — таймер Android: канал `session-timer` (LOW), хронометр с обратным отсчётом, `ongoing`,
    `onlyAlertOnce`, `timeoutAfter` до конца; тап ведёт в тред;
  - `armSessionEndingAlert` — сигнал с тем же id `session-<sessionId>` на обеих платформах: канал `session-ending`
    (HIGH), trigger на `конец − EXTEND_PROMPT_SECONDS`, тап → `session-ending`;
  - `disarmSessionEndingAlert` / `endSessionNotifications` / `endAllSessionNotifications`;
  - `subscribeToSessionSignOut` — снимает всё только при переходе «вошёл → вышел», пустой старт ничего не трогает.
  - Конец считается по часам телефона: `Date.parse(endsAt) − (serverNow() − Date.now())`.
- **`features/push/lib/session-alarm.ts`.**
  - `mayNotify`: `AUTHORIZED` / `PROVISIONAL`, разрешение не просим.
  - `sessionAlarmTypeOf`: `SET_EXACT_AND_ALLOW_WHILE_IDLE`, если `android.alarm === ENABLED`, иначе
    `SET_AND_ALLOW_WHILE_IDLE`. Выбор виден в тестах.
- **`features/push/model/use-session-notification.ts`.** Хук `useSessionNotification({ advisorId, advisorName,
  session, live, onScreen })`:
  - таймер ставится сразу и перерисовывается при продлении, смене языка, приходе имени;
  - сигнал взведён, если приложение не активно или тред не в фокусе; снят, если тред на экране; при размонтировании
    взводится;
  - конец сессии этого советника снимает оба уведомления; смена советника не снимает ничего; сессия другого советника
    на переходном рендере не учитывается.
- **Каналы.** Два новых, создаются лениво и переименовываются с языком. Общий `renameIfCreated` заменил
  `renameMoonChannel`.
- **Тап.**
  - Цель `session-ending` (`action` + `advisorId`) → `TapNavigation.openExtend` → `navigateToExtend`, тред с
    `extendAt: Date.now()`.
  - Тред при `extendAt` ждёт `sessionRead`, сбрасывает метку и открывает шторку, только если сессия идёт и не открыта
    другая модалка (просмотрщик, Top Up, быстрая бронь — `AURAT-0020`).
- **`usePaidSession.sessionRead`** — первое чтение сессии советника ответило; без входа или без биллинга — `true`.
- **`EXTEND_PROMPT_SECONDS`** перенесён в `shared/config/session.ts`: это общий источник для баннера и сигнала
  (правило 4). Из `paid-session/config` убран.
- **Строки** `push` в 24 языках: `channels.sessionTimer` / `sessionEnding`, `sessionTimer.title` / `body`,
  `sessionEnding.title_*` (формы каждого языка) / `body`.
  - Заголовок таймера повторяет баннер («Paid session live»), чтобы слова совпадали.
  - Советы глоссария: ирландские мутации, литовский родительный, hr / sk «live» как в баннере. Это не ошибки, правок нет.
- **Тесты.**
  - Модель: 18 тестов, в том числе точный / неточный будильник, часы со сдвигом, iOS, отказ в разрешении, выход.
  - Хук: 10 тестов.
  - `sessionRead`: 2. Цель тапа: 2. Тред (`extendAt`): 3.
  - Мок notifee в `jest.setup.js` дополнен.

## Гейт

`npm run lint` — 0; `tsc` — чисто; `jest --no-watchman` — 312 наборов / 4005 тестов, всё зелёное; prettier — только
на 48 изменённых файлах. Предупреждение `act(...)` в `ChatThread.i18n.test.tsx` было и на базе — не моё.

## Натив и выпуск

Натива нет: разрешения объявляет ядро notifee, манифест и Gradle не тронуты. Android выходит по OTA, iOS — со
следующей сборкой.

## Проверить в маноре после мёржа

1. Android 14+ (точные будильники не разрешены), сессия 5 и 15 минут, экран выключен, принудительный простой:
   насколько опаздывает сигнал. Если больше ~1 мин — серверный пуш (владелец, `003`).
2. Таймер в шторке при свёрнутом приложении; продление переставляет конец; досрочное завершение убирает таймер.
3. Сигнал заменяет таймер на месте (тот же id, другой канал): одна запись в шторке, звук. Если Android покажет две
   записи или сигнал не придёт — развести id.
4. Тап сигнала → тред со шторкой; тап таймера → тред; холодный старт по тапу.
5. Выход из аккаунта убирает таймер.

## Открыто

- Сигнал опоздал на d → после конца он висит ещё d (`timeoutAfter` = 2 мин от показа). Хронометр в это время уходит
  в минус. Терпимо; если мешает — короче `timeoutAfter`.
- Сессия, начатая или продлённая на другом устройстве, — вне задачи (тихий пуш BFF).

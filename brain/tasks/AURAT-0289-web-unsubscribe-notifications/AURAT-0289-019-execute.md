# AURAT-0289-019 — часть 3 сделана: уведомления в браузере (на ревью)

Дата: 2026-12-17. Слот slave-2, ветка `feature/AURAT-0289-web-unsubscribe-notifications`.
Всё не закоммичено и застейджено (master и missus). Спека — 005 §3.5, решение по FSD — 017.

## Проверки

- `npm run lint` (eslint + steiger) — чисто.
- `npm run typecheck` — чисто.
- `npm test` — 195 файлов, 3159 тестов, все зелёные.
- `npm run build` — `dist/sw.js` 82 kB (IIFE). В нём нет `fetch`-обработчика и `caches`.
- Smoke собранного `sw.js` в фейковом worker-scope (node vm):
  - A → «Your advisor / New message», tag `chat-mia`, тап `/chats/mia`;
  - A подавлен, когда окно Aura в фокусе;
  - D → «… · 2 minutes left», tag `session-s1`, тап `/chats/mia?extend=1`;
  - B promo → `/promo/SPRING`, без tag;
  - неизвестный тип — молча;
  - тап при открытом окне → `postMessage` с `aura.push.open`;
  - чужой URL в тапе → `/`.

## Что сделано (master)

**Контракты** `@aura/contracts` v0.49.0 (`package.json`, `package-lock.json`). При коммите — отдельным коммитом.

**Env и сборка**
- `shared/config/env.ts`: новые `VITE_FIREBASE_MESSAGING_SENDER_ID` и `VITE_FCM_VAPID_KEY`, только оба сразу или ни одного. `env.webPush` = null, пока нет Web App и ключа; тогда фича скрыта целиком.
- `.env.example` и `deploy/web/build.sh`: та же проверка «оба или ни одного».
- `shared/config/web-push.ts`: `WEB_PUSH_VAPID_KEY`.
- `service-worker.plugin.ts` — Vite-плагин:
  - в сборке кладёт `/sw.js` отдельным IIFE-бандлом (без хэша: адрес воркера не должен меняться);
  - в dev собирает его по запросу.
- Воркер типизирован вручную, отдельного tsconfig нет: DOM и WebWorker libs в одной программе несовместимы.

**Манифест PWA**
- `public/manifest.webmanifest`: Aura, standalone, цвета = `--paper`.
- Иконки 192 и 512, плюс maskable, — из иконки приложения.
- `badge-96.png`: силуэт орба из `ic_notification` приложения.
- `<link rel="manifest">` в `index.html`.
- `description` убрал: строка была бы только на английском, а статичный манифест не переводится (правило 9).

**Service worker** `src/app/service-worker/`
- `sw.ts`: `push` → `noticeOf` → `shouldShow` → `showNotification`.
- Обработка тапа (`notificationclick`): если окно Aura открыто — `focus` + `postMessage`, иначе `openWindow`.
- Тексты A/D — порт из приложения, все 24 языка, `PUSH_TEXTS`.
- Плюральные формы через `Intl.PluralRules`, время через `formatTime` из `shared/lib`.
- Язык и имена советников берутся из IndexedDB `aura-push` (`shared/lib/browser/push-state.ts`); их туда пишет страница.

**Фича** `features/notifications/web-push` (группа без `index.ts`, решение 017)
- `lib/support`: SW + Push + Notification есть; не FB/IG webview; на iPhone и iPad (включая iPad, который называет себя Macintosh) — только standalone, иначе `home-screen`.
- `lib/prompt`: правило показа карточки.
- `api/devices-api`: `PUT` / `DELETE /v1/devices/:token`, тело `RegisterDeviceRequest.parse({ platform: 'web' })`.
- `model/web-push-state`: общее хранилище на `useSyncExternalStore`.
  - Поля: permission, off (localStorage `aura.web-push.off`), snooze (`aura.web-push.snoozed-until`), failed.
  - permission перечитывается на `visibilitychange`.
- `model/messaging`: ленивая загрузка `firebase/messaging`.
  - `getToken` с нашей SW-регистрацией (`register('/sw.js')` + `ready`).
  - Токен держим только в памяти, для `DELETE`.
- `useWebPushSession` (монтируется в `app/session`):
  - регистрация при входе и раз в 12 ч;
  - `onBeforeSignOut` → `DELETE` + `deleteToken`;
  - запись языка и имён советников из каталога в IndexedDB.
- `useWebPushOpen` (в `AppLayout`, внутри роутера): сообщение воркера `aura.push.open` → `navigate` без перезагрузки.
- `useWebPushToggle` — строка в `/me`: `switch` / `blocked` / `home-screen` / `hidden`.
- `useWebPushPrompt` + `WebPushCard` — карточка:
  - в чате: «Turn on» и «Not now» (пауза 14 дней);
  - на `/booked`: только «Turn on», как в спеке.
- Строки: namespace `web-push`, 11 ключей × 24 языка.
  - Регистр (ты/вы) каждого языка — как в `get-app`.
  - Названия «Share» и «Add to Home Screen» — как они называются в iOS на этом языке; в ga и mt — по-английски (у iOS нет этих языков).

**Подключение**
- Чат: `awaitingReply` (последнее сообщение — от человека) → карточка под ним, пока не печатает советник.
- `/booked`: карточка над карточкой Android-приложения.
- `/me` → Notifications:
  - «Browser notifications» вместо «Session reminders — Soon»;
  - ключи `notifications.reminders*` удалены из 24 файлов `me-page`.
- `?extend=1` (`paths.chat(id, { extend: true })`, `parseChatSearch`):
  - параметр сразу убирается из адреса;
  - окно Extend открывается, когда известна идущая сессия, но не позже 15 с после тапа.

**`shared/api/firebase.ts`**
- `getFirebaseApp()` — один `FirebaseApp` на auth и messaging.
- `onBeforeSignOut(task)`: задачи выполняются до выхода из Firebase, каждая не дольше 3 с; ошибка задачи выход не останавливает.

**CSP** `connect-src` += `fcmregistrations.googleapis.com`, `firebaseinstallations.googleapis.com`, плюс тест в `headers.test.ts`. `worker-src` и `manifest-src` покрываются `'self'`.

**Lint**
- eslint: исключение для `@/features/notifications/web-push` из запрета глубоких импортов.
- Папка `src/app/service-worker/**`: глубокие импорты shared разрешены, корень `@/shared` запрещён — он тянет всё приложение и `window`.
- steiger: для той же папки выключены `no-public-api-sidestep` и `no-reserved-folder-names`.

## Тесты (новые)

- Воркер:
  - `notification` — A, D (минуты, плюралы, «уже кончилась»), B (все варианты тапа), неизвестные данные;
  - `should-show`, `tap`;
  - полнота локалей: плейсхолдеры и плюральные формы для 1 и 2.
- Фича:
  - `support`, `prompt`;
  - модель: PUT `web` через `/sw.js`, повтор через 12 ч, гость / не спрошен / отказ, выход → DELETE + deleteToken, выключение и включение в `/me`, «blocked», iPhone, webview;
  - карточка; «Turn on» и «Not now» с паузой 14 дней.
- `profile.test`: три варианта строки; «Session reminders» больше нет.
- `live-session.test`:
  - `?extend=1` открывает Extend и чистит адрес;
  - без сессии ничего не открывается;
  - карточка есть, пока нет ответа, и пропадает, когда советник написал последним.
- `web-app-manifest.test`: манифест, цвета = токен, иконки, в воркере нет `fetch` и кэша.
- `firebase-sign-in.test`: порядок «прибрать → выйти», предел ожидания, отписка.
- `env.test`: три теста новых переменных.

## Отклонения от спеки и решения по ходу

1. **`onMessage` на странице не используется.** Решение «показывать или нет» принимает воркер по `clients.matchAll`:
   - A — нет, если любое окно Aura в фокусе;
   - D — нет, если в фокусе окно этого же чата.
   Так одно правило работает для открытой и закрытой вкладки.
2. **Тексты уведомлений лежат в `app/service-worker/config/locales`, не в namespace `web-push`.** Воркер не грузит i18next, тексты вшиты в его бандл. Это слово в слово порт из приложения.
3. **D считается по часам устройства.** Часов сервера у воркера нет; при расхождении часов возможна ошибка ±1 минута.
4. **`getToken` / `deleteToken` помечены deprecated в Firebase 12.19.**
   - Firebase предлагает взамен `register` / `onRegistered` (FID), но BFF шлёт на токены (`firebase-admin`, `/v1/devices/:token`).
   - Переход на FID — отдельная задача контракты + BFF. Пока точечные `eslint-disable` с объяснением.
5. **Найден и исправлен баг.** Окно Extend, открытое в одном коммите с очисткой `?extend=1`, записывало в историю ещё грязный адрес: DialogHost берёт текущий. Теперь окно открывается только после очистки адреса; тест это ловит.

## Риски и что нужно владельцу

- **VAPID-ключ.** Firebase Console → Cloud Messaging → Web Push certificates → Generate.
  - В Coolify для web-dev и прода нужны `VITE_FIREBASE_MESSAGING_SENDER_ID` и `VITE_FCM_VAPID_KEY`.
  - Без них фича скрыта, сборка проходит.
- **Safari / iOS.** Пуш, после которого не показано уведомление (A при окне в фокусе), Safari может засчитать как «тихий» и после нескольких таких отозвать подписку. Проверить в маноре на iPhone с экрана Домой.
- **iPhone.** Охват мал: нужна установка на экран Домой и повторный вход там.
- **Блок W в Privacy** — до выката части 3 на прод (005 §4).

## Проверка в маноре после мёржа (web-dev против bff-dev)

1. Chrome на компьютере: `/me` → переключатель → разрешить → `PUT` в BFF с `platform: 'web'`.
2. Ответ советника при закрытой вкладке → уведомление с именем → тап открывает чат. При вкладке в фокусе уведомления нет.
3. Платная сессия → за 2 минуты до конца D → тап → чат с окном Extend.
4. Android Chrome — то же. iPhone: Safari-вкладка показывает подсказку; с экрана Домой — уведомления.
5. Выход → `DELETE` токена; после выхода уведомления не приходят.
6. Анонс из бэк-офиса (B, включая promo) → тап ведёт по адресу.

Дальше: ревью манора и владельца → коммиты (контракты отдельно) → мёрж по слову владельца.

# AURAT-0289-005 — Спека: отписка от писем, Privacy, уведомления в браузере как пуши приложения

Type: task на веб + части контрактов и BFF (отдельными ID через манор) + юртекст. Status: **draft — ждёт
решений владельца (§7)**.
Факты — `004` (веб `dfefc21`, BFF `a3e6b6c`, контракты `v0.48.0`, Privacy от 15.12).
Связано: `AURAT-0285` (письма, веб-часть §4.3), `AURAT-0287` (BFF писем), `AURAI-0015` D3 (веб-пуши: SW, VAPID,
разрешение после брони, манифест PWA), `AURAT-0243` (пуши оператора), `AURAT-0268` (`session.ending`),
`AURAT-0070` (мёртвые токены).

## 0. Коротко

Три части, **три отдельных мёржа** из этого слота — первая не ждёт остальных:

| # | Что | Где | Зависит от | Оценка |
|---|---|---|---|---|
| 1 | Страница `/email/unsubscribe` | веб | ничего (контракты v0.48.0 уже есть) | ~0,5 дня |
| 2 | Согласие на рассылку с записью: `/me`, signup, **блок «Email me this offer»** в конце пробы и в окне «Continue», `timeZone` | веб | ничего (BFF `0287` принимает) | ~1,5 дня — **если владелец берёт сюда** (вопрос 1) |
| 3 | Уведомления в браузере, повторяющие пуши приложения | веб + контракты + BFF | контракты (`'web'`) и BFF — новыми ID | веб ~3 дня, контракты ~0,25, BFF ~1–1,5 |
| — | Privacy: блок E (письма, Resend клиентам) и блок W (веб-пуши) | промпт → владелец публикует | E — до включения `WINBACK_EMAIL_ENABLED`; W — до выката части 3 | — |

Письма можно включать после: часть 1 на проде + блок E опубликован + консоли (`AURAT-0288`). Часть 2 нужна, чтобы
письма вообще кому-то уходили (сейчас email+согласие — у 1 из 11 проб).

## 1. Страница отписки `/email/unsubscribe`

Ссылка из подвала письма — `https://<web>/email/unsubscribe#t=<token>` (код BFF `unsubscribePageUrl`, контракт
`EMAIL_UNSUBSCRIBE_PATH`; **токен во фрагменте**, в логи nginx он не попадает).

- Маршрут `ROUTES.emailUnsubscribe = EMAIL_UNSUBSCRIBE_PATH` в `shared/config/routes.ts`; страница
  `pages/email-unsubscribe`, ребёнок `AppLayout`, **без входа** (гость и вошедший видят одно и то же). Без
  `adPageView`.
- Модель `use-email-unsubscribe.ts`:
  - при первом рендере берёт `t` из `location.hash` и **сразу стирает фрагмент** (`history.replaceState`) — чтобы
    токен не ушёл ни в пиксель Meta, ни в «поделиться», ни в историю;
  - нет токена или он длиннее 512 → состояние «ссылка неполная»;
  - кнопка **«Unsubscribe»** → `POST /v1/email/unsubscribe { token }` (`EmailUnsubscribeRequest.parse`), один
    запрос на нажатие, кнопка заблокирована, пока идёт.
  - **Почему кнопка, а не автоматически при открытии:** почтовые сканеры (Microsoft Safe Links и т. п.)
    открывают ссылки с JS и отписали бы человека сами. Одна кнопка на странице — это по-прежнему «одним
    действием» (CAN-SPAM); one-click без страницы уже делает заголовок `List-Unsubscribe` на BFF.
- Состояния:
  - **готово** (любой 200 — BFF не говорит, чей токен): «You're unsubscribed», «You won't get offer emails from
    Aura any more. Emails about your free trial or sessions may still arrive.», «Changed your mind? Turn email
    updates on in your profile» → `/me?section=notifications` (гость попадёт в вход). Вошедшему — перечитать
    `getMe`, чтобы переключатель в `/me` сразу был выключен;
  - **ссылка неполная**: «This link isn't complete. Open it again from the email, or switch email updates off
    in your profile.»;
  - **не прошло** (сеть, 5xx, 429, 404 = ссылки на BFF выключены): «That didn't go through. Please try again.» +
    повтор; ниже — «Or write to support@aura-app.cc» (`SUPPORT_EMAIL`).
- Строки — namespace `email-unsubscribe`, 24 языка. Токен нигде не логируется.
- Тесты (Vitest): разбор фрагмента и его стирание, неполная ссылка, успех → перечитывание профиля, ошибка →
  повтор, нет двойной отправки.

## 2. Согласие на рассылку (предложение манора — вопрос 1)

По `AURAT-0285` §4.3 и правкам `0285-004`; BFF `0287` уже принимает всё ниже.

**2a. Запись согласия там, где оно уже даётся** (~0,3 дня):
- `/me` → «Email updates about offers»: включение/выключение шлёт `marketingOptIn` +
  `marketingConsent { version: 'marketing-email-v1', language, source: 'profile' }`;
- шаг «Tell us who you are» (signup): то же с `source: 'signup'`;
- `timeZone` (`Intl.DateTimeFormat().resolvedOptions().timeZone`) — один раз после входа, если в профиле нет
  или он другой;
- версия — только из контрактов; тексты обоих мест на вебе **уже совпадают с v1 слово в слово** → тест-пин
  слов v1 во всех 24 языках (как `consent-pins.test.ts`): правка перевода = новая версия в контрактах.

**2b. Блок «Email me this offer»** (~1,2 дня) — главное место сбора:
- в карточке конца пробы и в окне «Continue» (`AURAT-0284`), только вошедшему без `marketingOptIn`;
- поле email (подставлено из профиля, можно изменить, проверка формы — `shared/lib/email`), кнопка «Email me this
  offer», под ней мелко «Up to 3 reminders over 3 days, then occasional offers from Aura. Unsubscribe any time.
  Privacy» (ссылка);
- нажатие — один `PATCH /v1/me { email, marketingOptIn: true, marketingConsent: {…, source: 'trial_end'},
  timeZone }`; успех — «Done — check your inbox in about an hour.»; ошибка — «That didn't save…»;
- текст `trial_end` v1 пинится в 24 языках; блок исчезает, если рассылка уже включена.

## 3. Уведомления в браузере — как пуши приложения

### 3.1 Что повторяем и что нет

| Пуш приложения | В браузере | Как |
|---|---|---|
| A ответ советника / маркер сессии (`message.new`) | **да** | data-only → SW рисует «{{advisor}}» / «New message» на языке человека; тап → чат. Если вкладка Aura в фокусе — не показываем (сообщение и так пришло по WS), как в приложении |
| D «сессия скоро закончится» (`session.ending`, за 120 с) | **да** | data-only → «{{name}} · N minutes left» / «Your session ends at {{time}}. Tap to add more time.»; тап → чат с открытой шторкой продления (`/chats/:id?extend=1` — новый параметр); не показываем, если этот чат открыт и в фокусе |
| B оператор SERVICE | **да** | заголовок и текст оператора; тап по данным: `{}` → `/`, `advisorId` → чат, `daily-card` → `/daily`, `promo` → `/promo/:code`, `rate` → `/` (магазина у веба нет) |
| B оператор OFFER | **вопрос 2** | на iOS не шлём из-за правила App Store 4.5.4 — к браузеру оно не относится; возражение (`offer_push_objections`) действует так же |
| C `wallet.changed` (тихий) | нет | браузер не допускает тихих пушей (каждый пуш обязан показать уведомление) |
| Таймер платной сессии (ongoing, Android) | нет | у браузеров нет постоянных уведомлений; в чате есть баннер сессии |
| Локальный будильник за 120 с | нет | браузер не умеет планировать уведомления; его заменяет D с сервера |
| Напоминания Луны (Android, локально) | нет | нужны тихий пуш или расписание на BFF — отдельное решение, не здесь |

Тексты A и D — **те же ключи и переводы, что в приложении** (`aura-app src/features/push/config/locales`,
24 языка), перенесены с пометкой `// Ported from aura-app …`.

### 3.2 Транспорт — FCM для веба (не свой Web Push)

Тот же Firebase-проект, что у входа: `firebase/messaging` + `getToken({ vapidKey, serviceWorkerRegistration })`
даёт **обычный FCM-токен**. Плюсы: BFF шлёт тем же `sendEachForMulticast`, та же таблица `device_tokens`, та же
чистка мёртвых токенов (`AURAT-0070`), без своей криптографии Web Push и без новых секретов на BFF. Работает в
Chrome/Edge/Firefox/Samsung на компьютере и Android и в Safari 16.4+ (на iPhone — только веб-приложение «На экране
Домой»). Во встроенных браузерах Facebook / Instagram не работает — там ничего не предлагаем.

### 3.3 Контракты (minor, аддитивно) — **новый ID через манор**

- `RegisterDeviceRequest.platform`: `'ios' | 'android' | 'web'` (`AppPlatform` заголовка не трогаем).
- `AnnouncementWebPushData` — B для веба data-only: `{ type: 'announcement', title, body, …тап-данные B }`
  (у браузера нет блока `notification`, который рисовал бы сам с нашим тапом).
- В комментарии `device.ts`: какие пуши получает `web` (A, B, D; не C).

### 3.4 BFF — **новый ID через манор** (aura-bff-manor)

- `PUT /v1/devices/:token` принимает `platform: 'web'`; аналитика/бэкофис показывают WEB.
- Отправка web-токенам — **отдельным сообщением** (не в общем multicast с `notification`): data-only,
  `webpush.headers { Urgency: 'high', TTL }`:
  - A — как сейчас (`{type, advisorId}`);
  - D — и на `web` (сейчас только Android), `TTL` = время до конца;
  - B — `AnnouncementWebPushData`; OFFER — по ответу на вопрос 2;
  - C — веб не получает.
- Те же лимиты B (2 в сутки, `sendKey`), журнал, классификация ошибок; токены не логируются.
- Ничего нового в env BFF (firebase-admin тот же).

### 3.5 Веб — этот слот

- **Манифест PWA** `public/manifest.webmanifest` (`name: Aura`, `display: standalone`, `start_url: /`, цвета —
  значения токенов, иконки 192/512 + maskable из иконки приложения) и `<link rel="manifest">`. Нужен iPhone для
  пушей; Android/Chrome начнут предлагать установку.
- **Service worker** `/sw.js` — отдельная сборка Vite, **только пуши**: без `fetch`-обработчика и кэша (никакого
  «устаревшего приложения» после релиза). `onBackgroundMessage` → разбор данных по контрактам (`safeParse`,
  неизвестное — молча) → `showNotification` с `tag` (`chat-<advisorId>`, `session-<sessionId>` — новое заменяет
  старое); `notificationclick` → фокус открытой вкладки Aura + переход, иначе новое окно.
  Язык и известные имена советников страница кладёт в маленькое хранилище IndexedDB (только `advisorId → имя` и
  код языка — без сообщений и персональных данных); имени нет → «Your advisor», как в приложении.
- **Фича `features/web-push`**: поддержка (есть SW, Push, Notification; не webview FB/IG; iPhone — только в
  standalone), состояние разрешения, `getToken` → `PUT /v1/devices/:token {platform:'web'}`; повтор при входе и
  раз в 12 ч (как приложение); при выходе — `DELETE` + `deleteToken` (до выхода из Firebase); токен не в Redux,
  не в `localStorage` (его хранит SDK), не в логах. В фокусе — `onMessage`: A игнорируем, D/B показываем через
  регистрацию SW (D — кроме открытого этого чата).
- **Когда спрашивать разрешение** (никогда при входе на сайт; сначала наша карточка, системный запрос — только по
  «Turn on»; только вошедшему; только при `permission === 'default'`):
  1. в чате — после первого своего сообщения, пока советник не ответил (в т. ч. проба «ждёт ответа»):
     «Get notified when {{advisor}} replies» [Turn on] [Not now];
  2. на `/booked/:id`: «We'll let you know when your session starts and before it ends» [Turn on];
  3. `/me` → Notifications: переключатель **«Browser notifications»** вместо «Session reminders — Soon»:
     включено / выключено / заблокировано в браузере (подсказка, где включить) / iPhone не с экрана Домой
     («Add Aura to your Home Screen: tap Share, then Add to Home Screen» — и что войти там придётся заново) /
     не поддерживается (строки нет).
  «Not now» → карточки не показываются 14 дней. Выключение в `/me` → `deleteToken` + `DELETE` (снять разрешение
  браузера сайт не может — подсказка).
  Вопрос 3 — подтвердить места (D3 называл только «после брони»).
- **Env** (`shared/config/env.ts`): `VITE_FIREBASE_MESSAGING_SENDER_ID`, `VITE_FCM_VAPID_KEY` (публичный ключ,
  не секрет). Без них фича скрыта целиком. Ключ — владелец: Firebase Console → Cloud Messaging → Web Push
  certificates → Generate; в Coolify для web-dev и прода.
- **CSP** `connect-src` += `https://fcmregistrations.googleapis.com https://firebaseinstallations.googleapis.com`
  (+ `headers.test.ts`); SW и манифест — свой origin, проходят по `default-src 'self'`.
- Строки — 24 языка (namespace `web-push`: карточки, `/me`, тексты уведомлений).
- Тесты: разбор данных пушей и маршруты тапов, решение «показывать / нет» в фокусе, правила показа карточек
  (14 дней, гость, webview, iPhone), регистрация/повтор/удаление токена, CSP.
- Проверка в маноре после мёржа: Chrome на компьютере, Android Chrome, iPhone с экрана Домой — на web-dev против
  bff-dev с BFF-частью.

### 3.6 Порядок части 3

контракты (`'web'`, `AnnouncementWebPushData`) → BFF (на bff-dev) → веб (флаг = наличие env) → проверка манора →
блок W Privacy опубликован → прод BFF и веба → у 51 пользователя веба токены появятся по мере ответов на карточку.

## 4. Privacy — промпт для владельца (публикует владелец)

Два независимых блока. **E** — нужен до включения писем (включает несделанное из `AURAT-0285-003` §4.5, по фактам
BFF `0287`). **W** — до выката части 3.

### Блок E — письма

- **§02, Technical data**, предложение о часовом поясе: «Your time zone, so that the daily card and booking times
  match your day **and our emails arrive at a sensible hour**.» Новое предложение: «If you click a link in an email
  we sent you, we record that you clicked it. We do not track whether you open our emails.»
- **§03, таблица**, новые строки:
  - «Emails about your free trial or sessions, such as when a free trial is returned to you because the advisor
    could not reply in time» — Performance of a contract;
  - «Counting clicks on links in our emails» — Legitimate interests.
- **§05, Resend** (заменить строку): «Resend — delivery of the emails we send you, such as reminders of your
  first-session offer and notices about your free trial, and of the emails our customer-conversation tool sends
  to our team. It receives your email address, your name and the content of the email.»
- **§07, новые строки**:
  - «Emails we sent you — A record of each email (which one, when, and whether you clicked a link), without the
    address, while your account exists.»
  - «Unsubscribes and undelivered emails — If you unsubscribe, or an email to you bounces or is reported as spam,
    we keep a coded fingerprint of your address, which cannot be turned back into it, also after you delete your
    account, so that we never email that address with offers again without a new consent.»
- **§10**, абзац о письмах — дописать: «After a free trial, if you have switched on email updates, we may send you
  up to three reminders of your first-session offer within three days. If your free trial is returned to you
  because the advisor could not reply in time, we may email you once about it, whether or not email updates are
  on. You can unsubscribe in one click from any marketing email, or with the switch in your profile.»
- «Last updated» — дата публикации.

### Блок W — уведомления в браузере

- **§02, Technical data**: «A push notification token for your device **or web browser**, …».
- **§05, Google (Firebase)**: «… and push notifications, in the apps and in your web browser. … In a web browser,
  Firebase passes the notification to your browser's own push service (for example Google for Chrome, Mozilla
  for Firefox, Apple for Safari), which delivers it encrypted and cannot read it.» **Apple**: «… push notification
  delivery on iOS and in Safari …». **§06**: Mozilla в список провайдеров вне ЕЭЗ.
- **§07, Push notification tokens**: «Until you sign out, switch browser notifications off in your profile, delete
  your account, or the token stops working.»
- **§10**, начало: «Push notifications — in the app, or in your web browser if you allow them — tell you when an
  advisor replies, when a paid session starts and when it is about to end, …» и «turning notifications off in your
  device or browser settings stops all of them; in the web app you can also switch them off in your profile.»
  Офферы в браузере — только если владелец скажет «да» на вопрос 2 (текст §10 про офферы уже общий).

## 5. Вне задачи

Письмо «советник ответил» (`0285` вопрос 5), напоминания Луны на вебе, офлайн-кэш/установка как приложение сверх
манифеста, пуши гостям, приложение (не меняется).

## 6. Риски

- SW на корне сайта: только пуши, без кэша — иначе риск «застрявшей» старой версии. Тест: в `sw.js` нет `fetch`.
- iPhone: охват мал (нужен «На экран Домой» и новый вход там) — главное — Android и компьютеры.
- Токен во фрагменте может попасть в пиксель, если стереть поздно → стираем до первого рендера.

## 7. Вопросы владельцу

1. **Блок согласия на рассылку (часть 2) — сюда?** *Рекомендация: да, 2a + 2b вторым мёржем этого слота* — без
   2b письма уйдут почти никому. Варианты: только 2a (записи) / не брать (отдельная задача позже).
2. **Офферы оператора — в браузер?** *Рекомендация: да, как на Android* (законный интерес, возражение, лимит 2 в
   сутки; правило App Store к браузеру не относится). Вариант: только SERVICE.
3. **Где просить разрешение.** *Рекомендация: чат после первого сообщения + `/booked` + переключатель в `/me`;
   «Not now» — пауза 14 дней.* Вариант: только `/booked` и `/me` (буквально D3).
4. **Privacy.** *Рекомендация: блок E — сейчас (условие включения писем), блок W — вместе с выкатом части 3.*
   Вариант: оба одной публикацией сейчас.

Манору: минт двух ID — контракты (`'web'` + `AnnouncementWebPushData`) и BFF (отправка web-токенам) — по одобрению.

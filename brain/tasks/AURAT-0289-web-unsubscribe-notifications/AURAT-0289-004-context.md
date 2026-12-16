# AURAT-0289-004 — context

Снимок 2026-12-16: веб develop `dfefc21` (с `AURAT-0284`), BFF develop `a3e6b6c` (с `AURAT-0287`),
контракты `v0.48.0` (последний тег), Privacy на сайте — «Last updated 15 December 2026».

## Отписка (часть 1)

- BFF `src/modules/email/email-urls.ts`: ссылка в подвале — `${WEB_APP_URL}/email/unsubscribe#t=<token>`,
  **токен во фрагменте** (не `?t=`, как в брифе манора); `?t=` — только one-click почтового клиента на BFF.
- `POST /v1/email/unsubscribe` `{ token }` (`EmailUnsubscribeRequest`, ≤512, strict): публичный, лимит 30/мин
  на IP, **всегда 200 `{}`** — ответ не говорит, был ли токен чьим. **404**, пока ссылки выключены
  (`EMAIL_LINK_SECRET` и др. не заданы — `linksEnabled`). Канал записи согласия — по `Origin`
  (`requestChannel`), веб → `WEB`.
- Контракты: `EMAIL_UNSUBSCRIBE_PATH = '/email/unsubscribe'`, `EmailUnsubscribeRequest`. Веб пинит
  **v0.47.0** → подъём до v0.48.0 своим коммитом (правило 6).
- Веб: роутер `src/app/router/router.tsx`, маршруты `src/shared/config/routes.ts`. Публичные страницы — дети
  `AppLayout` без `PrivateRoute`.

## Согласие на рассылку (предложение манора)

- Контракты v0.48.0: `MarketingConsent { version: 'marketing-email-v1', language, source }`, тексты
  `MARKETING_EMAIL_CONSENT_TEXTS` — переводы живут в клиентах, **пинятся тестами**; `marketingConsent` только
  вместе с `marketingOptIn`; `timeZone` (IANA) в `PATCH /v1/me`.
- Веб сейчас: `/me` → Notifications — переключатель `marketingOptIn` (текст = `profile` версии v1 слово в
  слово), шаг signup — `optIn` (текст = `signup` v1 слово в слово). `marketingConsent` и `timeZone` не шлёт →
  BFF пишет `marketing-email-web-v0` / `WEB_LEGACY`.
- Блок «Email me this offer» в карточке конца пробы и окне «Continue» (`AURAT-0285-004` правка 1) — не сделан;
  `AURAT-0284` уже в develop, компоненты пробы доступны. Охват сейчас: email+согласие у 1 из 11 проб.

## Privacy (часть 2)

- Публикует владелец (Claude Design) по промпту, как `AURAT-0243-014/022`, `AURAT-0209-021`.
- Живой текст: §05 «Resend — delivery of the emails our customer-conversation tool sends to our team.»;
  §05 «Google (Firebase) — phone-number sign-in and push notifications…»; §02 «A push notification token for
  your device…»; §07 «Push notification tokens — Until you sign out, delete your account, or the token stops
  working.»; §10 «Push notifications tell you when an advisor replies and when a paid session starts or
  ends…», email — только по переключателю, «Every marketing email will carry a way to unsubscribe».
- Пункты `AURAT-0285-003` §4.5 (часовой пояс, клики, сервисное письмо о вернувшейся пробе, хранение, §10 о
  напоминаниях) **ещё не опубликованы** и промпта в brain нет; BFF `0287` их уже делает (`email_messages` с
  `clickedAt`, `email_suppressions` — HMAC адреса, `TRIAL_UNANSWERED`).

## Пуши приложения (часть 3) — инвентарь

Сервер (firebase-admin, FCM HTTP v1, `fcm.sender.ts`), без collapse key и тихих часов:

| Пуш | Кому | Данные | Текст | Тап |
|---|---|---|---|---|
| A `message.new` (ответ советника / маркер сессии) | все устройства | data-only `{type, advisorId}` | пишет приложение: имя советника / «New message», 24 языка | чат |
| B оператор (`AURAT-0243`) SERVICE / OFFER | SERVICE — все; OFFER — только Android (iOS — правило App Store 4.5.4) | `notification{title,body}` + тап-данные `{}` / `{advisorId}` / `daily-card` / `rate` / `promo{code}` | оператора, без перевода | по данным |
| C `wallet.changed` | Android | data-only, тихий | — | — (перепланирует локальные напоминания Луны) |
| D `session.ending` (`AURAT-0268`) | Android | data-only `{advisorId, sessionId, endsAt}`, за 120 с | приложение: «{{name}} · N minutes left» / «Your session ends at {{time}}. Tap to add more time.» | чат с шторкой продления |

Локально (notifee): таймер платной сессии (Android, тихий, ongoing), будильник за 120 с до конца (iOS всегда,
Android при exact alarms), напоминания Луны (Android). В фореграунде `message.new` не показывается; `session.ending`
не показывается, если открыт тот же чат. Разрешение — сразу после входа. Согласия на офферы нет — законный
интерес + возражение (`offer_push_objections`, `AURAT-0243-013`).

Регистрация: `PUT/DELETE /v1/devices/:token`, `platform: 'ios'|'android'` (`src/device.ts`); удаление
мёртвых токенов (`AURAT-0070`); при выходе — DELETE; при удалении аккаунта — сервер.

## Веб сейчас

- Нет service worker, манифеста, `Notification`; `use-live-socket.ts`: «the web has no push». Есть
  `apple-touch-icon.png`, `theme-color`.
- CSP (`deploy/web/headers.conf`): нет `worker-src` / `manifest-src` → `default-src 'self'` (свой SW и манифест
  проходят); `connect-src` без `fcmregistrations.googleapis.com` / `firebaseinstallations.googleapis.com`.
  `nginx.conf`: `/` — `no-cache`.
- env: `VITE_FIREBASE_API_KEY/APP_ID/PROJECT_ID/AUTH_DOMAIN`; нет `messagingSenderId` и VAPID.
- `/me` → Notifications: строка «Session reminders — Soon» (место для переключателя уведомлений).
- Чат: нет параметра «открыть продление» в ссылке.

## Решения, которые уже есть

- `AURAI-0015` D3 (владелец): веб-пуши — service worker, VAPID, подписки в BFF рядом с `device_tokens`,
  **отправка по тем же событиям, что FCM приложения**; разрешение — после брони, не при входе; iPhone — только с
  «На экран Домой», нужен манифест PWA. SMS — нет.
- `AURAT-0285-004`: web push — «позже» (в рамках писем); владелец теперь просит его здесь.

## Противоречия

1. Бриф манора: `?t=<token>` → код BFF и контракты: `#t=<token>`. Действует код (фрагмент).
2. `AURAT-0243-015`: OFFER-пуши не на iOS из-за правила App Store — к вебу правило не относится; решает
   владелец (вопрос в спеке).

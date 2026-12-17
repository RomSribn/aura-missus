# AURAT-0290-004 — Контекст (код BFF develop `a3e6b6c`, контракты `v0.48.0`)

- `contracts/src/device.ts`: `RegisterDeviceRequest.platform` = `enum(['ios','android'])`; `AppPlatform` (заголовок
  `X-Aura-Platform`) — те же два значения, не трогаем. `chat.ts`: `MessagePushData` (A), `AnnouncementPushData`
  (B — тап-данные, union строгих объектов, ездит рядом с `notification`), `PUSH_TAP_ACTIONS`. `session.ts`:
  `SessionEndingPushData` (D). `loyalty.ts`: `WalletChangedPushData` (C).
- BFF `delivery/fcm.sender.ts`: A — `sendNewMessagePing` всем устройствам (data-only + apns content-available,
  ретрай по `tokens`); B — `sendAnnouncement` (notification + data, android channel, без ретрая, исход на
  устройство); C — `sendWalletChanged` (только android); D — `sendSessionEnding` (только android, `android.ttl`).
  Классификация ошибок `fcm-errors.ts`, чистка `deleteTokens`, логи — код/платформа/число, без токенов.
- `delivery/devices.controller.ts` → `DevicesService.register` → `devicePlatform()` (`common/web/client-platform.ts`)
  разбирает платформу по `AppPlatform` → `'web'` сейчас дал бы null. `contracts/openapi.ts`
  `registerDeviceRequestOpenApi` — enum `['ios','android']`.
- `operator-push/operator-push.rules.ts` `pushTargets`: SERVICE — всем, OFFER — только android (iOS → `skipped-ios`,
  прочее → `skipped-unknown`); `user-push.service.ts` отказ `no-android-for-offer`; возражение и лимит 2/24 ч
  проверяются до цели.
- Бэкофис `backoffice/views/push.view.ts`: `platformLabel` знает только android/ios — `web` и сейчас (столбец
  «Платформы» клиентов, `users.platforms` в нижнем регистре) показывается как «неизвестно»; тексты «веб пушей не
  получает», «Предложение — только на Android», подсчёт по платформам на подтверждении.
- `prisma` `DeviceToken.platform String?` — миграция не нужна; `operator_pushes.results` хранит платформу строкой.
- Чужие зоны: `modules/winback`, `modules/email` (slave-1) — не затрагиваются.

# AURAT-0270-004 — Контекст

Код — develop `6dc4671`, `src/features/push`.

## Каналы и кто их берёт

| Канал | id | Важность | Кто показывает |
|---|---|---|---|
| Сообщения | `messages` | HIGH | `displayMessageNotification` — из фонового FCM (data-only пинг BFF), Android и iOS |
| Объявления | `announcements` | DEFAULT | ОС сама (FCM notification, фон) — канал по умолчанию из `firebase.json`; BFF `sendAnnouncement` шлёт `android.notification.channelId: 'announcements'`; на переднем плане — `displayForegroundAnnouncement` |
| Луна | `moon` | DEFAULT | `createTriggerNotification` (WorkManager), только Android |
| Отсчёт сессии | `session-timer` | LOW | `showTimer`, только Android — тихий, не трогаем |
| Сигнал «2 минуты» | `session-ending` | HIGH | `armAlert` (триггер, точный будильник) и `showPushedAlert` (пуш `session.ending`) |

- Все `ensure*Channel` в `model/channels.ts`, без `sound` → `mSound=null`.
- `heldNoticeOf` (`lib/session-notice-data.ts`) узнаёт сигнал без `data.notice` по `channelId === 'session-ending'` —
  так помечены сигналы до `AURAT-0269`. Через неё идут сверка (`session-reconcile.ts`), `alreadyAlerted`
  (`session-ending-push.ts`), `handleSessionNoticeDelivered`.
- Канал создаётся при первом уведомлении; на старте (`subscribeToForegroundAnnouncements`, Android) создаются
  объявления и подписка на переименование.

## Ограничения

- **Объявления:** id канала зашит в `firebase.json` (нативный файл, под отпечатком → стор-сборка) и в BFF
  (`fcm.sender.ts`). Новый id только из JS — кампании из Firebase Console и фоновые объявления BFF продолжат идти в
  старый (или, если его удалить, в «Miscellaneous» FCM). Значит: объявления по воздуху не меняются.
- **Android:** звук, вибрация канала после создания — за человеком; приложение может только понизить важность.
  Пересоздание удалённого id восстанавливает канал со старыми настройками — поэтому новый id никогда не должен
  совпадать с удалённым, и откат на старый JS вернёт старые каналы как были.
- **Удалённый канал:** уведомление на нём не показывается (нет канала) — отложенный триггер со старым `channelId`
  после удаления молча пропадёт. Удаление канала снимает его уведомления из шторки (Android: `REASON_CHANNEL_REMOVED`)
  — проверить в маноре.
- `minSdk 24`: на API 24–25 каналов нет, звук — у самого уведомления (`android.sound`).
- **iOS (notifee 9.1.8):** без `ios.sound` уведомление тихое. Сигнал сессии — `ios: { sound: 'default' }` есть.
  Сообщения на iOS: BFF шлёт тихий `content-available` пинг, приложение рисует через notifee **без** `ios.sound` →
  тихо. Луна, отсчёт, объявления на переднем плане — только Android; объявления на iOS рисует ОС, BFF ставит
  `aps.sound: 'default'`.
- Строк новых не нужно: имена каналов — те же ключи `channels.*`.
- Jest-мок notifee (`jest.setup.js`) не знает `getChannel`, `deleteChannel`, `AndroidImportance.NONE` — добавить.

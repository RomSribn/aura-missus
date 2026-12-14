# AURAT-0270-007 — Код готов (не закоммичен)

Date: 2026-12-14. Слот `slave-1`, ветка `feature/AURAT-0270-app-notification-channels-sound` (от develop `6dc4671`).
Только `src/` + `jest.setup.js` (мок; не под отпечатком) → OTA. Новых строк нет.

## Что сделано

- `config/constants.ts`: `MESSAGES_CHANNEL_ID = 'messages-v2'`, `SESSION_ENDING_CHANNEL_ID = 'session-ending-v2'`,
  `LEGACY_*` для старых, `CHANNEL_SOUND = 'default'`; правило: удалённый id не берётся снова, следующая смена — `-v3`.
- `lib/channel-move.ts` (чистые): `carriedChannel` — выключен → `NONE`, важность не выше выбранной человеком,
  выключенная вибрация; `movedNotification` — тот же id, новый канал, `onlyAlertOnce`, `timeoutAfter` от конца
  (`android.timestamp`), прошедший конец → null.
- `model/channel-move.ts`: `ensureMovedChannel(channel, legacyId)` — на Android перед `createChannel`: чтение обоих
  каналов → создание нового (с выбором человека, если его ещё нет) → перенос будильников → тихая перерисовка шторки
  → `deleteChannel`. Каждый шаг в своём try/catch (`attempt`), лог `[push] channel move: <шаг> failed` — без id и
  текста. Будильник не поставился → снят (сигнал покроет пуш `AURAT-0268`), переезд идёт дальше. Будильники не
  прочитались или шторка не перерисовалась → старый канал остаётся до следующего показа / старта. Новый канал
  создаётся всегда — уведомление показывается. Один переезд за раз на канал. iOS — ничего не переносится.
- `model/channels.ts`: сообщения и сигнал — через `ensureMovedChannel`, `sound: 'default'`; объявления, луна, отсчёт
  — как были; `moveLegacyChannels()` — на старте, только если старый канал есть; `renameIfCreated` → `ensureIfCreated`.
- `announcement-notification.ts`: старт Android зовёт `moveLegacyChannels()`.
- `message-notification.ts`: `android.sound` (Android 7) и `ios: { sound }` — на iOS сообщения были тихими.
- `session-notifications.ts`: у сигнала `android.sound` (Android 7), `ios.sound` через константу.
- `lib/session-notice-data.ts`: сигнал без штампа узнаётся по `session-ending-v2` и `session-ending`.
- `jest.setup.js`: `getChannel`, `deleteChannel`, `AndroidImportance.NONE/MIN`; `createChannel` отвечает id канала,
  как настоящий.

## Тесты

- `lib/__tests__/channel-move.test.ts`, `model/__tests__/channel-move.test.ts` (переезд, правки манора: сбой чтения →
  показ на новом; сбой одного будильника → снят, остальные перенесены, канал удалён; сбой перерисовки → канал
  остаётся; будильники не прочитались → канал остаётся), `lib/__tests__/session-notice-data.test.ts`, звук сообщения.
- Обновлены id в `channels`, `session-notifications`, `session-ending-push` тестах.

## Проверки в слоте

`npm run lint` — чисто; `tsc` — чисто; Jest — 319 наборов / 4101 тест + новый набор, всё зелёное; prettier — только
изменённые файлы.

Дальше: ревью манора → коммит по слову владельца → мёрж (манор) → живая проверка по `005` (раздел «Проверка в
маноре»).

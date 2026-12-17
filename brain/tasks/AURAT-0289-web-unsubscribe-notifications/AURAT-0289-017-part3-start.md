# AURAT-0289-017 — часть 3 начата: уведомления в браузере

Дата: 2026-12-16. Слот slave-2, ветка `feature/AURAT-0289-web-unsubscribe-notifications`.
База — develop `3725c1b` (часть 2 влита).

## Контракты

Мэнор опубликовал контракты v0.49.0 по слову владельца, задача `AURAT-0290`.
Пин: `github:RomSribn/aura-contracts#v0.49.0` (main `f8109aa`, тег `712d75f`). Подъём контрактов —
отдельным коммитом.

Что нового в контрактах:
- `DevicePlatform` (`'ios' | 'android' | 'web'`) и поле `RegisterDeviceRequest.platform`;
- `AnnouncementWebPushData` и `toAnnouncementWebPushWire`;
- `ANNOUNCEMENT_PUSH_TYPE` (`'announcement'`);
- `ANNOUNCEMENT_WEB_TITLE_MAX` / `ANNOUNCEMENT_WEB_BODY_MAX` (100 / 400).

## Что приходит в браузер

Всё data-only, `Urgency: high`.

| Пуш | Данные | Особенности |
|---|---|---|
| A | `{ type: 'message.new', advisorId }` | — |
| D | `SessionEndingPushData` | TTL — до конца сессии |
| B | `{ type: 'announcement', title, body }` | тап: `{}` / `{advisorId}` / `daily-card` / `rate` / `promo{code}` |
| C | — | в браузер не приходит |

OFFER-пуши оператора идут в браузер, как на Android.

BFF-часть делается в aura-bff-manor slave-2, скоро будет на ревью.

## Решение по FSD (мэнор)

Срез кладём в группу: `features/notifications/web-push`. У группы нет своего `index.ts`, импорт —
`@/features/notifications/web-push`.

Причина — `features/web-push` стал бы 21-м срезом в `features`, а Steiger
`fsd/excessive-slicing` пускает не больше 20.

Отклонено:
- выключить `fsd/excessive-slicing` в `steiger.config.js` — нет;
- сгруппировать сессионные фичи как
  `features/session/{book,cancel,extend,finish,reschedule}-session` — по смыслу правильно, но
  это отдельная уборка, не эта задача. **Записано как предложение** на будущее.

## Дальше

Код по 005 §3.5:
- манифест;
- service worker;
- `features/.../web-push`;
- карточки разрешения и переключатель в `/me`;
- env, CSP;
- строки на 24 языках;
- тесты.

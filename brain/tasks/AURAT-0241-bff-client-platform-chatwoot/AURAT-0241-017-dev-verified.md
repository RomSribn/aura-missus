# AURAT-0241-017 — Проверено на dev (манор)

Date: 2026-12-11. Манор («Ответ Apple на апелляцию (2)») проверил `develop` `49f6975` на dev — **принято**.

## Миграция и бэкфилл
- Миграция применилась при старте, ошибок нет.
- Бэкфилл, живые аккаунты:
  - signup: Android 6, неизвестно 6;
  - last: Android 4, Web 2, неизвестно 6.
- `signupPlatform` и `lastPlatform` всегда входят в `platforms`.

## `desk:setup` (Chatwoot account 2)
- 1-й прогон: создано 4 определения (`client_language`, `signup_platform`, `last_platform`, `platforms`), обновлено 1
  (`advisor_role`), поставлено 5 пушей атрибутов.
- 2-й прогон: 0 создано, 0 обновлено, 13 без изменений.
- Типы определений верные. У всех 5 контактов атрибуты на месте.

## Живая проверка (тестовый номер, 5 отправок)
Отправки: android → web → web → без платформы → ios.
- Серых строк ровно три: перед android, перед web и перед ios. На повторном web и на отправке без платформы строк
  нет.
- В каждом сообщении есть `content_attributes.client_platform`; Chatwoot хранит его JSON-строкой, как и
  `translations`.
- `users`: signup ANDROID, platforms WEB/ANDROID/IOS, last IOS. `conversation`: IOS.
- `/backoffice/signups` есть, без входа отвечает 303 на логин.

## Попутно (не по этой задаче)
- На dev сломан ключ перевода: `chat-translation job failed: auth` ×8, breaker открыт. На проде за 24 ч таких
  ошибок нет.
- На проде (account 1) нет определения `client_language`: `desk:setup` после AURAT-0196 там не запускали.
  Прогон после прод-релиза 0241 закроет и это.

## Дальше
Прод — после того как владелец опубликует строку Privacy §02, и по его «да».

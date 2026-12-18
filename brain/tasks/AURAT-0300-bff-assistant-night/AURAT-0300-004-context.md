# AURAT-0300-004 — Контекст: что есть и что из этого следует

Дата: 2026-12-18. Код — `aura-bff` develop `0ea6053`; контракты — `aura-contracts` main `de06861` (v0.51.0);
Chatwoot — исходник v4.15.1 в `chatwoot-manor/project/manor/master/chatwoot`.

## Движок 0297 (переиспользуется)

- `AssistantService`: слушатель `ChatService.onMessageStored` → задание `draft` с паузой и дедупликацией; бюджет
  `SpendBudget` (ключ `assistant:drafts`), предохранитель, семафор, захват сообщения в Redis, запись в
  `assistant_drafts` (без текстов), сигналы в Telegram, дневная сводка, срок хранения 90 дней.
- Порт `Assistant` + `ClaudeAssistant` (структурный JSON, кэш системного промпта на час), `requestText`,
  `reviewDraft` + `red-phrases` (английский), `SessionFacts`, `nextShiftInMinutes`.
- Знания — `knowledge/*.md`: голос персоны и «черновик для чаттера». Для ночи нужен свой системный промпт: голос
  ассистента, не персоны, говорит с человеком сам (`AURAT-0298-002` «Правила для ночного ассистента»,
  `AURAT-0298-003` «Для ночного режима», `AURAT-0299-002` D — правило компаньонов).

## Сообщения

- `messages.direction` — `USER | ADVISOR | SYSTEM`; правило «живой пары» и пробы (`prisma-sessions.repository.ts`
  `trialSteps`) берут строго `direction: 'ADVISOR'` / `'USER'`. Новое значение `ASSISTANT` исключается из них само.
- Маркеры (`session-markers.ts`) выводятся из точного текста; системное сообщение получает `chatwootMessageId`
  от активной строки в столе (`postActivityMessage`) — порядок держится на id стола.
- Перевод ответов (`chat-translation.service`): английский `content` + `translation` pending → задание → WS
  `message.translated`; ворота — `translationActive(user)` (согласие на чат + переключатель).
- Доставка — `DeliveryService.fanOut` (WS + FCM-пинг `{type:'message.new', advisorId}`; приложение рисует
  уведомление само после синка).

## Chatwoot 4.15.1 (проверено по исходнику)

- `Messages::MessageBuilder#message_sender`: исходящее сообщение с `sender_type: 'AgentBot'`, `sender_id` — от имени
  Agent Bot аккаунта; создаёт наш сервисный пользователь (админ) своим токеном. Бот к инбоксу НЕ подключается — с
  подключённым ботом новые разговоры стартуют `pending` (`Conversation#determine_conversation_status`).
- Ответ бота — `bot_response?`: не «первый ответ человека» (`valid_first_reply?`), но очищает `waiting_since`
  (`clear_waiting_since_on_outgoing_response`, `preserve_waiting_since` через API не задать). Следующее сообщение
  человека ставит `waiting_since` снова.
- `source_id` и `content_attributes` исходящего принимаются (`message_params`).

## Согласия

- `MARKETING_EMAIL` — образец: строки `consents` ACCEPTED / WITHDRAWN с `source`; CHECK-и
  `consents_kind_references`, `consents_decision_by_kind`, `consents_source_by_kind`; новое значение enum —
  отдельной миграцией.
- Настройки чата — `PATCH /v1/me/chat-settings` (`.strict()`), ответ — `ProfileResponse.chat`.

## Ростер

- `InboxRoster.anyoneOnline()`: после неудачного чтения список пуст — «никого нет». Ночному режиму нужно «никого нет,
  и мы это знаем»: иначе падение стола включит ассистента.

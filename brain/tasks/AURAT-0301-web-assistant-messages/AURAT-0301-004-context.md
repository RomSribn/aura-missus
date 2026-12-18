# AURAT-0301-004 — Контекст

Дата: 2026-12-18 (ночь).

## Источники

- Брейн: `AURAF-0026` (решения 1–11, п. 9 — галочка на вебе в `0301`), `AURAT-0299-002` (C — кнопка и строка;
  E2 — согласие на чат v2 не решено), `AURAT-0299-003` (E1), `AURAF-0024` (чат на языке клиента; согласие v1).
- Серверная спека `AURAT-0300-005` §3, §6, §8 и поправки `AURAT-0300-006` (A1–A6) — в слоте BFF.
- Контракты v0.52.0 `8afb63e` (`assistant.ts`, `chat.ts`, `chat-settings.ts`, `session.ts`). Отличие от спеки 0300:
  текст `profile` в контрактах — «…when advisors are away. By switching it on, you agree that…» — контракты главнее.
- Приложение: `features/chat-settings` (`useChatConsent`, `useTranslationSwitch`, `ChatConsentCard`, тексты v1 на 24
  языках, `settings-failure.ts`: 400/404 — сервер не умеет, 409 `chat_consent_required`), отправка ждёт галочку.
- Код веба (develop `5c51f5e`).

## Что в коде веба сейчас

- **Настроек чата на вебе нет вовсе**: ни `PATCH /v1/me/chat-settings`, ни `ProfileResponse.chat`, ни галочки, ни
  переключателя «Translate my chat».
- **Перевода на вебе нет**: отправка без `?lang`, `Message.translation` не читается, `message.translated` не
  слушается. Значит, у веб-человека `ChatSettings.language` пустой (если не писал из приложения) — сервер ничего не
  переводит, ассистент на вебе будет английским. Спека 0300 §8.2 («перевод — как у советника») на вебе пока
  неприменима.
- Сообщения: `entities/message` (`mapMessage`, `markerOf` с `Record<MessageMarker, …>` — с v0.52.0 typecheck сам
  требует `advisor_away`; `previewOf`; `MessageBubble` без аватаров; `SystemLine`).
- Тред: `widgets/chat-thread` (`MessageItem`, `Composer` с `enabled`, `SessionInviteCard`, `onInviteBook` → лист брони
  с `soonest`).
- Лист брони: `features/book-session/lib/choice.ts` (`initialChoice`: ссылка → черновик → «Now» / ближайший).
- Пуш: `app/service-worker` (`noticeOf` → заголовок = имя советника; тексты `PUSH_TEXTS` на 24 языках).
- Профиль: `pages/me` (разделы `ME_SECTIONS` в `shared/config/routes.ts`; переключатели — `Toggle`).
- Общие: `Checkbox` (согласия), `Toggle`; тостов на вебе нет.
- Пины текстов согласий на вебе — `entities/session/config/__tests__/consent-pins.test.ts` (образец).

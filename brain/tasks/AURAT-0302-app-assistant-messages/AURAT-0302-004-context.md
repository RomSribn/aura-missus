# AURAT-0302-004 — Контекст: источники и что нашлось в коде

Дата: 2026-12-18 (ночь).

## Источники

- `AURAF-0026` — что делает ассистент, решения 1–11 (приняты), выкатка.
- `AURAT-0299-002` C — кнопка «Ask Aura's AI assistant» и строка согласия; `0299-003` — E1.
- `AURAT-0300-005` (§3 контракты, §6 язык, §8–9 клиенты) + `006` (A1–A6; A3 — фраза «I'm Aura's AI assistant, not
  an advisor.» в первом сообщении перерыва ставит сервер, клиент её не трогает).
- Контракты v0.52.0 — черновик `8afb63e` на `feature/v0.52.0-assistant-night` (общий клон `aura-contracts`), ревью
  манора пройдено. `dist` + `package.json` скопированы в `node_modules/@aura/contracts` слота; пин остаётся v0.51.0.
- Сообщение манора с контрактами: `away_card` — первое предложение на кнопке, остальное строкой; `profile` —
  «Aura's AI assistant when advisors are away.» заголовком переключателя, остальное строкой.

## Код приложения (develop `935b06a`)

- `features/chat/lib/map-message.ts` — `markerOf` / `toneOf`: системная строка без известного маркера получает тон
  `muted`. `screens/chat-thread/model/use-chat-thread.ts` `lastSessionEnd` — последняя системная строка с тоном
  `muted` = «конец сессии», под ней карточка отзыва, строка Луны, «проба снова ваша».
  **Находка:** сборки до этой задачи не знают `advisor_away` → карточка «не в сети» для них — конец сессии: под ней
  встанет карточка отзыва (если отзыв доступен) и строки Луны / пробы. iOS по воздуху не обновляется — там это
  останется до сборки стора. Отчёт манору.
- Направление `advisor` + `assistant: true` — непрочитанное (`noteUnread`), перевод (`translation.ts`), прыжок к
  новому (`use-thread-scroll`) уже работают по `from: 'advisor'` — ассистент их получает без правок.
- Превью — `features/chat/lib/preview.ts` + `ui/MessagePreview.tsx` (Home `ContinueChatCard`, Chats `ChatListRow`).
- Пузырь — `screens/chat-thread/ui/MessageBubble.tsx` (memo) в `MessageRow` (memo, аватар советника). В мете —
  вложенный тернарник (правило 6) — тронутый код приводится.
- Карточка брони — `SessionInviteMessage` → `quickBook.open` (`use-quick-book.ts`) → `useQuickBooking`
  (`features/booking`) → `nextFreeSlot(availability, now)`.
- Согласие на чат и «Translate my chat» — `features/chat-settings` (`useChatConsent`, `useTranslationSwitch`,
  `failureOf`: 400/404 → `unsupported`), запись — `profileStore.saveChatSettings` (`entities/user`). Профиль —
  `screens/profile` (`PROFILE_MENU_ROWS`, строка `toggle: 'translation'`, `ProfileMenu`).
- Пуш — `features/push`: `background-message-handler.ts` → `advisorIdFromPushData` → `displayMessageNotification`
  (заголовок — имя персоны, `message.fallbackTitle`). На переднем плане пуш только пересинхронизирует тред.
- Закреплённые тексты согласия — образец `features/session-consent/config/locales/__tests__/pinned.test.ts`
  (английский == текст контрактов; отпечатки 24 языков по версии).
- Время — `formatClockTime` (24 ч, решение `AURAI-0010` 2), день недели — `weekdayLabel`.

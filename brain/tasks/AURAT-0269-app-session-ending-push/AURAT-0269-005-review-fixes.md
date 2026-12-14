# AURAT-0269-005 — Правки ревью манора

Date: 2026-12-14. Слот slave-1. Ревью манора: 4 замечания, блокирующих нет. Владелец, дословно: «Правки, с develop
подождать». Код в индексе слота, не закоммичен: коммит и слияние — отдельный вопрос владельцу после перепроверки
манора.

## Правки

1. **Лишний запрос по DELIVERED сигнала из пуша.**
   - В `data` сигнала — `source`: `alarm` (будильник, `armAlert`) / `push` (пуш, `session-ending-push`). Константа
     `SESSION_ALERT_SOURCE` в `config/constants.ts`, поле в `stampDataOf`, чтение в `heldNoticeOf`.
   - Сигнал без пометки (до этой сборки) — будильник.
   - `handleSessionNoticeDelivered` сверяет только сигнал будильника.
2. **Сегменты.** `idOf`, `sessionIdOf`, `isSessionId` перенесены в `lib/session-notice-id.ts`. Импорты
   поправлены. `endAllSessionNotifications` тоже берёт `isSessionId`. Из `model/session-notifications.ts`
   экспортируется только модель.
3. **Формула.** В `alertOf` — переменная `minutesLeft` и константа `MS_PER_MINUTE`.
4. **Имена.** `following` → `liveSubscriptions`, `checking` → `checkInFlight`.

## Тесты

- `session-reconcile.test.ts`: DELIVERED сигнала из пуша → запроса нет (новый); сигнал будильника → чтение и
  сверка; старый сигнал без пометки, узнанный по каналу, → чтение.
- В `data` ожидается `source: 'push'` в тесте пуша и `source: 'alarm'` в тесте будильника.
- Проверено ломанием кода: без условия `source === alarm` новый тест падает.

## Гейт

`npm run lint` (max-warnings 0) ✓, `tsc --noEmit` ✓, `jest --no-watchman` — 317 наборов, 4082 теста ✓, prettier на
изменённых файлах ✓.

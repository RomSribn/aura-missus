# AURAT-0289-023 — merge: часть 3 в develop

Дата: 2026-12-17. `wts-finish slave-2` запустил мэнор `manor-1d` по одобрению владельца
(AskUserQuestion в мэноре).

## Что влито

- Ветка `feature/AURAT-0289-web-unsubscribe-notifications`:
  - `eafb39c` — `@aura/contracts` v0.49.0, отдельный коммит;
  - `8c5210e` — уведомления в браузере, повторяющие пуши приложения.
- Перед коммитом: lint 0 (eslint + steiger), typecheck 0, 196 файлов / 3176 тестов.
- След 016–022 — коммит `8665658` в missus слота.

## Результат

- develop = `727e0dc` (Merge feature/AURAT-0289-web-unsubscribe-notifications), запушен в origin;
  web-dev развернёт его сам.
- BFF `AURAT-0290` (веб-пуши) — в develop (`5f8dff0`), выкатывается на прод (main `c7d1001`).
- Слот остаётся на ветке.

## Где работает

Пока нигде: без `VITE_FIREBASE_MESSAGING_SENDER_ID` и `VITE_FCM_VAPID_KEY` функция скрыта.
Включается, когда владелец создаст VAPID-ключ в Firebase и задаст обе переменные в Coolify
(web-dev, позже прод). На прод — после публикации блока W в Privacy.

## Дальше

- Живая проверка веб-пушей на web-dev — мэнор, после переменных в Coolify (план в 019).
- `wts-release` — позже, по слову владельца.

# AURAT-0244-002 — Check

Date: 2026-12-11 · aura-bff-manor, slave-3, ветка `feature/AURAT-0244-bff-offer-reuse-after-deletion`
(master и missus от develop `52d0eca` / missus `0487228`).

- Папка задачи есть, в ней только `001-initial.md` (заведена манором `aura-app-manor`, `manor-1d`). ID не
  резервировался заново.
- Связанное: `AURAF-0017` (скидка первой сессии), `AURAT-0042` (удаление аккаунта), `AURAT-0073` (журнал
  удалений), `AURAT-0143` / `AURAT-0146` (промокоды), `AURAT-0202` / `AURAT-0209` (публикация Privacy).
  Пара — `AURAT-0245` (лояльность), не входит.
- Параллельно: slave-2 — `AURAT-0241`, миграция `20261211120000_client_platform` (users, platform), правит
  `prisma-users.repository.ts`. Наша миграция — отдельная, users не трогаем.

Дальше — 003 understand.

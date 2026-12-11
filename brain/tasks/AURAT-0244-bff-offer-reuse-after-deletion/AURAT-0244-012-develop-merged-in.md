# AURAT-0244-012 — develop (с 0241) влит в ветку, гейт заново

Date: 2026-12-11. Манор: `AURAT-0241` в develop — `49f6975` (миграция `20261211120000_client_platform`).

- `git merge 49f6975` в `feature/AURAT-0244-bff-offer-reuse-after-deletion` → `99e04df`, без конфликтов
  (`schema.prisma`, `env.schema.ts`, `.env.example` слились сами).
- Порядок миграций: `…120000_client_platform` → `…130000_erased_phones`. Наша миграция совпадает с
  `prisma migrate diff` от схемы develop `49f6975` до схемы ветки.
- `npm ci` (`@aura/contracts` 0.38.0 из develop), `prisma generate`.
- Гейт: lint, typecheck, build — exit 0; jest — 225 наборов, 3443 теста, все зелёные.

Дальше — ключ в Coolify bff-dev (владелец) и «да» владельца на мёрж в develop.

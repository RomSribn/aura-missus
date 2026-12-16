# AURAT-0286-009 — Пин контрактов v0.47.0

Дата: 2026-12-16. Манор опубликовал тег `v0.47.0` (main `a3d1404` — merge `716c51d`; тег `a885f1f`).

- `package.json`: `@aura/contracts` → `github:RomSribn/aura-contracts#v0.47.0`. Простой `npm install` lock не
  обновил (остался `8e08aa6`, 0.46.0) — понадобился явный `npm install "@aura/contracts@github:RomSribn/aura-contracts#v0.47.0"`;
  lock → `a3d1404`, 0.47.0.
- Подложенный `dist` удалён, `npm ci` с нуля: в `node_modules` — 0.47.0 с `extendableUntil`.
- typecheck (сервер + agent-desk), lint, build — чисто; jest — 243 набора, 3932 теста, все зелёные.
- Коммит BFF `8bdfe28` — `chore(deps): @aura/contracts v0.47.0 (AURAT-0286)`.

Дальше — манор: `wts-finish` (по слову владельца) → миграция → приёмка на bff-dev по §11 спеки.

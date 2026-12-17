# AURAT-0295-008 — Ревью, коммит, пин контрактов v0.50.0

Дата: 2026-12-17.

- Ревью манора (`manor-1d`) — чистое, замечаний нет (его прогон: typecheck, lint, jest по тронутым — 18 наборов,
  500 тестов).
- Коммит BFF в ветку слота: `e8fe019` (поверх develop `5f8dff0`); missus — `2dc2fba`.
- Слово владельца (через манора): «Всё, до подписки (Recommended)» — тег, мёрж, проверка на dev, прод BFF, событие
  в вебхуке Stripe.
- Контракты: манор слил `feature/v0.50.0-card-cancel-reason` в main `5cb5c11`, тег `v0.50.0` (аннотированный,
  объект `8c3d82c`), на GitHub.
- Пин: `npm install @aura/contracts@github:RomSribn/aura-contracts#v0.50.0` → `node_modules` 0.50.0, lock —
  `5cb5c11`; коммит `12f445a` (только `package.json` и `package-lock.json`, строки контрактов).
- `npm ci` с чистого lock → typecheck 0, lint 0, build 0, jest — 255 наборов, 4187 тестов, все зелёные.

Дальше — манор: `wts-finish`, проверка на bff-dev, прод, подписка Stripe (`005` §1).

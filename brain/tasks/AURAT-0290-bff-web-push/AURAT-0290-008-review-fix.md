# AURAT-0290-008 — Правка по ревью манора

Дата: 2026-12-16. Манор (`manor-1d`): по существу чисто; одна мелочь — значения платформ литералами в двух местах.

- `src/contracts/device.ts`: `DEVICE_PLATFORMS = DevicePlatform.enum` — единственный источник значений.
- `delivery/fcm.sender.ts`: `WEB_PLATFORM` и `'android'` → `DEVICE_PLATFORMS.web` / `.android`.
- `operator-push/operator-push.rules.ts`: `OFFER_PLATFORMS` из `DEVICE_PLATFORMS`, новая `offerReaches(platform)`;
  `'ios'` → `DEVICE_PLATFORMS.ios`.
- `backoffice/views/push.view.ts`: доступность «Предложения» — через `offerReaches` (одно правило с отправкой),
  подписи и подсчёт платформ — по `DEVICE_PLATFORMS`.
- Тест `offerReaches`.

Проверки: lint, typecheck, build — чисто; jest delivery / operator-push / backoffice / common/web — 404 теста, зелёные.
По слову манора — коммит master и missus в ветку; мёрж в develop — утром, по слову владельца, ветку держу.

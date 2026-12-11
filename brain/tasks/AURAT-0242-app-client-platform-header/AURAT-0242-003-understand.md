# AURAT-0242-003 — Understand

Date: 2026-12-11.

Приложение называет свою платформу в каждом запросе к BFF заголовком `X-Aura-Platform: android | ios`
(`Platform.OS` как есть) — по нему BFF (`AURAT-0241`) пишет платформу в `users` и в Chatwoot. Без версии
приложения, без других заголовков. Имя и значения — из `@aura/contracts` `v0.38.0` (`APP_PLATFORM_HEADER`,
`AppPlatform`), не строкой. Только `src/` + перепин JS-пакета → OTA-релиз Android, без сборки для стора.

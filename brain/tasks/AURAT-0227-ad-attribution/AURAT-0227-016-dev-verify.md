# AURAT-0227-016 — bff-dev verify (manor-1d)

Date: 2026-12-08. Контейнер `…-20261208T100906` на `fda09f2`, `/health` 200.

База:
- миграции `20261207120000_ad_consent_kind` и `20261207120100_ad_attribution` применены, откатов нет;
- `ad_attributions`: PK, FK, CHECK `first_touch_whole` / `context_whole` / `registration_whole`;
- `consents`: `consents_banner_only_fields`, `consents_kind_references` с `AD_MEASUREMENT`, триггер
  `consents_append_only` на месте; enum `ConsentKind` + `AD_MEASUREMENT`, `ConsentDecision`;
- строк в `ad_attributions` 0, согласий баннера 0; прежние 5 consents — ACCEPTED, без `decidedAt`.

Контейнер: `AD_ATTRIBUTION_ENABLED` / `META_CAPI_ENABLED` не заданы (false), `META_*` нет; ошибок
старта нет; `POST /v1/me/ad-attribution` без токена — 401.

Слот на ветке до живой проверки с Meta. Ждём от владельца: ID датасета, токен CAPI (в Coolify
bff-dev), test event code → Test events. Дедуп с пикселем — вместе с AURAT-0228 после её мёржа.

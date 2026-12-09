# AURAT-0227-015 — merge

Date: 2026-12-08

- Координатор принял правки 014 (lint, typecheck, jest по атрибуции зелёные).
- Владелец (AskUserQuestion): «Коммит и мёрж».
- Коммит правок `e039d22` в `feature/AURAT-0227-ad-attribution` (поверх `22b9966`).
- `wts-finish slave-2`: develop `ffa420f..fda09f2` (`Merge feature/AURAT-0227-ad-attribution`), push в
  origin. Missus: на ветке коммитов нет — «Already up to date» (шаги брейна коммитятся при закрытии).
- Слот остаётся на ветке задачи.

Дальше: manor-1d проверяет bff-dev — две миграции применились, три CHECK на месте, флаги
`AD_ATTRIBUTION_ENABLED` / `META_CAPI_ENABLED` выключены. Затем Test events Meta (датасет, токен
CAPI, test event code от владельца) и дедуп с пикселем вместе с AURAT-0228; при закрытии —
AURAI-0015 §3, коммит missus, `wts-release slave-2`, active-work.md.

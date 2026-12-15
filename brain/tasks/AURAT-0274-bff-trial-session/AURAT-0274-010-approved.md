# AURAT-0274-010 — Approved

Date: 2026-12-15 · Манор `manor-1d`.

Владелец (AskUserQuestion манора, дословно): «Принять все четыре (Recommended)» — AURAT-0238, AURAT-0273, AURAT-0274, AURAT-0275.

Вопрос: «Проба и квиз на проде и проверены. Принять четыре задачи — AURAT-0238 (квиз), AURAT-0273 (спека пробы), AURAT-0274 (BFF пробы), AURAT-0275 (проба на вебе) — и освободить web slave-1 и BFF slave-2 (их сессии закрыть)?»

- Основание: проверки на bff-dev (`008`, `009`), прод: `TRIAL_SESSION_ENABLED`, миграция `20261214120000_trial_session`, `desk:setup` (метка `free-trial`). `wts-release slave-2` (BFF) — манор.
- Выкатка на прод — `AURAT-0273-009-prod-rollout.md` (BFF main `e7ce1fc`, веб main `6f4411f`, 15.12.2026).

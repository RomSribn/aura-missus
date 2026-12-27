# AURAT-0323-002 — Что уже есть

Дата: 2026-12-27.

- Новая задача: папки, кода и отдельной фичи до неё не было. Ветка — от develop `fec31e1`, missus — от `e3a9d70`.
- Основа — `AURAT-0241` (принята, на проде с 2026-12-11): `users.signupPlatform` и страница `/backoffice/signups`.
- На проде сейчас: `bff…/v1/stats/widget` → `404` JSON; `web…/api/stats/widget` → `200 text/html` (SPA-fallback), как и
  описал владелец.

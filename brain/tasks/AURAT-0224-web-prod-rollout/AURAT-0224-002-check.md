# AURAT-0224-002 — Check

Date: 2026-11-29

- Папки `AURAT-0224-*` в брейне не было — задача новая. Брейн манора подтянут (`git pull --ff-only`,
  `bbc5025` → `df2a086`, 8 коммитов aura-app-manor), слот стартовал от него.
- Предшественники:
  - `AURAT-0124` (done, 2026-10-23) — `Dockerfile`, `deploy/web/*`, ресурс `aura-web` в
    `development`; в «Дальше» — прод-ресурс и релиз `develop` → `main`. Это образец.
  - `AURAT-0125` — origin веба в BFF руками владельца (папки в брейне нет, есть только ссылки).
  - `AURAD-0020` — решение: прод `web.aura-app.cc` из `main`, `bff.aura-app.cc`.
  - `AURAS-0004` — эксплуатация Coolify, раздел «The web client».
  - `AURAT-0209-015` п. 5, `AURAT-0209-020` — ворота публикации, п. 1 = эта задача.
  - `AURAT-0216` веб — `213-web-merge` в slave-1, «принято» на web-dev ещё нет.

# AURAT-0227-011 — contracts release + commit

Date: 2026-12-08

- Владелец (AskUserQuestion): «Да, выпускай v0.36.0».
- aura-contracts: коммит `6f41ccf` на `feature/v0.36.0-ad-attribution` → `main` `3460ab9`
  (`Merge feature/v0.36.0-ad-attribution`), тег `v0.36.0`, push в origin. Тег — lightweight
  (прежние были annotated); для git-зависимости npm разницы нет.
- aura-bff: `npm install` → `package-lock.json` на `3460ab9`. Прогон на настоящем v0.36.0:
  typecheck, lint, build, 3249 / 3249 тестов — зелёные.
- Коммит BFF `22b9966` в `feature/AURAT-0227-ad-attribution`. Missus не закоммичен (коммит —
  при закрытии задачи).

Дальше: «да» владельца на мёрж в develop (`wts-finish slave-2`) → 012-merge.

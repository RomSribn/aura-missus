# AURAT-0236-012 — Контракт опубликован, BFF на v0.37.0

Date: 2026-12-10

- Владелец: «Да, публикуй».
- `aura-contracts`: коммит `d24c646` на `feature/v0.37.0-conversations` → `main` `2f61822` (`Merge
  feature/v0.37.0-conversations`), тег `v0.37.0` → `2f61822`, push `main` и тега в origin.
- BFF: `package.json` → `github:RomSribn/aura-contracts#v0.37.0`, lock → `0.37.0` @ `2f61822` (блокер 1 ревью манора).
  Чистый `npm ci` (подложенный `dist` больше не нужен), `prisma generate`, `tsc`, eslint по изменённому, jest 214 / 3313,
  `nest build` — всё зелёное.
- Веб (`AURAT-0237`) извещён о теге.
- Коммиты в BFF — после «да» владельца: код задачи и пин контракта — двумя коммитами.

# AURAT-0287-009 — Пин контрактов v0.48.0

Дата: 2026-12-16. Манор проверил и принял правки шага `008`. Тег контрактов **v0.48.0** опубликован: `main 9ee2c04`,
это merge `a2b6877`; сам тег — `7d8c78f`.

## Сделано

- `npm install "@aura/contracts@github:RomSribn/aura-contracts#v0.48.0"`: явной командой, по опыту AURAT-0286.
  Теперь `package.json` указывает `#v0.48.0`, а в lock стоит `resolved … #9ee2c04e3e7f72814f25bca7530b8bb175e4c438`.
- Локальная сборка удалена: `rm -rf node_modules`, затем `npm ci` с нуля и `prisma generate`.
- На чистом пине lint, typecheck и build проходят (код выхода 0). jest: **255 наборов, 4098 тестов**, все зелёные.
- Коммит BFF **`7696135`** `chore(deps): @aura/contracts v0.48.0 (AURAT-0287)` — это новая голова ветки
  `feature/AURAT-0287-bff-winback-email`.
- Worktree контрактов `project/slave-2/contracts` убран (`git worktree remove`). Общий клон чистый и стоит на
  `main 9ee2c04`.

## Дальше

Мёрж в develop — за манором, по слову владельца. Письма остаются выключенными. Отдельными вопросами владельцу:
ключи Resend, включение писем, прод. Missus коммитится при закрытии задачи.

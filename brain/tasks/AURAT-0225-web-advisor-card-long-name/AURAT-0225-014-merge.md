# AURAT-0225-014 — merge

Дата: 2026-11-30. Владелец: «коммить и мёржи» → вопрос о мёрже (AskUserQuestion) → «Да, мёрж».

- Коммит в ветке `feature/AURAT-0225-web-advisor-card-long-name` (master): `12a6c04` — «AURAT-0225: advisor
  cards keep to their column at any name and price», 8 файлов, +28 / −5. Автор — git config, без трейлеров.
- `wts-finish slave-3`: develop `5fde55d` → `7f983b9` (merge `--no-ff`), push `origin develop` — ок.
  Idle-слейвы 4 и 5 обновлены.
- missus: в ветке коммитов нет («Already up to date»), шаги 001–014 застейджены, не закоммичены — коммит
  один раз при закрытии задачи.
- Предупреждение: push missus `master` отклонён — `origin/master` aura-missus на 1 коммит впереди
  (`9b75c62` AURAI-0015 из другого манора), манорный `master` отстаёт (`df2a086`). Сейчас безвредно
  (пушить нечего); перед `wts-release` — подтянуть манорный missus `master` с origin (`--ff-only`).
- Прод (`web.aura-app.cc`) = `main`: правка дойдёт туда с выкатом develop в прод (поток AURAT-0224).

Дальше: проверка владельца на web-dev (`web-dev.aura-app.cc`) по списку из `012` → принято / замечания.

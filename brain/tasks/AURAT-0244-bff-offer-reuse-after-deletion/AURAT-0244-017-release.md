# AURAT-0244-017 — Релиз на прод

Date: 2026-12-11. Владелец (AskUserQuestion): «Да, релиз обеих» — AURAT-0241 + AURAT-0244, PR develop → main.

- Когда этот слот пытался открыть PR, GitHub ответил «No commits between main and develop». Выпуск уже сделан
  параллельно — **PR #16** «Release: client platform (AURAT-0241) + offer reuse after deletion (AURAT-0244)»,
  смёржен 2026-12-11 16:49 UTC. Слот этот мёрж не делал.
- `main` = **`e36a27e`**, в него вошёл develop `a6f26f0`. Coolify выкатывает прод; миграции
  `20261211120000_client_platform` → `20261211130000_erased_phones` применяются при старте.

## Проверка на проде (манор)
- Бэк-офис → «Удалённые аккаунты»: «Защита от повторной скидки: включена · ключ v1»; в логе старта нет
  `erased-phone protection is off`; error/fatal — 0.
- AURAT-0241: `desk:setup` на проде — её шаг, не этой задачи.

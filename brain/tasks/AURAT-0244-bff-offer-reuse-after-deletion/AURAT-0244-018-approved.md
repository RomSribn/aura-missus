# AURAT-0244-018 — Approved

Date: 2026-12-11. Status: **done**.

- Манор проверил прод `e36a27e` (PR #16):
  - миграции `client_platform` и `erased_phones` применились;
  - ключ задан, `_VERSION=1`; строки «erased-phone protection is off» в логе нет; error/fatal — 0;
  - `erased_phones` — 0 строк: после релиза аккаунты ещё не удалялись.
  Страницу «Удалённые аккаунты» на проде манор не открывал (временного оператора на проде не заводили).
- Владелец (AskUserQuestion): «Принято»; освободить слот — «Да, release».

# AURAT-0248-020 — Прод: BFF и веб выкачены, манор проверил

Date: 2026-12-13 · Манор `manor-1d`. Слово владельца в AskUserQuestion: «Выкатить BFF», затем «Выкатить веб».

## BFF — aura-bff #17

- develop `8210fd8` → main `d7c7dc6`, мёрж в 16:43:30Z. Coolify поднял контейнер `…-20261213T164330` в 16:45:47Z,
  старый убран.
- В релизе: `AURAT-0243`, `0248`, `0254`, `0257`; contracts v0.38.0 → v0.42.0.
- Миграции `20261211150000_operator_pushes` и `20261212100000_loyalty_levels_extension_ladder` применены
  (`_prisma_migrations`: завершены, не откатывались).
- Окно деплоя (`017`): сессий с `creditMinor > 0` и пустым `discountKind` — 0.
- Бэкфилл `discountKind`: FIRST_SESSION — 39, CAMPAIGN — 0, без скидки — 31.
- Новые таблицы пусты: `operator_pushes` — 0, `session_extensions` — 0. Операторов с правами — 0 из 2.
- За первые 37 минут 961 ответ: 200 / 201 / 204 / 304 и 7 × 404. Из них 6 × `GET /v1/horoscope` (маршрута нет ни до,
  ни после релиза, `AURAT-0039`) и 1 × `/favicon.ico`. Строк с level ≥ 50 — 0.
- Старые клиенты (прод-веб на contracts v0.37, приложение на OTA v3) с новым сервером работают.
- `LOYALTY_LAUNCHED_AT` и `EXTENSION_LADDER_LAUNCHED_AT` на проде не заданы: Луна и лестница продлений выключены.
- Право `clients` (`AURAT-0243-020`, п. 3) владелец выдаёт сам («Выдам сам»). Команда на сервере:
  `docker exec $(docker ps -q --filter name=de0sra2t2v3utotwvpbnfcsc) node dist/backoffice-operators.js grant <логин> clients`.
  Действует со следующего запроса.

## Веб — aura-web #7

- develop `b53851a` → main `0b898c9`, мёрж в 17:19:54Z. Контейнер `…-20261213T171954` работает с 17:22:10Z.
- В релизе: `AURAT-0240`, `0251`, `0255`, `0258`, `0261`, `0263`; contracts v0.37.0 → v0.41.0; новых переменных нет.
- Проверка гостем в headless Chrome:
  - Home и Advisors открываются;
  - BFF отвечает 200 на `app-config`, `advisors`, `sessions/pricing`;
  - ошибок в консоли нет, горизонтальной прокрутки нет;
  - Луны нет — у гостя при выключенной Луне так и должно быть.

## Дальше, каждое по слову владельца

- OTA приложения на сборку 41: `AURAT-0250`, `0256`, `0259`, `0260`, `0262`.
- `LOYALTY_LAUNCHED_AT` на проде — после OTA и правил для чаттеров (`AURAF-0025-012`). Ключ задаётся в Coolify, после
  него нужен Redeploy.
- `EXTENSION_LADDER_LAUNCHED_AT` — после `AURAT-0252` / `0253`.

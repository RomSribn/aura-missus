# AURAT-0228-015 — проверка web-dev (флаг выкл.)

Дата: 2026-12-08 · владелец: «проверь web-dev сам».

Coolify пересобрал web-dev после пуша `e9bcfe0` (`last-modified` 19:51:44 GMT; до этого — сборка
1 декабря, AURAT-0226). Проверка из слота без dev-сервера: curl + headless Chrome
(`--dump-dom`, `--log-net-log`), скрипт в scratchpad.

| Что | Результат |
|---|---|
| Код AURAT-0228 в сборке | да (2 чанка с маршрутом ad-attribution / `cookie-settings`) |
| CSP | без facebook |
| Бандл, 11 чанков | `connect.facebook.net` — 0 |
| `/` | баннера нет (нет Accept/Reject, нет `role="dialog"`), строки «Cookie settings» нет |
| `/?topic=love&utm_source=facebook&fbclid=…#ask` | баннера нет; чип **Love** выбран (`aria-pressed`), у Ask кольцо `#ask` |
| `/#cookie-settings` | шторка не открывается (без флага её нет) |
| `/me` (гость) | без «Cookie settings» |
| Сеть на всех четырёх | запросов к facebook.com / facebook.net — 0 |

Сайт без флага — как был, плюс `?topic=`.

Открыто: живая проверка с флагом (баннер, Accept/Reject, пиксель, Test events, дедуп с CAPI,
in-app браузеры Instagram/Facebook) — нужны dataset id и test event code от владельца и
`VITE_META_PIXEL_ENABLED=true` + `VITE_META_DATASET_ID` в Coolify web-dev.

## Координатор (manor-1d), независимо

Совпало: контейнер на `e9bcfe0`, `VITE_META_*` в Coolify не заданы, CSP без facebook, в JS нет
`connect.facebook.net` / `fbq(`; `/` и `/me` — баннера нет, запросов к facebook и к
`/v1/me/ad-attribution` — 0. На bff-dev после вызовов из `013`: `ad_attributions` — 0 строк,
согласий — 0 (флаг BFF выкл. — не пишет), пополнения за день — 4, все `CANCELLED`.
Значит, `013` проверил форму запросов и ответы, не запись — запись проверяется вместе с живой
проверкой (флаги BFF и веба вкл.). Ветку держим до неё; `wts-release` — по «да» владельца.

# AURAT-0228-014 — merge

Дата: 2026-12-08 · slave-2 · `feature/AURAT-0228-web-ads-attribution`

## Одобрение владельца

На вопрос «закоммитить (бамп контракта отдельно, потом код) и смёржить в develop?» — ответ во вкладке:
**«Коммиты и мёрж»**. Перед этим владелец: «проверь сам, креды ты знаешь» → проверка на bff-dev (`013`).
Условие «веб после BFF» выполнено: AURAT-0227 в develop BFF (`fda09f2`), на bff-dev.

## Коммиты (aura-web, без Co-Authored-By)

- `93f6498` AURAT-0228: @aura/contracts v0.36.0
- `dab58b7` AURAT-0228: ad measurement behind consent — banner, cookie settings, Meta pixel, attribution to the BFF

## Merge

`wts-finish slave-2`: `develop` `c1a5d23..e9bcfe0`, пуш на origin прошёл; idle-слоты 3–5 обновлены.
Missus не коммичен — коммит при закрытии задачи.

## Дальше

manor-1d проверяет web-dev вместе с bff-dev: флаг выкл. — баннера нет, запросов к Meta нет.
Живая проверка пикселя (Test events, дедуп с CAPI, in-app браузеры Instagram/Facebook) — когда
владелец даст dataset id и test event code. NAVIGATION.md обновлён (вне git): §1.3 баннер и Cookie settings, строка на Home и `?topic=`, строка в `/me`, §5 deep links, §6 события пикселя.

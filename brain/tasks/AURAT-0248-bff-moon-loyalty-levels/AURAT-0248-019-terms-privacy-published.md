# AURAT-0248-019 — Terms и Privacy опубликованы, манор сверил

Date: 2026-12-13 · Манор `manor-1d`. Владелец опубликовал промпт из `018` («опубликовал, сверяй»). Манор снял обе
страницы headless Chrome (`innerText` и разметку) и сравнил со снимком до публикации и с промптом дословно.

## Terms — https://aura-app.cc/terms/

- «Last updated 13 December 2026», якоря `#s01…#s15`.
- §06: пять блоков дословно и по порядку между «Paid sessions are private conversations with an advisor» и
  «Cancelling and rescheduling». Заголовки абзацев — `<strong>`, как «Buying in the app.» в §07.
- Восемь уровней — таблица, имена и значения как в `LOYALTY_LEVELS` ($20 2% … $350 25%). На 320 и 375 px
  таблица в экран помещается, горизонтальной прокрутки нет.
- Против снимка до публикации больше ничего не изменилось. «spent» на странице одно, и оно старое — в §07 о
  возврате («If they have already been spent, your balance goes below zero»), к Луне не относится.
- Косметика: на 320 px у строк Almost Full и Full Moon «·» переносится в начало второй строки. Не правим.

## Privacy — https://aura-app.cc/privacy/

- «Last updated 13 December 2026» — та же дата, что у Terms; якоря `#s01…#s13`.
- §03: строка «Service notifications…» с новым текстом, сразу за ней две строки `AURAT-0243` («Occasional
  offers…», «Keeping a record…»). Сразу за «Processing credit purchases…» — две строки Луны.
- §05: пункт Google (Firebase) дословно, старой фразы «Notifications tell your device…» нет.
- §07: «Notices and offers from our team» (`<dt>`, как «Push notification tokens») сразу после записи о токенах.
- §10: первый абзац дословно — новый текст и прежний хвост с «You can turn them off…». Старой первой фразы нет.
- Против снимка до публикации больше ничего не изменилось.

Переводов страниц нет (`/de/terms/`, `/de/privacy/`, `/fr/…`, `/es/…` — 404): отстать от английского нечему.

## Что это открывает

- `AURAF-0025`, «Порядок слотов» п. 1: Terms и Privacy опубликованы, проверка Play пройдена (`008`).
- `AURAT-0243-020`: Privacy v2.1 опубликована (`AURAT-0243-022`).
- Прод-релиз BFF теперь ждёт только слова владельца.

Состояние BFF на 2026-12-13: develop `8210fd8` против main `e36a27e`, открытых PR нет.
- Семь коммитов: `AURAT-0243`, `0248` + `0254`, `0257`, contracts v0.39.
- Две добавочные миграции: `20261211150000_operator_pushes`, `20261212100000_loyalty_levels_extension_ladder`.
- `@aura/contracts`: v0.38.0 → v0.42.0.
- На проде (Coolify, `bff.aura-app.cc`) нет `LOYALTY_LAUNCHED_AT` и `EXTENSION_LADDER_LAUNCHED_AT`. После
  релиза Луна и лестница продлений остаются выключены, пока ключ не задан.

Дальше, каждое по слову владельца: BFF develop → main, потом веб develop → main, потом OTA приложения. После них —
`LOYALTY_LAUNCHED_AT` на проде, когда готовы правила для чаттеров (`AURAF-0025-012`, `014`). Terms уже описывают
Луну, поэтому затягивать с запуском не стоит.

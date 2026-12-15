# AURAT-0280-012 — Ревью, мёрж в develop веба и проверка (фаза 1)

Date: 2026-12-15 · Манор `manor-1d`.

## Ревью манора (`review-slave`)

- Застейдженный дифф слота 1 веба (26 файлов, +621 / −76): блокеров нет. Сверка со спекой `006` с правкой `008`
  (`randomUuid()`) и с опубликованной Privacy (`009`) — совпадает по каждому пункту.
- Проверки манора в слоте: lint + steiger и typecheck — чисто; затронутые тесты 145 / 145; тесты рекламы и под
  `TZ=America/New_York`.
- Мелочи, слово владельца — «Мелочи, потом в develop (Recommended)»:
  1. first touch на старте и для «accepted», когда старый старше 90 дней — оставить, записать в `010` как намеренное;
  2. два теста на три случая → `test.each`;
  3. неровные переносы комментариев.
- Слот — `011`, коммит `8144b9b`. Перепроверка: `test.each` на месте, комментарии ровные, без `Co-Authored-By`.

## Мёрж

`wts-finish slave-1` (aura-web-manor): develop `110a668..646c134`. Мёрж — по тому же слову владельца.

## web-dev (`646c134`, сборка 15:22:32 UTC)

На web-dev флаг пикселя выключен. Пояса New York, Berlin, UTC и New York с GPC: баннера нет, пиксель не
стартует, first touch не пишется, запросов к Meta нет — как до мёржа.

## С флагом — локальная сборка манора

Сборка: `646c134`, vite, `VITE_META_PIXEL_ENABLED=true`, датасет Aura Web.

Как проверялось:
- headless Chrome, чистый профиль на каждый сценарий;
- пояс — `Emulation.setTimezoneOverride`;
- GPC — `navigator.globalPrivacyControl` через `addScriptToEvaluateOnNewDocument`;
- запросы к facebook.* заблокированы, вызовы пикселя читаются из очереди `fbq`;
- скрипт `w12-0280.mjs` в tmp манора.

| Сценарий | Результат |
|---|---|
| New York, без выбора, `/start` с UTM и fbclid | баннера нет; `set autoConfig false` → `init` → `PageView`; first touch (`utm_source=meta`); `_fbc`; выбор не записан |
| … Cookie settings → «Save choices» без изменений | тумблер был включён; выбор не записан |
| … тумблер выкл. → «Save choices» | `rejected`; `consent revoke`; first touch и `_fbc` стёрты |
| … следующая страница | пиксель не стартует; выбор `rejected` |
| Berlin, без выбора | баннер; пикселя, first touch и запросов к Meta нет |
| … Accept | `PageView`, first touch, `_fbc`; выбор `accepted` |
| New York + GPC | баннера нет; пикселя, first touch и запросов нет; тумблер в настройках выключен |
| Etc/UTC | баннер: неясный пояс — спросить |

`_fbc` проверялся на `localhost`. На `127.0.0.1` cookie на IP-адрес не ставится, на домене это не проявляется.

Events Manager, датасет Aura Web → Settings: Automatic website matching — Off (решение AURAT-0228 в силе).

Вживую не проверено: CompleteRegistration из браузера для нового аккаунта — нужен новый номер. Покрыто тестами
`auth-dialog`, `firebase-sign-in`, `ad-consent`.

## Дальше

1. Прод: PR develop → main веба, Coolify выкатывает сам. Только по слову владельца.
2. Затем та же проверка на `web.aura-app.cc` (флаг включён).
3. В отчёте кампании — LPV и клики до и после выкатки.

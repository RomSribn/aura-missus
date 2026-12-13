# AURAT-0233-001 — release notes: Android 1.4.0 (41)

Дата: 2026-12-10 · Платформа: Android · Трек: internal testing → production · Статус: собрано. Сначала internal
testing: проверка OTA на телефоне владельца.

## Слова владельца

- Повод: «давай проверим на телефоне, можно сделать прод релиз для internal testing?».
- Версия: «1.4.0 (Recommended)».
- 1.3.0: «Да, 1.3.0 уже у людей» — значит, в «What's new» одна короткая строка.
- Push бампа в develop: «Да, коммит и push».
- Брейн: «Да, коммит и push».

## Сборка

| | |
|---|---|
| Версия | `versionName` 1.4.0, `versionCode` 41 (было 1.3.0 / 40) |
| Исходник | `develop` приложения `6805e91`: бамп и запись сборки. До него `9c05657`: ключ подписи в манифесте, адрес сервера и ключ клиента в env |
| Команда | `npm run aab:prod` в маноре под Node 22.24.0 (`PATH=~/.nvm/versions/node/v22.24.0/bin:$PATH`), после `npm ci`. Гейт `checkOtaRelease` пройден, R8 отработал |
| Файл | `/private/tmp/claude-501/aura-coord/apk/aura-41-prod.aab` (68,3 МБ), SHA-256 `7b002ed9f5f96f14…`. В маноре — `android/app/build/outputs/bundle/release/app-release.aab`, его перезапишет следующая сборка |
| Тестерам | Staging APK не собирался |

## Запись сборки (OTA)

- Файл: `ota/builds/android-41-prod.json` в `6805e91`.
- Env-отпечаток `ac8542bdbd2b`, native fingerprint `62166d4ca2da…`. Внутри AAB в `classes.dex` тот же отпечаток.
- Канал `prod`. Коммит записи `9c05657` — это HEAD в момент записи; бамп с записью лёг коммитом позже.
- Бандлы для этой сборки публикуются только против этой записи (`npm run ota:prod -- --build 41 …`).

## Что внутри (с 1.3.0 / 40)

- `AURAT-0230` — обновления JS по воздуху (hot-updater 1.2.0, свой сервер `ota.aura-app.cc`).
  - Проверка — при запуске и при возврате из фона, не чаще раза в 15 минут.
  - Применение — при следующем запуске.
  - «Срочный» выпуск применяется только на корне вкладки, без открытой шторки и без меток «занято».
  - Публичный ключ подписи — в манифесте.
- Видимого для людей ничего нет.

## Зависимости и порядок

1. **Сервер OTA.** Поднят 2026-12-10 (`AURAT-0230-013`): Postgres, Garage, `ota-server`, rate limit. Проверен
   снаружи.
2. **Прод-BFF.** Не меняется.
3. **Privacy и Data safety.** Новых данных нет. Телефон шлёт серверу OTA только версию приложения, канал,
   отпечаток и платформу, ID установки не шлёт (`AURAD-0026`, ревью спеки `AURAT-0230-008`).
4. **Офлайн-копия ключа подписи** (`~/.aura-ota/bundle-signing-key.json`) — у владельца, до production. Без неё
   потеря Mac означает конец OTA для этой сборки.

## Play Console — «What's new» (≤ 500 знаков; самая длинная строка — 38)

Одна строка — решение владельца: 1.3.0 уже у людей, а OTA им не видна. Скрипт проверил `- `, NFC и ș / ț в ro.
Глоссарий таких слов не содержит. ga и mt берут en-US. Перевод манора, без отдельной вычитки.

```
<en-US>
- Fixes and improvements.
</en-US>
<de-DE>
- Fehlerbehebungen und Verbesserungen.
</de-DE>
<fr-FR>
- Corrections et améliorations.
</fr-FR>
<es-ES>
- Correcciones y mejoras.
</es-ES>
<pt-PT>
- Correções e melhorias.
</pt-PT>
<it-IT>
- Correzioni e miglioramenti.
</it-IT>
<nl-NL>
- Oplossingen en verbeteringen.
</nl-NL>
<pl-PL>
- Poprawki i ulepszenia.
</pl-PL>
<sv-SE>
- Felrättningar och förbättringar.
</sv-SE>
<cs-CZ>
- Opravy a vylepšení.
</cs-CZ>
<da-DK>
- Fejlrettelser og forbedringer.
</da-DK>
<fi-FI>
- Korjauksia ja parannuksia.
</fi-FI>
<el-GR>
- Διορθώσεις και βελτιώσεις.
</el-GR>
<hu-HU>
- Hibajavítások és fejlesztések.
</hu-HU>
<ro>
- Remedieri și îmbunătățiri.
</ro>
<sk>
- Opravy a vylepšenia.
</sk>
<sl>
- Popravki in izboljšave.
</sl>
<hr>
- Ispravci i poboljšanja.
</hr>
<bg>
- Корекции и подобрения.
</bg>
<et>
- Parandused ja täiustused.
</et>
<lv>
- Labojumi un uzlabojumi.
</lv>
<lt>
- Pataisymai ir patobulinimai.
</lt>
```

## Проверка в internal testing (до production)

1. Поставить 41 из internal testing. В профиле версия «1.0.0» — это ожидаемо: `APP_VERSION` не следит за
   `version.properties` (бэклог).
2. Пробный OTA-бандл — исправление `APP_VERSION` на «1.4.0», только JS.
   - Коммит в develop — по «да» владельца.
   - Публикация: `npm run ota:prod -- --build 41 --rollout 100 --yes`, только по «да» владельца. Сборка 41 пока
     только у тестировщиков, поэтому 100% никого лишнего не задевает.
3. Холодный старт и пара секунд на скачивание, затем второй холодный старт. В профиле — «1.4.0».
4. `bundle disable <id>`, затем холодный старт: бандл откатился, в профиле снова «1.0.0». После этого бандл
   включить обратно или опубликовать заново.
5. `adb logcat | grep '\[ota\]'` — при успехе пусто.

## Известное

- `APP_VERSION` в профиле не следует за `version.properties`. Пробный бандл ставит 1.4.0. Чтобы версия всегда
  совпадала, её надо брать из натива — это сборка для стора, бэклог.

## OTA 2026-12-11 → 41

- Бандл `01a265bc-da49-7c4c-a14c-0dbd7a422724` (label v2), канал prod, выкатка 10% (`--rollout 10`), не срочный.
- Источник: `develop` `a6f1fc7` в маноре, после `npm ci`; дерево чистое до и после.
- Владелец: «Сразу прод» (AskUserQuestion, 2026-12-11, вариант без staging).
- Внутри: `AURAT-0242` — приложение называет BFF свою платформу заголовком `X-Aura-Platform` (`android` / `ios`)
  в каждом запросе; `@aura/contracts` v0.35.0 → v0.38.0 (только JS).
- Сервер: прод-BFF до релиза `AURAT-0241` заголовок игнорирует — вреда нет; платформа в Chatwoot появится с
  прод-релизом 0241 (ждёт строку Privacy §02).
- Повышение доли — по отдельному «да»: `npx hot-updater bundle update <id> --rollout-cohort-count 500 --yes`.

What's new (en-US, внутреннее): Under-the-hood improvements to support.

## OTA 2026-12-12 → 41

- Бандл `01a26c3a-3a51-737f-9b2b-1f19e8367c1a` (label v3), канал prod, выкатка 100% (`--rollout 100`), не срочный.
- Источник: `develop` `9c9502c` в маноре, после `npm ci` под Node 22.24.0. Пробный прогон без `--yes` прошёл все
  проверки. Дерево чистое до и после.
- Владелец, AskUserQuestion 2026-12-12: на вид — «Да, вид ок», на OTA — «Да, 100%». Staging-сборки нет, поэтому
  сразу prod, как у `0242`.
- Внутри: `AURAT-0247` — контрастная палитра. Текст и значимые иконки держат 4.5:1, белый стоит только на насыщенных
  заливках, плейсхолдеры полей бледные (`inkPlaceholder`). Плюс `AURAT-0242` из v2 — теперь у всех установок.
- v2 (10%) и v1 (100%) остаются включёнными. v3 новее обоих и открыт всем, так что все установки сборки 41 перейдут
  на v3: первый холодный старт скачивает бандл, второй его запускает.
- Если с бандлом беда: `npx hot-updater bundle disable 01a26c3a-3a51-737f-9b2b-1f19e8367c1a --yes`. Устройства
  откатятся на предыдущий подходящий бандл (v2 или v1, по своей выборке).

What's new (en-US, внутреннее): Easier-to-read text and buttons.

## OTA 2026-12-13 → 41

- Бандл `01a27075-a789-7abc-8bd7-707c76ce18e4` (label v4), канал prod, выкатка 100% (`--rollout 100`), не срочный.
- Источник: `develop` `f48357c` в маноре, после `npm ci` под Node 22.24.0. Пробный прогон без `--yes` прошёл все
  проверки. Дерево чистое до и после.
- Первая попытка с `--yes` упала на сборке бандла, до загрузки, — ничего не опубликовано. Metro не нашёл
  `libphonenumber-js/min/exports/isPossiblePhoneNumber.js`, хотя файл был на диске: у watchman после `npm ci` осталась
  старая картина корня. `watchman watch-del` и `watch-project` для корня манорского aura-app — и вторая попытка прошла.
- Владелец, AskUserQuestion 2026-12-13: «OTA 100%». Staging-сборки нет, поэтому сразу prod, как у v2 и v3.
- Порядок с сервером соблюдён: прод-BFF (aura-bff #17, `AURAT-0243`, `0248`, `0254`, `0257`) и прод-веб (aura-web #7)
  выкачены раньше в тот же день — `AURAT-0248-020`. Terms и Privacy о Луне и напоминаниях опубликованы до этого
  (`AURAT-0248-019`).
- Внутри:
  - `AURAT-0250` — уровни Луны: скидка Луны в брони, быстрой брони и шторке продления; 409 «цена изменилась»
    перечитывает цену; `@aura/contracts` v0.35.0 → v0.41.0 (только JS);
  - `AURAT-0256` — вид Луны как на холсте, короткие даты, текст убывания и напоминание об убывании;
  - `AURAT-0259` — плюралы португальского по pt_PT;
  - `AURAT-0260` — после брони показывается списанная сумма, а не котировка; подпись экономии из
    `session.discountKind`;
  - `AURAT-0262` — без строки «Spent in the last 30 days» под карточкой Луны.
- Луну на проде не видно, пока на BFF не задан `LOYALTY_LAUNCHED_AT`: без `wallet.loyalty` нет ни карточки, ни скидок,
  ни напоминаний.
- Новое хранилище одно: файл просмотренных поздравлений Луны (`moon-level-up`). Старый JS его не читает, так что
  откат на v3 безопасен.
- v1, v2 и v3 остаются включёнными. v4 новее всех и открыт всем, так что все установки сборки 41 перейдут на v4:
  первый холодный старт скачивает бандл, второй его запускает.
- Если с бандлом беда: `npx hot-updater bundle disable 01a27075-a789-7abc-8bd7-707c76ce18e4 --yes`. Устройства
  откатятся на v3.

What's new (en-US, внутреннее): Clearer booking totals and Portuguese as written in Portugal; Moon levels ready for launch.

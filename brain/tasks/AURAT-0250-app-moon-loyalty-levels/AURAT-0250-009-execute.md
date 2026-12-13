# AURAT-0250-009 — Execute

Дата: 2026-12-13. Слот: slave-1, ветка `feature/AURAT-0250-app-moon-loyalty-levels`. Код **не закоммичен**, всё в
индексе (`git add -A`) — на ревью манора, мёрж только по «да» владельца.

## Что сделано (по спеке `005` ред. 2)

- **Контракты:** `@aura/contracts` → `v0.41.0` (`levels`, `Session.discountKind`). Без них код работает: лестница
  не открывается без `levels`; «после оффера» без `discountKind` решает кошелёк (§6).
- **Кошелёк:** `loyalty` в сторе; `useWalletLoyalty`; перечитывание на возврате в приложение (не чаще 60 с), после
  пополнения и по пингу `wallet.changed`.
- **Скидка в цене:** `block-discount` переехал в `entities/session/lib`, вид `moon` (по `loyaltyLevel`).
  - Бронь: карточка `MoonPriceCard` вместо купона.
  - Быстрая бронь: заголовок скидки — `discountTitleOf`.
  - «Готово»: «You saved $X with your moon».
- **Продление:** цены продления берутся из `GET /v1/sessions/:id/extension-pricing`; `expectedCostMinor` уходит
  с продлением.
  - 409 `session_price_changed` → `ExtendRefusedError('priceChanged')`: шторка остаётся, цены перечитываются,
    показывается ошибка «цена изменилась»; ничего не списано.
  - Шторка: `MoonChip` / подпись кампании, зачёркнутая обычная цена.
- **Профиль:** `MoonCard` (три варианта: нет луны / держится / убывает) + строка «потрачено за 30 дней».
- **Экран «How the moon grows»** (`screens/moon-ladder`, Profile stack, таб-бар скрыт).
- **Поздравление** (`features/moon-level-up` + `app/providers/MoonLevelUpHost`):
  - раз на `reachedAt` на аккаунт и телефон, запись в `Documents/aura-moon-seen.json`;
  - вариант дня запуска;
  - показывается только на корне вкладки без шторки. Предикат `app/navigation/tab-root.ts` общий с OTA.
- **Напоминания** (Android, notifee TIMESTAMP без alarmManager):
  - канал «Your moon» создаётся с первым напоминанием и переименовывается со сменой языка;
  - id `moon-wane-<n>`; окно 10–20, `ordinal ≤ 3`;
  - снимаются при `remindersAllowed: false` / без луны / при выходе;
  - на офлайн-холодном старте поставленные напоминания не трогаются;
  - фоновый пинг `wallet.changed` ставит их без сети;
  - тап по напоминанию → Профиль.
- **Чат:** строка «$X more lights your first moon…» после законченной сессии по офферу — в карточке отзыва
  или отдельно. С лестницей от сервера — «…, up to {{top}}%» (`afterOfferUpTo`, top — процент верхней фазы из
  `levels`); без неё — без «up to».
- **Попутно:** `AttachmentVoice` на чужом пузыре — трек `teal`, кольцо `tealInk` (AURAT-0247-016).

## Переводы

- Неймспейс `moon` повторяет веб AURAT-0251 (`entities/moon/config/locales`): те же ключи и английский; 23 языка
  взяты оттуда как есть.
  - Свои ключи приложения: `card.atTop`, `card.howItGrows`, `card.steps`, `card.stepsNone`,
    `levelUp.launchTitle`, `levelUp.launchText`. Переведены мной; веб может забрать — написал 0251.
- Экран лестницы говорит ключами веба `moon:ladder.*` (title, intro, from, you, note) — английский совпал
  дословно, переводы 0251 взяты как есть; своего неймспейса `moon-ladder` нет. `levelUp.ladder` веба
  (вторая кнопка поздравления) не взят — в приложении у шторки одна кнопка.
- 0251 взял у приложения `card.howItGrows` / `card.steps` / `card.stepsNone` — оба клиента говорят одинаково.
- `push` (канал, заголовок и текст напоминания), `paid-session` `error.priceChanged`,
  `booking` `booked.savedMoon`, `session` — 24 языка.
- Глоссарий → `version: 5`: moon, moon-wane, moon-spent, 8 фаз (из файлов веба).
- `@max` подняты по факту языков: `card.none` 22 → 26 (pl), `ticket.applied` 14 → 18 (ga).
- `SAME_AS_ENGLISH`: `moon:chip` и `moon:card.pct` в 11 языках (процент пишется как в английском).
- Нужна проверка носителем (`@sensitive payment`): весь `moon` (с `ladder.*`), push-напоминание,
  `priceChanged`, `savedMoon`.

## Отступления от канваса / спеки — на решение ревью

1. **Строки ticket / levelUp / afterOffer / spent — в неймспейсе `moon`, а не в слайсах.** Так их формулировка и
   перевод совпадают с вебом. Неймспейс `moon-level-up` не заводился.
2. **Карточка цены в брони:** строка экономии без жирной суммы (одна строка веба `ticket.saving`).
3. **«После оффера»:** без жирного, текст как на вебе; «up to 25%» — только когда сервер прислал `levels`.
4. **Пуш-напоминание:**
   - заголовок «Your moon is waning» (= `card.waningEyebrow` веба);
   - в тексте только проценты, без имени фазы: фоновый пинг не несёт уровня;
   - на последней ступени текст «your −X% ends».
5. **fr:** у веба перед % стоит U+202F; оставлено как есть (тест приложения требует U+00A0 только перед ?!:;»).

## Проверки (в слоте)

- `npx tsc --noEmit` — чисто; `npm run lint` (`--max-warnings 0`) — чисто.
- `jest --no-watchman`: **305 наборов, 3889 тестов — зелёные** (после переезда лестницы в `moon`). Новые тесты:
  - `entities/moon` (расписание, убывание, «держится до», шаг до next, `MoonCard` в трёх вариантах, подпись
    ряда лун, контраст);
  - `features/push` (`moon-reminders`, переименование канала);
  - `features/moon-level-up` (`levelUpOf`, хук: один раз, вариант запуска, ждёт корня вкладки);
  - `app/navigation/tab-root` (общий предикат; OTA-тест проверяет, что получает его);
  - `entities/session` (409 → `priceChanged` / `ended`, цены продления, луна в скидке);
  - `entities/wallet` (`loyalty` в сторе, `useWalletLoyalty`);
  - `booking` (`discountTitleOf`, «saved with your moon»);
  - `paid-session` (перечитывание после «цена изменилась», луна в шторке);
  - `chat-thread` (`use-moon-after-offer`).
- Мок notifee в `jest.setup.js` дополнен: `isChannelCreated`, триггеры, `TriggerType`.

## После мёржа — в маноре (§11)

bff-dev + тестовый номер:
- уровень в брони и шторке продления;
- карточка в профиле, поздравление;
- напоминание: `getTriggerNotifications` → перезагрузка эмулятора → проверить снова;
- холодный старт после OTA;
- `wallet.changed` в фоне (оплата с веба).

BFF 0254 (`levels` / `discountKind`) закрыт: develop `36aa433`, на bff-dev. На сервере без него лестница не
открывается, а «после оффера» решает кошелёк.

## OTA

`src/`, `jest.setup.js`, глоссарий и пин `@aura/contracts` (JS-пакет); `npx hot-updater fingerprint create` —
`fingerprint.json` не меняется → JS-обновление по воздуху.
Данные: новый файл `aura-moon-seen.json`. Старый JS его не читает, и ему это не мешает. Миграций нет.

# AURAT-0252-002 — Сверка спеки `AURAT-0249-004` с кодом develop `f48357c`

Date: 2026-12-13. Слот slave-1, ветка `feature/AURAT-0252-extension-ladder`. Кода ещё нет.

## Уже есть (001 — сверено, не переделываю)

- `usePaidSession.readPricing`: при живой сессии — `fetchExtensionPricing(sessionId)`, 404 старого BFF → `pricing`
  советника (`NO_EXTENSION_PRICING_STATUS`). Сброс цены при смене сессии и после успешного `extend` — ✓.
- `extend` шлёт `expectedCostMinor` = `costMinor` выбранного блока; 409 `priceChanged` → ошибка + перечитать — ✓.
- Шторка: `MoonChip` / строка кампании под подзаголовком; карточка блока — `PriceTag` (зачёркнутая `inkStruck`,
  итог `accentInk`) — ✓. У `PriceTag` есть тёмный вариант (белый + `strikeOnDark`) — пойдёт в баннер.
- Контракты `v0.41.0`: `blocks[].extensionDiscount { ordinal, pct } | null`, `extensionLadderPct: number[] | null` — ✓.
- Нет: строки в баннере, чипа продления и ленты, уведомления, канала `sessions`, цели тапа `extend`, токена белого 12%.

## Отличия и находки

1. **Ошибка в 001 (чиню здесь).** Продление со скидкой только лестницы (базы нет): `discount = null`,
   `creditMinor > 0` → `blockDiscountOf` решает `credit` (плоский кредит старых сборок). Видимого текста нет, но
   ставка в подзаголовке без скидки. Для ответа `extension-pricing` база берётся только из `discount`.
2. **Цена за минуту.** Спека: «уже со всеми скидками (из ответа)», но поля со сниженной ставкой в ответе нет —
   есть `priceMinorPerMinute` (до скидок). Сейчас ставка = `discountedMinor(priceMinorPerMinute, base.pct)`.
   Предлагаю `base.pct + extensionDiscount.pct` (по контракту итог = база + добавка после потолка; оба числа с
   сервера) — на холсте $1.99 −10% = $1.79. Альтернатива — `costMinor / minutes` самого короткого блока.
3. **Где ставится уведомление.** Сессию знает тред (`usePaidSession`); фичи друг друга не импортируют. Предлагаю:
   `features/push` даёт `useSessionEndingReminder(session, advisorName)`, тред (`screens/chat-thread/model`)
   его вызывает. Следствие: ставится, если при уходе в фон смонтирован тред с живой сессией (тред остаётся
   смонтированным в стеке Chats и при переходе на другие вкладки; не ставится, если человек вышел из треда в список).
   Альтернатива крупнее — общий стор живых сессий на уровне app.
4. **Строки уведомления — в неймспейсе `push`**, рядом с остальными каналами и напоминаниями: `channels.sessions`,
   `sessionEnding.title` / `sessionEnding.body` (в спеке — `paid-session` `notify.*`, `channel.sessions`). Только
   приложение, вебу не общие.
5. **Источник скидки кампании в баннере:** «Extension 3 −5% · 20% OFF · Winter sale» — та же `discountLineOf`,
   что в шторке; новой строки не завожу.
6. **Цвет цены в баннере:** на холсте `#F4C7CF` (не из белого списка на plum) → `PriceTag dark`: итог белый,
   зачёркнутая `strikeOnDark`.
7. **Баннер сейчас — один `Pressable`** (вся карточка → экран сессии). Кнопка «Extend» внутри доступной группы
   не видна читалке → строка с кнопкой выносится из `Pressable` соседом, верх баннера ведёт себя как раньше.
8. **iOS:** уведомление и там (спека — «обе платформы»), в отличие от лунных напоминаний (только Android); едет
   со следующей iOS-сборкой. Нет разрешения (`authorizationStatus`) — не ставим и не просим.
9. **Цель тапа:** `{ action: 'session-ending', advisorId }` → `openThread(advisorId, { extend: true })`. В контракт
   навигации — `ChatThread.params.extendAt?: number` (метка тапа, как `promoSheet.at`). Тред открывает шторку,
   когда сессия прочитана и живая; иначе — просто тред.
10. **Цена при входе в `nearEnd`** перечитывается один раз (спека «когда запрашивать»); до того — нынешняя
    предзагрузка для «Extend +N min».
11. **FYI натив:** ядро notifee уже вливает `SCHEDULE_EXACT_ALARM` в манифест (своего нет). Мы его не используем
    (`SET_AND_ALLOW_WHILE_IDLE`), натив не меняю.

## Что делаю (по спеке)

- 002 баннер: строка `nextBlock` + `PriceTag dark` + источник (`extensionStep` · Луна / кампания) + кнопка
  `extendCta` (`accentStrong`); токен белого 12% (`theme.plumOverlay`-подобное имя) + плитка часов на нём.
- 003 шторка: чип `extensionChip` (`accentSoft` / `accentInk`) рядом с Луной / кампанией; лента по
  `extensionLadderPct` (`ladderTitle`), ячейка текущая / пройденные / будущие; ставка — п. 2.
- 004 уведомление: канал `sessions` (HIGH), `useSessionEndingReminder`, notifee TIMESTAMP +
  `alarmManager: { type: SET_AND_ALLOW_WHILE_IDLE }`, id `session-ending-<sessionId>`, цель тапа.
- 005 строки 24 языка; `@sensitive` / `@max` по спеке.
- Тесты — по разделу спеки «Тесты».

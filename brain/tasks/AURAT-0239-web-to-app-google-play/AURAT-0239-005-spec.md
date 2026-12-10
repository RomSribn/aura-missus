# AURAT-0239-005 — Spec

Type: task (без нового feature-файла; строка скоупа `AURAF-0020`; источник `AURAI-0015`).
Status: **done 2026-12-10 (015, после правки текста — 018) — approved 2026-12-10 (006): `/booked` + Home всем на Android; `/me` нет; iOS / десктоп — нет; клик в Meta — нет**.
Репо: `aura-web`. Сервер и контракты не меняются.

## Цель

Человек на Android видит на вебе ссылку на приложение Aura в Google Play (`cc.silvermind.aura`) там, где
приложение ему полезно, и не там, где оно мешает заплатить. Установка с веба видна в Play Console по
`referrer`. Аккаунт общий — в приложении вход тем же номером, баланс и чаты те же.

## 1. Ссылка и атрибуция (`shared/config/app-store.ts`)

- `PLAY_STORE_APP_ID = 'cc.silvermind.aura'`.
- `playStoreUrl(placement)` →
  `https://play.google.com/store/apps/details?id=cc.silvermind.aura&referrer=<encoded>`,
  где `referrer` = `utm_source=web&utm_medium=web2app&utm_campaign=<placement>` (URL-encoded целиком —
  так Play Console разбирает его в «Acquisition → Campaigns»).
- `placement` — литерал из `APP_PLACEMENTS` (`booked` / `me` / `home`, по решению владельца) — одна
  точка правды, без строк в компонентах.
- Ссылка — обычный `<a href>` `target="_blank" rel="noopener noreferrer"`: Chrome на Android и
  встроенные браузеры Instagram / Facebook отдают `play.google.com` приложению Play. `market://` не
  используем (на устройстве без Play — мёртвая ссылка). Поведение во встроенных браузерах — проверка
  манора на реальном телефоне после мёржа.

## 2. Платформа (`shared/lib/browser/platform.ts`)

- `isAndroid()` — `navigator.userAgentData?.platform === 'Android'`, иначе `/Android/i` в
  `navigator.userAgent` (UA reduction Chrome сохраняет `Android`). Одна функция, читается один раз.
- Ссылка рендерится **только при `isAndroid()`**: на iPhone и десктопе её нет (приложения в App Store
  нет — `APL639161`). Варианты для десктопа — решение 2.

## 3. Где показывать (решение 1; рекомендация манора — ✓)

| Место | Что | Рекомендация |
|---|---|---|
| **`/booked/:id`** — после любой оплаты | карточка под кнопками: «Get a reminder when it starts» / «The Aura app for Android tells you when your session begins. Log in with the same number — your balance and chats are there.» + кнопка «Get it on Google Play» | ✓ — сильный довод: веб не будит закрытую вкладку, приложение шлёт пуш |
| **`/me`** | строка «Get the Android app» в рейле под секциями (на телефоне — в списке строк, с шевроном) | ✓ — постоянное место, не мешает |
| **Home** | ненавязчивая плашка после Daily-баннера (ниже Ask и оффера — воронку не перекрывает), с «×»; закрытие запоминается на устройстве (`aura.get-app-dismissed`, UI-предпочтение по нажатию — не трекинг, согласия не требует) | ✓ — только для **вошедших**; гостю из рекламы цель — `/#ask`, не стор |
| После регистрации (шаг входа) | — | ✗ — за входом сразу шторка оплаты (`AURAT-0226`); вставка туда рвёт воронку. Тот же человек увидит ссылку на `/booked` |

- Тексты выше — английский исходник, финальные слова — после «да»; «Google Play» не переводится.
- Иконка — новая `download` (линейная, в наборе `icons.ts`, стиль Aura). Официальный бейдж Google Play
  не используем: 24 картинки по языкам и правила бейджа; кнопка своя, слово «Google Play» в тексте.
- Компоненты — новая фича `features/get-app`: `GetAppCard` (booked, home), `GetAppRow` (me),
  `useGetApp(placement)` → `{ visible, href, dismiss? }`. Неймспейс `get-app`, 24 языка.

## 4. Клик в аналитику (решение 3)

- Других аналитик, кроме пикселя Meta, на вебе нет.
- Пиксель шлёт только то, на что дано согласие: слова `ads-v1` — «tells Meta when you visit, sign up and
  pay». Клик по Play туда не входит → для события в Meta нужна новая версия согласия (`ads-v2` в
  `@aura/contracts`, пины 24 языков, правка Privacy §12) — отдельная задача.
- **Рекомендация: в этой задаче клик в Meta не отправлять.** Установки с веба видны в Play Console по
  `referrer` (`utm_campaign` = место). Если позже нужно — `ads-v2` отдельной задачей.

## 5. Тесты (Vitest)

- `playStoreUrl`: id, `referrer` с `utm_source=web`, `utm_medium=web2app`, `utm_campaign=<место>`,
  корректно закодирован.
- `isAndroid`: Android Chrome UA / `userAgentData`, iPhone, Mac, Windows.
- По месту: на Android ссылка есть с нужным `href`, на iOS / десктопе — нет; Home — гостю нет,
  «×» скрывает и запоминает.
- i18n: 24 языка — компилятор и `i18n.test.ts`.

## 6. Не входит

- Чтение Install Referrer в приложении; диплинки; QR (если не выбран в решении 2); событие в Meta
  (если не выбрано в решении 3); ссылки в строках «Top up in the Aura app» (карта на проде включена,
  строка редкая — можно отдельно).

## Решения

1. Места: `/booked`, `/me`, Home (кому), после регистрации.
2. iOS / десктоп: не показывать / десктопу — QR.
3. Клик в Meta: нет (рекомендация) / да через `ads-v2` отдельной задачей.

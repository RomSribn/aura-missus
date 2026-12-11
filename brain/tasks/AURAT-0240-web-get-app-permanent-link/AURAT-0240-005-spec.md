# AURAT-0240-005 — Spec

Type: task (без нового feature-файла; строка скоупа `AURAF-0020`, рядом с `AURAF-0020-055`).
Status: **done 2026-12-11 (010) — approved 2026-12-11 (006): рейл под разделами; гостю — нет; тексты §3 как есть**.
Репо: `aura-web`. Сервер и контракты не меняются.

## Цель

В профиле `/me` всегда есть ссылка на приложение Aura в Google Play — без «×», как кнопка приложения в
футере сайта. Видна на Android и на компьютере, не на iPhone / iPad. Home и `/booked` — как в `AURAT-0239`.

## 1. Место на `/me` (решение 1)

**Рекомендация — блок в левом рейле, под разделами, над «Log out»:**

| Экран | Где | Вид |
|---|---|---|
| Компьютер (≥ 761px) | рейл 280px: карточка → разделы → **блок приложения** → «Log out» | компактная карточка: заголовок, одна-две строки, кнопка Google Play на всю ширину рейла (та же, что на Home / лендинге) |
| Телефон (≤ 760px) | после карточки строк-разделов, перед «Log out» | та же карточка, кнопка на всю ширину |

- Видно сразу, без клика, на любом разделе; на телефоне — без открытия шторки.
- Без «×». Иконка — `sparkle` (как Home), в рейле на узкой карточке иконку не показываем, чтобы осталось место
  тексту.
- **Высота рейла:** блок прибавляет ≈ 150px, на ноутбуке 768px рейл перестаёт помещаться — рейл остаётся
  sticky только на экранах выше ≈ 820px, ниже — листается вместе со страницей (сейчас прилипание на низких
  экранах и так прячет «Log out» у длинных языков).

Другие варианты: (б) строка «Android app» в списке разделов со своей панелью справа (на телефоне — шторка) —
спрятано за кликом; (в) строка-ссылка в разделе Help — ещё глубже.

## 2. Кому (платформа)

- Новая функция в `shared/lib/browser/platform.ts` рядом с `isAndroid`: **`canGetAndroidApp()`** — «Android
  или компьютер, но не iPhone / iPad / другой телефон»:
  - Android → да;
  - iPhone / iPod / iPad в UA → нет; `Macintosh` + `navigator.maxTouchPoints > 1` (iPadOS 13+) → нет;
  - `userAgentData.mobile === true` или `Mobi` в UA (прочие телефоны) → нет;
  - иначе (Windows, Mac, Linux, ChromeOS) → да.
- `APP_PLACEMENTS` получает поле `on`: `booked` / `home` — `'android'` (как сейчас), **`me` — `'android-or-desktop'`**;
  `useGetApp` выбирает проверку по нему. Ключ `me` → `utm_campaign=me`.
- `/me` — только вошедшим (гость видит `GuestGate`, его не трогаем — решение 2).

## 3. Текст (решение 3) — английский исходник, 24 языка, «Google Play» не переводится

- Заголовок (`me.title`): **«The Aura app for Android»**.
- На Android (`me.text`): **«Readings and chats on your Android device. Log in with the same number — your
  balance and chats are there.»**
- На компьютере (`me.textDesktop`): **«Google Play installs it on your Android phone or tablet from here. Log
  in with the same number — your balance and chats are there.»**
- Кнопка — та же «Get it on / Google Play».

## 4. Атрибуция

`referrer` = `utm_source=web&utm_medium=web2app&utm_campaign=me`. Оговорка: установка с компьютера —
удалённая, Play, скорее всего, не передаёт `referrer` в такие установки; в «Campaigns» Play Console видны
будут в основном установки с Android. Событие в Meta — нет (`0239-006`).

## 5. Тесты (Vitest)

- `canGetAndroidApp`: Android Chrome (hints и UA), Windows / Mac / Linux Chrome, Mac Safari, iPhone, iPad
  (старый UA и iPadOS-как-Mac с `maxTouchPoints`), прочий телефон (`Mobi`, `mobile: true`).
- `/me`: блок есть на Android и на компьютере, текст по устройству; нет на iPhone / iPad; `href` с
  `utm_campaign=me`; без «×».
- Home / `/booked` — по-прежнему только Android (тесты `0239` не меняются).
- i18n: компилятор (24 языка) и `i18n.test.ts`.

## 6. Не входит

Футер сайта, значок внизу главной (не выбраны); `GuestGate` (решение 2); показ Home / `/booked` на
компьютере; Meta-событие.

## Решения

1. Место на `/me`: рейл под разделами (рекомендация) / строка-раздел / в Help.
2. Гостю на `/me` (`GuestGate`): не показывать (рекомендация — гостю на Android есть Home) / показать под «Log in».
3. Текст: как в §3 / правки.

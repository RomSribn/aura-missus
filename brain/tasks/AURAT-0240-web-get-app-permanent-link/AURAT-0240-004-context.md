# AURAT-0240-004 — Context

Date: 2026-12-11

## Источники

- Брейн: `AURAT-0239` 005 (спека — там уже была предложена строка в `/me`), 006 (тогда `/me` не выбран),
  016 (текст «Android device»). Макет веба (`design_handoff_aura_web` README / NAVIGATION) про приложение и
  стор ничего не говорит — места на `/me` в макете нет, решаем сами.
- Код (develop `51838cf`) — основа:
  - `features/get-app`: `APP_PLACEMENTS` (`booked` / `home` → `icon`, `dismissible`), `playStoreUrl(place)`,
    `useGetApp(place)` → `{ visible: isAndroid && !dismissed, href, dismiss }`, `GetAppCard` (карточка
    раскладывается по своей ширине: `@container get-app` ≤ 600px — кнопка под текстом на всю ширину),
    `PlayBadge` (min-width 208px). Наружу отдаёт только `GetAppCard` и `getAppI18n`.
  - `shared/lib/browser/platform.ts`: только `isAndroid()` (client hints → UA). Тесты —
    `shared/lib/__tests__/platform.test.ts`.
  - `/me` (`pages/me`): десктоп — сетка `280px | 1fr`, слева **sticky**-рейл: `ProfileCard`, `SectionNav`
    (7 разделов), «Log out»; справа раздел. Телефон (≤ 760px): рейл — одна колонка: заголовок, карточка,
    список строк-разделов (каждая открывает шторку), «Log out» карточкой.
  - `/me` за `PrivateRoute`: гость видит `GuestGate` (без личных данных) — значит, постоянное место в `/me`
    видят только вошедшие. Гостю на Android остаётся карточка Home.

## Находки, важные для спеки

- **Высота рейла.** Рейл sticky (`top: nav + 24px`). Сейчас ≈ 110 (карточка) + 7 × 46 (разделы) + 50
  (выход) + отступы ≈ 530px. Блок приложения в 280px шириной (иконка, заголовок, 3–4 строки текста, кнопка
  на всю ширину) ≈ 190px → ≈ 720px, больше видимой высоты ноутбука 768px (≈ 680px под навигацией): низ рейла
  («Log out») уходит под край, пока не долистаешь. Нужно либо компактное место в рейле, либо sticky только на
  высоких экранах.
- **iPadOS** выдаёт себя за Mac (`Macintosh` в UA, без `iPad`) — отличается `navigator.maxTouchPoints > 1`.
  У Safari нет `userAgentData`. Десктоп Chromium даёт `userAgentData.mobile === false`.
- **Referrer с компьютера.** Ссылка с `referrer` открывает страницу Play в браузере; установка «на
  устройство» из веб-Play — удалённая, Install Referrer в таких установках, насколько известно, не
  передаётся (advisory — проверить нельзя без живой установки). `utm_campaign=me` на десктопе — на всякий
  случай, но рассчитывать на него в Play Console нельзя.

## Противоречий нет

Бриф манора совпадает с кодом; места Home и `/booked` не меняются.

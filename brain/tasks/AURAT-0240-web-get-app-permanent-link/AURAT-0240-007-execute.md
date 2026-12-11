# AURAT-0240-007 — Execute

Date: 2026-12-11
Ветка `feature/AURAT-0240-web-get-app-permanent-link` (slave-2, от develop `51838cf`). Не закоммичено — на ревью.

## Код (`aura-web`)

- `shared/lib/browser/platform.ts` — `canGetAndroidApp()`: Android → да; iPhone / iPod / iPad в UA и
  `Macintosh` + `maxTouchPoints > 1` (iPadOS) → нет; прочий телефон (`userAgentData.mobile`, иначе `Mobi` в UA)
  → нет; иначе (Windows / Mac / Linux / ChromeOS) → да. Экспорт из `@/shared`.
- `features/get-app/config/get-app.ts` — у `APP_PLACEMENTS` поле `on`: `booked` / `home` — `'android'`,
  новое место **`me`** — `icon: 'sparkle'`, `dismissible: false`, `on: 'android-or-desktop'`
  (`utm_campaign=me`).
- `features/get-app/model/use-get-app.ts` — видимость по `on` (`isAndroid` / `canGetAndroidApp`); `text` —
  ключ строки: на `/me` с компьютера `me.textDesktop`, иначе `<место>.text`. «×» Home на `/me` не влияет.
- `GetAppCard` — строка по `view.text`; CSS: в контейнере ≤ 320px (рейл 280px) иконка скрыта, место тексту.
- `pages/me/ui/me-page.tsx` — `<GetAppCard placement="me" />` в рейле между разделами и «Log out» (на
  телефоне — то же место в колонке). `me-page.module.css` — рейл sticky только `@media (min-height: 880px)`:
  с карточкой рейл ≈ 750px (длинные языки — больше), в спеке было ≈ 820 — поднял до 880 с запасом; ниже рейл
  листается со страницей.
- Строки `get-app` → `me.title` / `me.text` / `me.textDesktop` — en + 23 языка (утверждённый текст;
  «Google Play» не переводится; фраза входа — как в `booked.text` этих языков, без «уже»).

## Тесты

- `platform.test.ts` — `canGetAndroidApp`: Android (UA, Instagram), Mac Chrome / Safari, Windows, Linux →
  да; iPhone, старый iPad, KaiOS → нет; iPadOS-как-Mac (touch 5) → нет; Windows с тачем → да; client hints
  (`mobile`) первыми.
- `get-app-card.test.tsx` — `/me`: Android — заголовок, `me.text`, `href` с `utm_campaign%3Dme`, без «×»;
  компьютер — `me.textDesktop`; закрытая Home не прячет; iPhone и iPadOS-как-Mac — пусто. Тесты `0239`
  (Home / `/booked` — только Android, десктоп пусто) не менялись и зелёные.
- `npm run lint` (eslint + steiger) ✓, `npm run typecheck` ✓ (полнота 24 языков), `npm test` 149 / 2536 ✓,
  `npm run build` ✓, prettier ✓.

## Брейн

- `AURAF-0020-055` — строка дополнена: `/me` на Android и компьютере, `utm_campaign=me`, sticky от 880px.

## Открыто

- Визуальная проверка — манор после мёржа (dev, эмуляция Android / Mac / iPhone / iPad; ширины 390 / 761 /
  1280; низкий экран 768px — рейл не прилипает, «Log out» виден).
- Атрибуция с компьютера: удалённая установка из веб-Play, скорее всего, без `referrer` (`004`).

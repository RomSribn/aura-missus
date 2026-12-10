# AURAT-0239-007 — Execute

Date: 2026-12-10
Ветка `feature/AURAT-0239-web-to-app-google-play` (aura-web, от develop `5d04dd2`). Не закоммичено —
на ревью владельца в IDE.

## Сделано

- **Фича `features/get-app`** (новый слайс):
  - `config/get-app.ts` — `PLAY_STORE_APP_ID = 'cc.silvermind.aura'`, `APP_PLACEMENTS = ['booked', 'home']`,
    источник referrer (`utm_source=web`, `utm_medium=web2app`), ключ `aura.get-app-dismissed`;
  - `lib/play-store-url.ts` — `https://play.google.com/store/apps/details?id=cc.silvermind.aura&referrer=
    utm_source%3Dweb%26utm_medium%3Dweb2app%26utm_campaign%3D<место>`;
  - `model/use-get-app.ts` — видна только при `isAndroid()`; Home — «×», закрытие в `localStorage`
    (не сохранилось — закрыта до перезагрузки);
  - `ui/get-app-card.tsx` — карточка: иконка (booked — `bell`, home — `phone`), заголовок, текст, кнопка
    «Get it on Google Play» (`soft`, новая иконка `download`), `target=_blank rel="noopener noreferrer"`;
  - строки `get-app` — en + 23 языка (регистр — как в остальных слайсах языка; «Google Play» не
    переводится, кнопка — по устоявшимся формулировкам бейджа Google в каждом языке).
- **shared:** `isAndroid()` (`lib/browser/platform.ts`: client hints, иначе UA), экспорт
  `readStored` / `writeStored`, `ExternalButtonLink` (кнопка-ссылка на другой сайт, + `a.soft:hover`),
  иконка `download`.
- **Страницы:** `/booked` — карточка `booked` под «Go to session» / «Add to calendar»; Home — карточка
  `home` (с «×») после Daily-баннера, до топа советников — и гостю, и вошедшему.
- Неймспейс `get-app` — в `app/config/i18n.ts` и `vitest.setup.ts`.
- **Тесты:** `play-store-url` (id, referrer на каждое место, точное кодирование), `isAndroid` (Android
  Chrome, Instagram на Android, iPhone, Mac, Windows, client hints), `GetAppCard` (Android — ссылка;
  iPhone / десктоп — пусто; booked без «×»; Home «×» скрывает и помнит; закрытая Home не прячет booked).
- **Брейн:** `AURAF-0020-055` — строка web2app (UI ✓).

## Проверки (слот)

`npm run typecheck` ✓, `npm run lint` (eslint + steiger) ✓, `npm test` — 149 файлов / 2517 тестов ✓,
`npm run build` ✓.

## Не проверено (манор после мёржа)

- Вид карточки на телефоне 390 и десктопе (на десктопе — только через эмуляцию Android UA в DevTools).
- Реальный Android: Chrome и встроенные браузеры Instagram / Facebook открывают Play-приложение по ссылке.
- Play Console: установки с `utm_source=web` появляются с задержкой (отчёты Acquisition), не мгновенно.

## Открытое

- Номер строки `AURAF-0020-055` взят следующим по таблице — если aura-app-manor параллельно занял 055,
  переименовать при мёрже missus.

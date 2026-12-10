# AURAT-0239-016 — Fix: «на Android-устройстве» вместо «на телефоне» (Home)

Date: 2026-12-10
Задача была принята (`015`) и слот освобождён; правка — в той же задаче, ветка-продолжение
`feature/AURAT-0239-web-to-app-google-play-1` (slave-2, от develop `959b490` / missus `098ea32`).

## Источник

Манор (сессия «Ответ Apple на апелляцию (2)»), владелец: «давай исправим». На Android-планшете карточка Home
пишет «Readings and chats on your phone», а человек читает это с планшета.

## Правка

- `get-app` → `home.text`, en: «Readings and chats on your Android device, with a notification when a session
  starts. One account for the app and the web.»
- Остальные 23 языка — то же смысловое изменение, в регистре языка. «Устройство» — как у приложения
  (`aura-app` `features/app-language` `device`: de Gerät, fr appareil, es/it/pt dispositivo, pl urządzenie,
  nl apparaat, sv/da enhet, fi laite, et seade, hu eszköz, el συσκευή, bg/sk/cs устройство / zariadenie /
  zařízení, hr uređaj, sl naprava, lv ierīce, lt įrenginys, ro dispozitiv, ga gléas, mt apparat). В вебе слова
  «устройство» в строках ещё не было.
- Остальные строки `get-app` проверены: «phone» / «телефон» нет — в `booked.text` только «the same number»
  (номер для входа), заголовки — «… for Android».

## Проверки

`npm run typecheck` ✓ (полнота ключей 24 языков), `npm run lint` (eslint + steiger) ✓, `npm test` — 149 / 2518 ✓
(в т.ч. `app/config` i18n — 985 ✓). Изменены только 24 файла `get-app/config/locales/*.ts`, по строке.
Не закоммичено. Мёрж в develop — по «да» владельца в этой сессии.

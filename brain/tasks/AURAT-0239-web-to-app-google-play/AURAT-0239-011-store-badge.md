# AURAT-0239-011 — Кнопка Google Play как на лендинге

Date: 2026-12-10
Владелец: «я бы сделал карточку с кнопкой фирменной get on google play, у нас она есть на aura-app.cc».

## Что на лендинге

На aura-app.cc это не картинка-бейдж Google, а своя кнопка в стиле бейджа: тёмная (`#1b1916`), радиус 14px,
иконка телефона (контур + полоска), две строки — мелкая заглавная «GET IT ON» и «Google Play»
(Bricolage 600, 18px), мин. ширина 208px.

## Правка (поверх `010`)

- `features/get-app/ui/play-badge.tsx` + `.module.css` — та же кнопка на токенах веба: фон `--ink`, текст
  `--white` (белый на ink — по правилу цвета текста), радиус `--r-ctrl` (14px), тень `--shadow-lift`,
  hover — `color-mix` ink с белым, нажатие — `scale(0.97)`, `prefers-reduced-motion` — без движения.
  Ссылка — та же `playStoreUrl(place)` с `referrer`, новая вкладка. Имя ссылки — две строки подряд
  («Get it on Google Play»).
- «Google Play» — константа `PLAY_STORE_NAME` в config (название, не переводится). Верхняя строка — ключ
  `badge` вместо `cta`, во всех 24 языках — формулировками бейджей Google, которые читаются перед
  несклоняемым «Google Play» (fi «Saatavilla:», et «Saadaval:», hu «Szerezd meg:», …).
- Иконка `device` (контур телефона, как на лендинге) вместо `download`. У карточки Home иконка — `sparkle`
  (иначе два телефона рядом), у `/booked` — `bell`.
- Убрано то, что стало без потребителей: `ExternalButtonLink` и `a.soft:hover` в `shared/ui/button`
  (файлы — как на develop `5d04dd2`), иконка `download`.
- Спека `005` §3 говорила «официальный бейдж не используем» — решение владельца меняет это на кнопку
  лендинга (своя, не картинка Google).

## Проверки

`npm run typecheck` ✓, `npm run lint` (eslint + steiger) ✓, `npm test` — 149 файлов / 2518 тестов ✓,
`npm run build` ✓. Вид — в маноре на web-dev после мёржа (Android 390, 761 / 1024 / 1280; `/booked` на
десктопе — карточка 520px, тексту при кнопке 208px+ остаётся ~200px).

Не закоммичено. Мёрж в develop — по новому «да» владельца.

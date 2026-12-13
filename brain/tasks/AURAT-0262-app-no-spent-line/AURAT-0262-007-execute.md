# AURAT-0262-007 — Исполнение

Date: 2026-12-13. Ветка `feature/AURAT-0262-app-no-spent-line` (slave-3), всё в индексе, без коммита.

## Код (`src/`, 28 файлов)

- `screens/profile/ui/ProfileScreen.tsx` — плашка «Spent in the last 30 days» и стили `spent` / `spentLabel` /
  `spentAmount` удалены; у `styles.moon` остался `marginTop: 14`, `gap` ушёл.
- `screens/profile/model/use-profile.ts` — `moon = { loyalty, waning }`, `language` ушёл из зависимостей `useMemo`
  (нужен дальше только для баланса); комментарий: траты на сессии не показываются, только пополненное (`AURAT-0262`).
- `entities/moon/config/locales/*.ts` — `card.spent` удалён во всех 24; JSDoc namespace `en.ts` — «a session paid by
  card or through the store is a top-up too» (фраза из спеки, манор передал её вебу).
- `features/booking/model/use-booking-confirm.ts` — комментарий о перечитывании кошелька по спеке §3; поведение то же.
- Новый `screens/profile/ui/__tests__/ProfileMoon.test.tsx` — биллинг включён, кошелёк с Луной
  (`spent30dMinor` 4 120): карточка есть («Waxing Crescent», «… topped up in the last 30 days»), «Spent» и «$41.20» нет.
  Первый тест Луны на Профиле.

## Брейн

- `AURAF-0025`: `spent30dMinor` — клиенты не показывают; Термины — «spent» убран, оплата сессии картой / через стор —
  пополнение; Профиль — пункт зачёркнут со словами владельца; §Дизайн — строка-отступление от холста (экран 1) с
  `AURAT-0262` / `AURAT-0263`. Холст не правился, глоссарий не трогался (v5) — решения манора.

## Проверка в слоте

- В слоте стоял `@aura/contracts` 0.38.0 при `v0.41.0` в `package.json` (нет `LOYALTY_LEVEL_KEYS` → 13 наборов падали
  на импорте) — `npm ci`, стало 0.41.0. Правок в `package*.json` нет.
- `npm run lint` (`--max-warnings 0`) — чисто; `npx tsc --noEmit` — чисто; Prettier на изменённых — чисто.
- Jest целиком: 307 наборов, 3931 тест — зелёные (`--no-watchman`).
- Живая проверка — в маноре после мёржа: Профиль с Луной, под карточкой сразу меню. OTA — отдельно, в задаче нет.

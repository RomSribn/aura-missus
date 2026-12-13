# AURAT-0265-004 — код по спеке

2026-12-13 · slave-3 · `feature/AURAT-0265-app-moon-discount-advisors`. Код в рабочем дереве слота, **не закоммичен** — коммит по слову владельца.

## Что сделано

- `entities/campaign/lib/catalog-discount.ts` — `catalogDiscountOf(offerPct, campaign, moon)`: самая большая из кампании, Луны и оффера, ничья — первому в этом порядке (как `priceBlock` сервера). Новый вид `{ kind: 'moon'; pct; level }`, тип `CatalogMoon` (`level`, `pct` кошелька). `catalogDiscountLine` для Луны — null: фазу называет `entities/moon`.
- `useCatalogDiscount(offerPct, moon)` — мемо по числам Луны, не по объекту кошелька.
- `entities/moon/ui/MoonOffChip.tsx` — маленький золотой чип: фаза 14, «−5%» (`shared` `offer.pctOff`), голос `moon.offChipLabel` «5% off with your moon»; высота как у кораллового.
- `moon.offChipLabel` — 24 языка, переводы веба `offer.chipMoonLabel` как есть.
- Экран советников: `use-advisors` берёт `useWalletLoyalty()`, строки получают `discount`; в `AdvisorRow` правая колонка вынесена в `DiscountedRate` (ранний `return`, без вложенных тернарников), чип по виду — золотой или коралловый.
- Карточка советника: `StatsCard` — зачёркнутая цена Луны; чип на Book — `MoonOffChip`; голос Book — «Book a session, Name. Waxing Crescent −5%» (`lib/discount-line.ts`).
- Приглашение в чате: `useCatalogDiscount(userOfferPct, null)`; `SessionInviteCard` рисует строку оффера, только когда у неё есть слова (поведение не изменилось).

## Тесты

- `catalog-discount.test.ts` — порядок и ничьи с Луной, уровень 0.
- `AdvisorRow.test.tsx` — зачёркнутая ставка Луны, золотой чип с фазой и голосом, коралловый без изменений.
- `AdvisorsScreen.moon.test.tsx` — Луна 5% → $1.99 / $1.89 и золотой чип; оффер 50% больше Луны → оффер; уровень 0 → без скидки.
- `AdvisorProfileScreen.moon.test.tsx` — цена, золотой чип на Book, голос Book с фазой.

## Гейт

- prettier — только изменённые файлы;
- `npm run lint` (`--max-warnings 0`) — чисто;
- `npx tsc --noEmit` — чисто;
- `npx jest --no-watchman` — 312 сюитов, 3985 тестов, все прошли.

Выпуск: только `src/` → OTA (Android). Хранимые данные не трогаются.

Дальше: ревью манора (review-slave), затем владелец.

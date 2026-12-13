# AURAT-0252-005 — решения владельца и правки по ревью манора

Дата: 2026-12-13. Источник: сообщение манора («Ответ Apple на апелляцию (2)») после `review-slave` шага 004.

## Решения владельца (2026-12-13)

1. **Уведомление «осталось 2 минуты» (спека `AURAT-0249-004`, п. 004; п. 3 сверки) — не в 0252.** Отдельной
   задачей после неё: живой таймер в шторке Android и напоминание на iPhone. 0252 закрывается без него: канал
   `sessions`, цель тапа `session-ending` и `extendAt` в навигации не делались. Строки `push:channels.sessions` /
   `push:sessionEnding.*` тоже не добавлены — их пишет та задача.
2. **Кампания в строке-источнике баннера — как на вебе:** «Extension 3 −5% · Winter sale −20%». Новый ключ
   `paid-session:banner.campaign` = `'{{label}} −{{pct}}%'` (`@sensitive payment`), 23 перевода взяты у веба
   (`aura-web` slave-4, `extend-session`, тот же ключ) без изменений. Кампания без имени в строке не называется —
   остаётся зачёркнутая цена. `discountLineOf` в баннере больше не используется; шторка как была («20% OFF · Winter
   sale» в чипе).

## Правки по ревью

1. Правило 3: `hexToRgba(white, 0.75)` (подстрока «booked» и строка-источник) → токен `theme.onPlum.textSoft`
   (`rgba(255,255,255,0.75)`). Пара в `contrast.test.ts`: `textSoft` поверх `plum` и `plumDark` ≥ 4.5:1 — для этого
   в `test-support/contrast.ts` добавлен `over(rgba, ground)` (наложение полупрозрачного на непрозрачный фон).
2. `use-paid-session.ts`: локальный `nearEnd` → `offerWindowOpen` (возвращаемый `nearEnd` — другое условие, не тронут).
3. Тест: во время оплаты продления (`picker.submitting`) `offer` — null.
4. `theme.ts`: блок `onPlum` перенесён выше JSDoc Луны; описание переписано под оба токена.
5. `pricedBlockOf` = `find(выбранный) ?? shortestOf(blocks)`.
6. `PricedBlock` — один экспорт в `model/types.ts` (убраны локальные копии в lib и модели).
7. `baseDiscountOf`, `baseChipsOf`, `offerSourceOf` → `lib/extension-discount.ts` с тестами. `ExtensionOffer` теперь
   `{minutes, costLabel, regularMinor, sourceLabel}`: подпись источника собирает модель (в языке на экране,
   `useMemo` зависит от `language`), баннер только рисует.
8. Зачёркнутая цена в баннере: `Math.round(13.5 × theme.offer.strikeScale)` = 11 (константы `OFFER_PRICE_SIZE` /
   `STRUCK_SIZE`), как в `PriceTag`; тест на размер.

Свои переводы общих строк (`extensionStep`, `ladderTitle` и др.) не менялись — веб берёт их у приложения.

## Тесты (новые / изменённые)

- `lib/__tests__/extension-discount.test.ts`: база от сервера, «только лестница» ≠ старый кредит, чипы шторки;
  источник: лестница + Луна, лестница + кампания, по одному, кампания без имени не называется, пусто → null.
- Хук: `offer.sourceLabel` для Луны; кампания по имени «Extension 3 −5% · Winter sale −20%»; во время оплаты — null;
  простая цена — `sourceLabel: null`.
- Баннер: фикстуры на `sourceLabel`; размер зачёркнутой цены.
- `translations.test.ts`: `banner.campaign` в `SAME_AS_ENGLISH` для bg el et ga hu it lv mt nl pl pt (процент
  пишется как в английском — как `moon:chip`).

## Гейт (в слоте)

`npx tsc --noEmit` — чисто; `npm run lint` (`--max-warnings 0`) — чисто; `jest --no-watchman` — **310 наборов,
3965 тестов, зелёные**; prettier — только изменённые файлы, `--check` чисто; `translate.mjs check` — 0 запрещённых
форм. Всё в индексе slave-1 (46 файлов), не закоммичено.

## Осталось

- Проверка манора на эмуляторе (bff-dev): строка баннера в последние 2 минуты (Луна и кампания), «Extend» → шторка
  с чипами и лентой, ×2 / псевдоязык, `extensionLadderPct = null` — как раньше.
- Коммит и мёрж — по слову владельца через манора.

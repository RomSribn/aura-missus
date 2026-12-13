# AURAT-0257-007 — Execute

Date: 2026-12-13. Не закоммичено — на ревью манору. Тег, push контрактов и перепин BFF — по отдельному «да» владельца.

## BFF (`slave-1/master`, ветка `feature/AURAT-0257-session-price-ceiling`)

- `sessions.repository.ts`: `requireWithinShownPrice(expectedCostMinor, costMinor)` — `PriceChangedError`, только если
  `costMinor > expectedCostMinor`; doc `PriceChangedError` и обоих полей `expectedCostMinor`; текст ошибки «went up».
- `prisma-sessions.repository.ts`: `book` и `extendLocked` зовут `requireWithinShownPrice` на том же месте, где было
  сравнение (после повтора и календаря, до баланса и списания).
- `sessions.service.ts`: сообщение 409 — «The price has gone up since it was shown — read it again» (код тот же);
  комментарий у `getExtensionPricing`.
- `sessions.controller.ts` (описания 409 брони и продления), `src/contracts/openapi.ts` (оба `expectedCostMinor`),
  `README.md` (pricing и extend) — «выше — 409; ниже — списывается как есть, ответ говорит сколько».
- Тесты `prisma-sessions.repository.spec.ts` (+5): бронь по меньшей цене (леджер, кошелёк, сессия, `balanceMinor`);
  меньшая цена без денег и на неё → `InsufficientFundsError`, не 409; сценарий dev — настоящий `priceBlock`, котировка
  уровня 6, под замком 7, баланс = котировка → бронь проходит, `LOYALTY`/7, остаток = разница; продление по меньшей
  цене; сценарий продления — `priceExtension` 6 → 7 с лестницей. Тесты «выше» переименованы («went up»), «та же» — как были.
- `sessions.service.spec.ts` (+2): бронь и продление по меньшей цене — ответ из транзакции, не из запроса; бронь берёт
  уровень, прочитанный сейчас (7), и передаёт котировку как потолок.
- Мутационная проверка: с прежним `!==` новые 5 тестов репозитория падают.
- `tsc` чисто; eslint и prettier на изменённых `.ts` чисто (README не по prettier и на develop); весь jest — 237 / 3618 зелёные.
- Схема БД, миграции, цены, Луна, пин контрактов (`#v0.41.0`) — без изменений.

## Контракты (`aura-contracts`, ветка `feature/v0.42.0-price-ceiling-docs` от main `b6f01ae`)

- `src/session.ts`: JSDoc `BookSessionRequest.expectedCostMinor`, `ExtendSessionRequest.expectedCostMinor`,
  `SESSION_PRICE_CHANGED` — потолок; после успеха показывать ответ, не котировку. Схемы не тронуты.
- `README.md`: абзац `v0.42.0` (Documentation only, клиенты `v0.41.0` работают как есть); строка про
  `expectedCostMinor` у скидок.
- `package.json` → `0.42.0`. `typecheck` + `build` чисто. (`session.ts` не по prettier и на main — не трогал.)

## Дальше

Ревью манора → по «да» владельца: `main` + тег `v0.42.0`, push; перепин BFF `#v0.42.0`, `npm ci`, `tsc`, jest →
коммит → мёрж в develop по «да» владельца.

# AURAT-0272-009 — Правки ревью, пин контрактов, коммит

Date: 2026-12-14.

## Слова владельца (AskUserQuestion манора), дословно

- «Поправить до мёржа (Recommended)». Вопрос: «Ревью BFF для гостевой карты дня (AURAT-0272) нашло две мелочи:
  регулярки из контрактов скопированы в проверку токена и два ре-экспорта схем без потребителей. Передать их слоту?»
- «Все три шага до dev (Recommended)». Вариант: «Манор публикует контракты. Слот поднимает пин, прогоняет npm ci и
  тесты и коммитит. Манор вливает в develop, задаёт случайный ключ на bff-dev и проверяет: без ключа 404, гость →
  закрепление → та же карта в /daily, своя карта побеждает, 31-й запрос → 429.»

## Правки по ревью манора (review-backend)

1. `daily-claim.ts`: свои регулярки `CARD_ID` / `LOCAL_DATE` убраны. Поля `claim` проверяются схемами контракта
   `tarotCardIdSchema` / `localDateSchema` (ре-экспорт `TarotCardId` / `LocalDate` в `src/contracts/tarot.ts`). Форма
   поля больше не может молча разойтись с контрактом (func-dry, правило 7).
2. `src/contracts/tarot.ts`:
   - `dailyCardClaimSchema` убран (правило 8);
   - `guestDailyCardResponseSchema` теперь используется: `tarot.smoke.spec.ts` сверяет ответ гостевой карты с
     контрактом через `parse`.

## Контракты и пин

- Манор опубликовал `v0.44.0`: коммит `8b2c63c`, merge в main `8cf4003`, тег на origin.
- В BFF выполнен `npm install @aura/contracts@github:RomSribn/aura-contracts#v0.44.0`. Пин в `package.json` теперь
  `#v0.44.0`, lock — `8cf4003…`.
- `rm -rf node_modules && npm ci` с нуля, без подложенного `dist` — чисто.

## Прогоны

`npm test` — 239 наборов, 3696 тестов, зелёные. `lint`, `typecheck`, `build` — зелёные.

## Коммиты

- Код: `aura-bff` `feature/AURAT-0272-bff-guest-daily-card` — `dacd286`.
- Брейн: этот коммит, шаги 001–009.

Дальше: манор вливает в develop, задаёт ключ на bff-dev и проверяет. Прод — по слову владельца.

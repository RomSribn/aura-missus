# AURAT-0248-001 — Initial: BFF и контракты — лунные уровни (AURAF-0025)

Date: 2026-12-11
Заведена манором `aura-app-manor` (`manor-1d`) для `aura-bff-manor`. Репозитории — `aura-bff`, `aura-contracts`.

## Слова владельца

Одобрение спеки (передано исполнителем `AURAT-0245`, шаг `016`): «1 - давай к верху. 2 - 350. 3 - да, оставляй».

## Что сделать

Шаг 1 из «Порядка слотов» фичи `brain/features/AURAF-0025-regular-client-tiers/AURAF-0025-regular-client-tiers.md`
(статус `approved`) — всё, что в ней помечено как `aura-contracts` и `aura-bff`:

- контракты (следующий minor после `v0.39.0`): `'loyalty'` в `SESSION_DISCOUNT_KINDS`, `loyaltyLevel`,
  `WalletResponse.loyalty` (`stepDowns`, `remindersAllowed`, `reachedAt`, …), `WalletChangedPushData`;
- BFF: уровень — чистая функция от журнала (возвраты и диспуты — на момент пополнения), `discountKind` на сессии
  и `firstSessionOfferUsed` по нему во всех трёх местах, `priceBlock` с уровнем, `extend` через `priceBlock` с
  необязательным `expectedCostMinor`, тихий `wallet.changed` (отказ от предложений `AURAT-0243`, оплата вне
  приложения; только Android), метка фазы в деске, фаза в «Ценных клиентах»;
- **промпт для Claude Design: Terms (условия программы) и Privacy (§03, §10)** — как `AURAT-0244-009`;
- **проверка правила Google Play** о программах лояльности по живому тексту политики.

## Ограничения

- Прод-релиз BFF — только после публикации Terms и Privacy и закрытой проверки Play.
- Лестница: −2 / 3 / 5 / 7 / 10 / 14 / 19 / 25% от $20 / 40 / 60 / 90 / 130 / 180 / 250 / 350 за 30 дней —
  константы политики в коде, не env.
- Спека и код — на ревью манору; мёрж — по «да» владельца.

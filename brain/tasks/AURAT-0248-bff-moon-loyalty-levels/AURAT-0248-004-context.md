# AURAT-0248-004 — Context

Date: 2026-12-11

## Источники

- `AURAF-0025` (approved), `AURAT-0245` `012`–`016`; бриф `001`.
- Уточнение спеки от исполнителя `AURAT-0245` (сообщение сессии, 2026-12-11; правка застейджена в missus, придёт
  коммитом манора): **`stepDownAt` / `stepDowns` — прогноз «если новых оплат не будет»**, заданы всегда при уровне
  > 0, в том числе пока сумма за 30 дней ещё держит уровень; `null` / `[]` — только на уровне 0. `ordinal` — номер
  понижения в текущем или будущем убывании; первый элемент `stepDowns` = `stepDownAt`. Пример: $60 1.12, сегодня
  11.12 → `stepDownAt` 7.01, `stepDowns` [{7.01, 5→3, 1}, {14.01, 3→2, 2}, {21.01, 2→0, 3}].
- Код: `aura-bff` develop `c7a913e`, `aura-contracts` main `aff6aad` (`v0.39.0`), приложение (только чтение) —
  `aura-app` манора.

## Код — что есть (ground truth)

- **Скидка блока** — `sessions/session-discount.ts` `priceBlock(subtotal, { offerAvailable, campaign })`: большее
  из оффера (50%) и кампании, ничья — кампании. Цена — `getPricing`; бронь — два варианта цены (`offerAvailable` /
  `offerUsed`), выбор под блокировками в `prisma-sessions.repository.book`; `expectedCostMinor` уже есть у брони.
- **Продление** — `extendLocked`: `costMinor = minutes × priceMinorPerMinute`, **без всякой скидки** (кампания на
  экране продления есть, в списании нет — расхождение из спеки подтверждено). `ExtendSessionRequest` без
  `expectedCostMinor`. Экран продления в приложении берёт цену из того же `GET …/sessions/pricing`
  (`use-paid-session.ts`), то есть с оффером, если он ещё не взят.
- **Признак оффера выводится, а не хранится** — `creditMinor > 0 && discountCampaignId === null` — в **пяти**
  местах, а не трёх: `first-session-offer.query.ts` (бронь, цена, кошелёк, удаление аккаунта → `erased_phones`)
  и ещё два вывода для деска: `prisma-sessions.repository.ts:160` (`firstSessionCredit`) и
  `agent-desk.service.ts:245` (`trial`). Все переводятся на `discountKind`.
- **Журнал** — `LedgerEntryType`: `TOPUP`, `SESSION_CHARGE`, `SESSION_REFUND`, `STORE_REFUND`,
  `STORE_REFUND_REVERSAL`, `PROMO_CREDIT`, `CARD_REFUND`, `CARD_REFUND_FAILED`, `CARD_DISPUTE`,
  `CARD_DISPUTE_REVERSAL`. Индекс по `walletId` — только префикс уникального `(walletId, idempotencyKey)`.
- **Связь возврата с пополнением** — `play_purchases` (`ledgerEntryId` / `refundEntryId`), `apple_purchases`
  (`ledgerEntryId` / `refundEntryId` / `refundReversalEntryId`), `stripe_refunds` (`ledgerEntryId` /
  `failedEntryId` → `topUpId` → `stripe_top_ups.ledgerEntryId`), `stripe_disputes` (`withdrawnEntryId` /
  `reinstatedEntryId` → `topUpId`). Всё есть, схема не меняется.
- **Отказ от предложений** — `offer_push_objections`, записывает и снимает оператор в бэк-офисе
  (`POST …/users/:userId/objection[/withdraw]` → `UserPushService`).
- **FCM** — `FcmSender.sendNewMessagePing` (data-only, ретраи через `fcm-fanout`) и `sendAnnouncement`
  (AURAT-0243). Тихого пинга кошелька нет.
- **«Ценные клиенты»** — `prisma-clients.repository.valuable` (raw SQL, топ-50).
- **Пол цены** (`session-price-floor`) — от оффера 50% и кампаний; уровень (≤ 25%) его не опускает.
- Оффер — 50%: всегда больше уровня, поэтому сессия с оффером уровня не получает (кроме кампании ≥ 50%).

## Правило Google Play (проверено 2026-12-11 по живым страницам; подробно — в шаге исполнения)

- Payments policy (`answer/9858738`) — отдельного правила о программах лояльности нет.
- «Understanding Google Play's Payments policy» (`answer/10281818`): «Earned or awarded points can be issued in-app
  without using Google Play's billing system» — нельзя только **продавать** баллы мимо Play. Уровень не продаётся.
- Ограничение — §4: приложение не может вести к оплате мимо Play («in-app promotions … calls to action»). Значит,
  ни в профиле, ни в напоминании, ни в поздравлении — ни слова о вебе или карте, «ещё $N» без указания, где платить.
  Пополнения на вебе в сумму входят — это не призыв, пока приложение о них молчит.
- §6: цена в приложении совпадает с ценой в Play — уровень меняет цену сессии из кошелька, не цену пакета в Play.

## Противоречий нет; найдено сверх спеки

1. Оффер выводится в 5 местах, не в 3 (два — для деска).
2. Экран продления показывает цену `GET pricing` — с оффером, если тот не взят (бывает, когда бронь выиграла
   кампания ≥ 50%). Нужна цена продления без оффера (предложение в спеке).
3. Уровень меняют не только оплаты на вебе: возвраты и диспуты всех рельсов приходят без приложения и тоже
   переставляют напоминания (предложение в спеке).

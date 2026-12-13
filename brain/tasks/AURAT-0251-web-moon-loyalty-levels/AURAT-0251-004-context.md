# AURAT-0251-004 — Context

Date: 2026-12-13

## Источники

- Фича `AURAF-0025` (approved), бриф `001`, спека BFF `AURAT-0248-005` (§3–5, §8), трейл 009–017; спека лестницы
  `AURAT-0249-004` (граница с `AURAT-0253`); бриф приложения `AURAT-0250-001`.
- Контракты: diff `v0.37.0..v0.40.0` (`loyalty.ts`, `session.ts`, `wallet.ts`; 0.38–0.39 — пуш и заголовок
  платформы, вебу не нужны). Аддитивно.
- BFF develop `c6acfaa`: `loyalty-policy.ts` (лестница — только в BFF), `session-discount.ts` (`discountKind`
  сессии наружу не отдаётся).
- Холст `5z9ix1UWAYyQv8XjQCKiJb`: `Main` (профиль), `Book`, `LevelUp`, `AfterOffer`, `Extend`, `Ladder`, `Waning`.
- Код веба (develop `299c3c8`): `entities/wallet`, `entities/session/lib/{offer,saving,sessions}.ts`,
  `entities/season/lib/price-discount.ts`, `shared/ui/{price-tag,off-chip}`, `features/book-session`,
  `features/extend-session`, `widgets/{book-sheet,extend-sheet,session-detail}`, `pages/me`, `tokens.css`.

## Находки

1. **Продление на вебе считается локально**: `toExtendBlocks` = `minutes × session.priceMinorPerMinute`, без
   скидки. BFF `c6acfaa` уже списывает со скидкой уровня/кампании (+ лестница на bff-dev) — экран показывает
   больше, чем спишется. `GET /v1/sessions/:id/extension-pricing` есть только в BFF develop; прод BFF старше →
   нужен откат на нынешний расчёт при 404.
2. **Скидка уровня в ценах брони** приходит как `discount.kind = 'loyalty'` + `loyaltyLevel`. Сейчас
   `campaignDiscountFromPricing` примет её за кампанию без имени («−5%» без Луны).
3. **Каталог** (плитки, строки, профиль советника, рейл, `/match`) показывает превью `max(оффер, кампания)` из
   кошелька и `app-config` (`priceDiscount`). Уровня там нет — цена в карточке будет выше, чем в брони.
4. **Пробел контракта A — лестница Луны.** В проводе только текущий уровень и `next`; пороги и проценты всех 8
   фаз — только в BFF (`loyalty-policy.ts`), а doc контрактов прямо запрещает клиенту свою копию. Экрану 6
   «Как растёт Луна» (8 фаз, «from $60 in 30 days», −5%) брать их неоткуда. Касается и приложения (`0250`).
5. **Пробел контракта B — вид скидки сессии.** `Session` не говорит, чья скидка: веб считает любую разницу
   цены оффером (`sessionSavingMinor`, «Welcome offer saved», «your welcome offer comes back too», отмена →
   «offer restored»). С Луной это станет неправдой у большинства платящих. И строке «после оффер-сессии»
   нужно знать, что сессия была оффером (−50%). BFF хранит `discountKind`, но наружу не отдаёт.
6. Токенов `gold-light` / `gold-ink` на вебе нет (в приложении — `#F4E7D1` / `#7A5A1E`, `AURAT-0247`).
   Контраст `#7A5A1E` на `#F4E7D1` ≈ 5,2:1 — проходит; тест контраста веба надо дополнить.
7. Глоссария-копии на вебе нет; у приложения `glossary.json` v4 без терминов Луны — их заводит `0250`.
8. В профиле `/me` баланс и билет оффера — в разделе Account (`.money`); карточка Луны встаёт туда же.
9. Завершённая сессия на вебе — `widgets/session-detail` (Review / Book again); чат-карточки «Session ended»,
   как в приложении, у веба нет — строка «после оффер-сессии» встаёт в деталь сессии.
10. Вариант «день запуска» поздравления клиент отличить не может (даты запуска в проводе нет); текст варианта
    «just reached» в холсте верен и в день запуска.

## Дальше

005 — спека с решениями для владельца (пробелы A и B).

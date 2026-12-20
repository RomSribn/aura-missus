# AURAT-0313-004 — Контекст

Дата: 2026-12-20. Прочитано: develop приложения `bddf29a`, BFF `81f7a7c`, веб `321d62e`, контракты `v0.54.0`, живая
Privacy Policy от 20.12.2026.

## Где в приложении начинается покупка

Запрос к стору один — `storeRail.buy` (`features/store-topup/model/store-rail.ts`). К нему ведут:

| Место | Код | Что покупают |
|---|---|---|
| Review (бронь и «Now») | `screens/booking/model/use-book-review.ts` | сессия |
| Быстрая бронь в чате | `screens/chat-thread/model/use-quick-book.ts` | сессия |
| Шторка Extend в чате | `screens/chat-thread/model/use-extend-checkout.ts` | минуты платной сессии или пробы |
| Top Up | Profile; Review; чат — из быстрой брони и из Extend | баланс |

- Продление пробы — та же шторка Extend: саму пробу приложение не бронирует, она начинается на вебе.
- Полосы с открытой оплатой, как на вебе, нет. Выход из чата оплату не бросает.

## Что знаем об отмене

- `storeRail.buy` уже различает `credited`, `cancelled`, `failed`, `pending`. `cancelled` — код `UserCancelled`: общий
  для Google Play и App Store. На экране отмена сейчас ничего не показывает, и нигде не записывается.
- Сервер о брошенной покупке не знает: строка в `play_purchases` / `apple_purchases` появляется только после оплаты.
  Поэтому сколько людей бросает оплату в приложении, неизвестно.

## Хранение на телефоне

`AsyncStorage` в приложении нет. Мелкие отметки лежат JSON-файлами в Documents (`aura-language.json`,
`aura-moon-seen.json`).

## Остальное

- Платформу сервер уже знает из заголовка `X-Aura-Platform` (`AURAT-0241`, `0242`).
- Экран «Почему не оплатили» читает только `stripe_top_ups` и закрыт флагом карт.
- iOS: в суточном замере прода 12.12 запросов с iOS не было (`active-work.md`). По воздуху iOS не обновляется.
- `translate.mjs scan --web` сейчас падает: в вебе появился `service-worker/config/locales/index.ts` без `name`.

# AURAT-0243-005 — Context

Date: 2026-12-11. Код — `aura-bff` develop `a6f26f0`; приложение — `aura-app-manor` manor master (только чтение).

## Бэк-офис (`modules/backoffice`)

- Серверный HTML без скриптов; `SameOriginGuard` + `BackofficeSessionGuard`, `@CurrentOperator()`. Страницы —
  контроллер → `BackofficePagesService` (chrome + данные) → view. Образец отчёта — «Регистрации» (`AURAT-0241`):
  `SignupsRepository` (агрегат `$queryRaw` в самом модуле бэк-офиса), удалённые аккаунты исключаются по
  `account_erasures`.
- Двухшаговые действия «проверить → отправить» с ключом формы (идемпотентность): промокоды (`creationKey`),
  возврат на карту (`formKey`).
- **Ролей нет.** `backoffice_operators` — `id`, `login`, `passwordHash`. Операторов заводит только CLI
  `npm run backoffice:operator -- add|reset|remove|list`. Сессия перечитывает оператора на каждом запросе
  (`authenticate`) — новое право подхватится сразу.
- Сейчас **каждый** оператор уже видит телефон и e-mail на «Промокодах» (`promo-codes.view.ts:654`) и ищет по
  телефону на «Пополнениях картой» (GET `?q=` — номер попадает в URL, а URL пишется в лог запросов целиком —
  `http-logger.options.ts` вырезает только токен устройства). Для новых страниц поиск — POST.
- Журнал действий оператора — образцы: `campaign_events` (id + снимок логина, без FK, append-only),
  `promo_batches.createdBy*`, `stripe_refunds.operatorId`.

## Пуши

- BFF шлёт только data-only пинг `message.new` (`FcmSender`, контракт `MessagePushData`) — «текст сообщения не
  идёт через FCM». Разбор ошибок FCM (`fcm-errors.ts`: stale / config / transient), удаление мёртвых токенов,
  логи — код, платформа, число; токенов нет.
- `device_tokens`: `userId`, `token` (unique), `platform`, `updatedAt` — приложение перерегистрирует токен при
  выходе на передний план раз в 12 ч (upsert → `updatedAt`), т.е. `updatedAt` ≈ «видели».
- Приложение уже рисует пуши с `notification` (канал `announcements`, и на переднем плане —
  `announcement-notification.ts`) и разбирает `data`: `action` = `rate` / `daily-card` / `promo` (+`code`), иначе
  `advisorId` → тред. Ключи — константы приложения (`features/push/config/constants.ts`), **в `@aura/contracts`
  их нет** (там только `MessagePushData`).
- **Согласие на промо-пуши.** Решение владельца `AURAT-0139-009` §4b: промо-пуши — только за отдельным
  согласием `pushOffersOptIn` (по умолчанию выкл.); `marketingOptIn` — согласие на e-mail, его не трогаем.
  `AURAT-0140` (это согласие) **не запущена** — в базе его нет.

## «Ценные клиенты» — откуда данные

- Деньги: `ledger_entries` (знаковые суммы). Реальные: `TOPUP` + `STORE_REFUND` / `STORE_REFUND_REVERSAL` /
  `CARD_REFUND` / `CARD_REFUND_FAILED` / `CARD_DISPUTE` / `CARD_DISPUTE_REVERSAL` (возвраты уже отрицательные).
  Промо: `PROMO_CREDIT`. Баланс — `wallets.balanceMinor`.
- Сессии: `sessions` через `conversations.userId`; стартовавшие — `startedAt` не null.
- Любимый советник: `messages` по `conversationId` → `conversations.advisorId` → `advisors.name`.
- Вернулся после удаления: `erased_phone_returns.userId` (`AURAT-0244`, прод). Удаление аккаунта чистит эту
  таблицу, устройства, сообщения (`removePersonalRows`) — новый журнал пушей туда же.
- Язык человека: только `users.chatLanguage` (язык приложения не хранится).

## Противоречия / вопросы

1. Бриф: «маркетинговые — только при `marketingOptIn`» ↔ решение `AURAT-0139-009`: `marketingOptIn` — e-mail, для
   пушей нужен `pushOffersOptIn` (`AURAT-0140`, не сделан). → вопрос владельцу в спеке.
2. Бриф: «длина как у кампаний» — у кампаний нет пушей (их тексты — внутри приложения, лимиты свои). → лимиты по
   видимой длине уведомления, в спеке.
3. Существующие страницы показывают телефон всем операторам — новое право не закрывает старые страницы (в
   «Не входит», отдельным решением).

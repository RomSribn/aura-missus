# AURAT-0244-004 — Context

Date: 2026-12-11. Источник — код `aura-bff` develop `52d0eca` (ground truth).

## Скидка первой сессии
- Предикат `firstSessionOfferUsed(userId)` (`sessions/first-session-offer.query.ts`) — фильтр сессий через
  `conversation.userId`. Три места: `PrismaSessionsRepository.hasUsedFirstSessionOffer` (цена в
  `SessionsService.getPricing`), `book` (под блокировками, решает цену), `PrismaWalletsRepository.
  hasUsedFirstSessionOffer` (`WalletService.getBalance` → `firstSessionOffer.active`).
- При удалении сессии остаются, но `conversationId = null` (`removePersonalRows`) — после удаления даже
  `userId` надгробия по сессиям уже не связать. Значит, «использовал ли удалённый аккаунт скидку» нужно
  посчитать **до** отвязки, внутри транзакции удаления.

## Удаление
- `PrismaAccountErasureRepository.erase` — одна транзакция: блок users + wallet, проверка живых сессий,
  `removePersonalRows`, `CLEARED_PROFILE` (`phoneE164 = null`), запись `account_erasures`.
- Вызовы `erase`: `AccountDeletionService.erase` (приложение, оператор, повтор из журнала после
  восстановления бэкапа — `AURAT-0073`) и `AccountErasureService.eraseIfRecreated`. Во всех есть
  `UserRecord` с `phoneE164`.
- Повтор из журнала после восстановления снова зовёт `erase` по восстановленной строке с номером → отпечаток
  будет записан заново сам собой.

## Промокоды
- Правило «один код из пачки на аккаунт» — `@@unique([batchId, walletId])` в `promo_redemptions`; отказ
  `promo_code_campaign_used`. Кошелёк удалённого остаётся на надгробии, новый аккаунт = новый кошелёк →
  публичный код снова проходит.
- Других «первых» бонусов (welcome, первое пополнение) в коде нет.

## Регистрация
- `UsersService.ensureUser` → `upsertByFirebaseUid` на каждом запросе; создание от обновления не отличить,
  и этот файл сейчас правит slave-2 (`AURAT-0241`). Поэтому проверка — не флагом при создании, а поиском по
  отпечатку номера в точках, где выдаётся бонус.

## Env / секреты
- `env.schema.ts`: «всё задеплоенное = `NODE_ENV=production`» (bff-dev и прод); образцы обязательных в
  деплое переменных — `ERASURE_JOURNAL_*`, Stripe.

## Privacy Policy
- Ни в `aura-bff`, ни в `aura-web` текста нет. `aura-web` только ссылается: `LEGAL_URLS.privacy =
  https://aura-app.cc/privacy/` (`src/shared/config/legal.ts`).
- Страницы `aura-app.cc` (`/privacy/`, `/delete-account/`) — Netlify, личная учётка владельца, без
  репозитория; правка — промпт в Claude Design, публикует владелец, манор снимает и сверяет
  (`AURAT-0040-010`, `AURAT-0202-005`, `AURAT-0209-027`). Основа для правки — последний снимок
  (`AURAT-0209-022` + `026` / `027`).
- Затрагиваются: Privacy §02 (что собираем), §03 (цель и основание — законный интерес), §07 (сроки:
  сейчас «Account and profile … erased»), и «Kept» на `/delete-account/`.

## Бэк-офис
- Отчёт об удалениях — `ErasureReportService.summary` → `backoffice/views/deletions.view.ts`; туда ложится
  счётчик совпадений.

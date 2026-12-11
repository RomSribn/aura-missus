# AURAT-0244-008 — Execute

Date: 2026-12-11 · slave-3, `feature/AURAT-0244-bff-offer-reuse-after-deletion` (от develop `52d0eca`).
Не закоммичено — в индексе, ждёт ревью манора (review-backend) и владельца.

## Что сделано (по спеке `006`)

- **Миграция `20261211130000_erased_phones`** — две таблицы, `users` не трогает. SQL сверен с
  `prisma migrate diff` (совпадает один в один).
  - `erased_phones` (PK `keyVersion, digest`; `erasedAt`, `offerUsed`, `promoBatchIds text[]`; индекс `erasedAt`);
  - `erased_phone_returns` (PK `userId`, `firstMatchedAt`).
- **Модуль `src/modules/erased-phones/`**:
  - `PhoneFingerprints` (HMAC-SHA256, ключ — в замыкании, не поле);
  - `recordErasedPhone` (запрос в транзакции удаления: вставка/слияние или только продление срока);
  - `ErasedPhonesService`:
    - `priorUse` — только чтение;
    - `recall` / `offerInherited` — чтение + отметка «вернулся», один раз, после `exists`;
    - `prune`, `status`;
    - `error` при старте без ключа на `NODE_ENV=production`;
  - репозиторий; политика: 365 дней.
- **env**: `ERASED_PHONE_HMAC_KEY` (≥ 32, необязателен), `ERASED_PHONE_HMAC_KEY_VERSION` (по умолчанию 1);
  `.env.example` описан.
- **Удаление**:
  - `erase` получает `phoneFingerprint` от сервиса (`AccountDeletionService`, `eraseIfRecreated`);
  - в транзакции **до** `removePersonalRows` считает `firstSessionOfferUsed` и пачки погашений кошелька и
    пишет отпечаток;
  - `removePersonalRows` удаляет `erased_phone_returns` аккаунта;
  - уборка — в конце `AccountErasureService.sweep` (раз в 10 мин), её сбой не считается сбоем удалений.
- **Точки выдачи**:
  - `getPricing` и `getBalance` — свой предикат первым, затем `offerInherited`;
  - `book` — `offerInherited` вычисляется до транзакции и передаётся, решение `used === 0 && !offerInherited`
    под блокировками;
  - промокод — `recall` → `withheldBatchIds` → `campaign_used` после проверок самого кода (нет / выключен /
    истёк), до блокировки кошелька и начисления.
- **Бэк-офис**, «Удалённые аккаунты»: строка «Защита от повторной скидки: включена · ключ vN / выключена (нет
  ключа)», «вернулись тем же номером — всего / за 30 дней», «отпечатков номеров хранится».

## Отступления от спеки

- `erased_phone_returns` **без FK** на `users` и без связи в модели `User`. Строка пользователя не удаляется
  никогда (надгробие), FK ничего бы не защищал, а связь потребовала бы правки модели `User`, которую сейчас
  меняет `AURAT-0241`. Конфликта в `schema.prisma` с 0241 теперь не будет.
- Уборка не отдельным типом задания, а хвостом существующего `sweep` той же очереди: меньше кода, то же
  расписание.

## Проверка в слоте

- `npm run lint`, `npm run typecheck`, `npm run build` — чисто.
- `jest` — 218 наборов, 3381 тест, все зелёные. Новые и обновлённые тесты:
  - отпечаток — известный ответ `openssl`; ключ не виден в `inspect` / `JSON`;
  - SQL вставки, слияния и продления;
  - сервис: CQS, одна отметка, `error` при старте без значений;
  - env;
  - порядок в транзакции удаления (подсчёт до отвязки сессий);
  - цена, кошелёк, бронь, промокод;
  - бэк-офис: оба состояния.
- `npm ci` в слоте — `@aura/contracts` в node_modules был старый (0.31.0 при `v0.37.0` в lock).

## Открыто

- Живьём (манор, bff-dev, после мёржа и ключа в Coolify):
  1. удалить тестовый аккаунт с использованной скидкой — строка в `erased_phones`, `users.phoneE164` пуст;
  2. войти тем же номером — цена без скидки, `firstSessionOffer.active=false`;
  3. промокод той же пачки — `promo_code_campaign_used`;
  4. бэк-офис — «включена · ключ v1», счётчик «вернулись» = 1.
- Privacy и `/delete-account/` — промпт в `009`, публикация владельцем до прода.

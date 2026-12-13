# AURAT-0254-008 — Исполнение: контракты v0.41.0 (локально) и BFF

Date: 2026-12-13. По спеке `005` (одобрена в `007`). Ничего не закоммичено и не запушено: изменения в индексе.

## Контракты — `aura-contracts`, ветка `feature/v0.41.0-moon-levels` от `main` `f620034` (без коммита, без push)

- `src/loyalty.ts`: `LoyaltyLevel` (`level ≥ 1`, `key`, `thresholdMinor > 0`, `pct 1–100`); `LoyaltyNextLevel =
  LoyaltyLevel` (значение и тип); `WalletLoyalty.levels: LoyaltyLevel[]` — `.optional()`; doc `stepDownAt` и
  `stepDowns` — `null` / пусто и при обрыве прогноза на подъёме.
- `src/session.ts`: `Session.discountKind` — `z.string().min(1).nullable().optional()`, без default (§5, владелец).
  Doc по `006` п. 3: отмена сохраняет вид брони; доступность оффера — `WalletResponse.firstSessionOffer`.
- `package.json` → `0.41.0`; абзац `v0.41.0` в README.
- `npm run typecheck` и `npm run build` — ок; `dist` подложен в `node_modules/@aura/contracts` слота (пин BFF пока
  `#v0.40.0`).

## BFF — slave-1, ветка `feature/AURAT-0254-bff-moon-levels-and-session-discount`

- `loyalty/loyalty-policy.ts`: строка таблицы `LoyaltyLevel` → `LoyaltyPolicyLevel`; doc `LoyaltyState.stepDowns`
  тем же текстом, что контракт.
- `loyalty/loyalty.service.ts`: функция модуля `toLevelDto` — одна для `next` и `levels`; `levels:
  LOYALTY_LEVELS.map(toLevelDto)`; `levelsFor` — `LoyaltyPolicyLevel`.
- `loyalty/loyalty.spec-fixtures.ts`: переименование.
- `sessions/session-discount.ts`: `toSessionDiscountKind` через исчерпывающую `Record<DiscountKind, SessionDiscountKind>`.
- `sessions/sessions.service.ts`: `toDto` → `discountKind` (все ответы с сессией и WS `session.updated`).
- `contracts/wallet.ts`: реэкспорт типа `LoyaltyLevel`.
- `contracts/openapi.ts`: `Session.discountKind` (не в `required`, строка, перечень видов из `SESSION_DISCOUNT_KINDS`
  в описании); `loyalty.levels` (не в `required`); описания `stepDownAt` / `stepDowns` — как в контракте.
- `README.md`: кошелёк (`levels`), сессии (`discountKind` на проводе).
- БД, миграции, политика, цены — не тронуты.

## Тесты

- `loyalty.service.spec`: `levels` = `LOYALTY_LEVELS` без `name`, 1…8, `levels[3]` равен `next`; на уровне 0 `levels`
  тоже есть, общая схема `WalletResponse.loyalty` читает ответ обратно; существующий `toEqual` кошелька дополнен.
- `session-discount.spec`: `toSessionDiscountKind` — три вида и `null`; инвариант
  `toSessionDiscountKind(price.discountKind) === (price.discount?.kind ?? null)` — кампания, уровень, оффер, без скидки.
- `sessions.service.spec` (**обязательный**, §1): `getSession` несёт `discountKind` для всех трёх видов и `null`
  (`toHaveProperty` + разбор `sessionSchema`); бронь отвечает `first_session`. Проверено мутацией: без строки в `toDto`
  падают все 5.
- `tsc` — ок; `npm run lint` — ок; весь jest — 237 наборов, 3611 тестов, всё зелёное. Prettier — на изменённых файлах
  (README в репозитории и до задачи не по prettier — не трогал).

## Дальше

1. Ревью манора (`review-backend`): diff BFF (слот) и diff контрактов (рабочее дерево `aura-contracts` на ветке).
2. По «да» владельца — коммит контрактов, `main` + тег `v0.41.0`, push; перепин BFF `#v0.41.0`, `npm ci`, `tsc`, jest.
3. Коммит BFF, мёрж в develop — по «да» владельца.

# AURAT-0254-005 — Спека: контракты v0.41.0 и BFF — лестница фаз в кошельке, вид скидки в сессии

Date: 2026-12-13, поправлена по ревью манора (`006`). Status: **approved владельцем 2026-12-13 (`007`)**.
Тип: задача по одобренной фиче `AURAF-0025` (строки 006 и 008 — для клиентов). Новой фичи не заводим, продукт не
меняется: только отдаём клиентам то, что сервер уже знает.

## 1. Контракты `v0.41.0` — `aura-contracts`, только добавления

**`loyalty.ts`**

- Новый `LoyaltyLevel = { level: int ≥ 1, key: string, thresholdMinor: int > 0, pct: int 1–100 }` — один уровень
  лестницы. `LoyaltyNextLevel = LoyaltyLevel` (экспорт и тип сохраняются, форма та же). «Step» в этом модуле уже значит
  шаг убывания (`LoyaltyStepDown`, `stepDowns`, `stepDownAt`), поэтому элемент лестницы — уровень, не ступень.
- `WalletLoyalty.levels?: LoyaltyLevel[]` — **необязательное**. Doc: все уровни с 1 по верхний, по возрастанию
  `level`; уровня 0 в списке нет; это та же таблица, что считает уровень, поэтому клиент рисует лестницу только из
  неё и своей копии не держит; нет у сервера до `v0.41.0`.
- Doc `WalletLoyalty.stepDownAt` (долг `AURAT-0248-016`): «равно `stepDowns[0].at`; `null`, когда `stepDowns` пуст —
  на уровне 0 и в редком случае, когда прогноз обрывается на подъёме (возврат без найденной связи выходит из окна)».
  Doc `stepDowns` — то же уточнение.

**`session.ts`**

- `Session.discountKind?: string | null` — `z.string().min(1).nullable().optional()`. Doc:
  - вид скидки, которую взяла **бронь**: одно из `SESSION_DISCOUNT_KINDS` сегодня; строкой, как
    `SessionPriceDiscount.kind`, чтобы будущий вид не ломал разбор в выпущенном клиенте;
  - `null` — бронь без скидки; продление вид не меняет (лестница продлений — не вид брони);
  - отменённая сессия сохраняет вид брони, даже если оффер вернулся при полном возврате; доступен ли оффер снова —
    `WalletResponse.firstSessionOffer`;
  - **нет поля** — сервер до `v0.41.0`.
- Без `.default(null)`, в отличие от `question`: иначе клиент не отличит старый сервер («не знаю») от брони без
  скидки («точно нет»). **Выбор — см. §5.** Цена выбора: `SessionDto = Session` (`src/contracts/session.ts`) больше
  не заставит `toDto` заполнять поле, как заставляет `question`; единственная защита от того, что поле молча пропадёт
  из ответа, — тест §3 «ответ несёт `discountKind` из записи, и `null`». **Тест обязателен.**

**Прочее:** `package.json` → `0.41.0`; абзац `v0.41.0` в README (как у `v0.40.0`). `index.ts` не меняется:
`loyalty.ts` и `session.ts` реэкспортируются целиком. В BFF `LoyaltyLevel` добавляется в локальный реэкспорт
`src/contracts/wallet.ts`.

## 2. BFF

- **Один перевод уровня в провод — для `next` и `levels`.** Функция модуля `toLevelDto(level)` в `loyalty.service.ts` →
  `{ level, key, thresholdMinor, pct }` (`name` на провод не идёт): `next: state.next && toLevelDto(state.next)`,
  `levels: LOYALTY_LEVELS.map(toLevelDto)`. Форма провода — забота сервиса, который собирает `WalletLoyalty`; политика
  (`loyalty-policy.ts`) остаётся чистой таблицей и расчётом.
- **Строка таблицы политики переименовывается**: `LoyaltyLevel` (`loyalty-policy.ts`, с `name`) → `LoyaltyPolicyLevel`
  — в политике, сервисе (`levelsFor`) и `loyalty.spec-fixtures.ts`, чтобы рядом не жили два разных `LoyaltyLevel`.
- `levels` — только когда `loyalty` вообще отдаётся (программа включена); выключена — нет ни `loyalty`, ни `levels`.
  Отдельного выключателя нет.
- **`discountKind`** — в `toDto` (`sessions.service.ts`), единственном месте, где собирается `Session` (его же отдаёт
  WS `session.updated`). Сопоставление Prisma `DiscountKind` → строка контракта — `toSessionDiscountKind` в
  `session-discount.ts`, через исчерпывающую `Record<DiscountKind, SessionDiscountKind>`: новый вид в Prisma без строки
  не соберётся. Во всех ответах с сессией: `GET /v1/sessions*`, бронь, перенос, продление, отмена, завершение, WS.
- **Внутренний doc `LoyaltyState.stepDowns`** (`loyalty-policy.ts`, «every step down to zero… Empty at 0») неверен так
  же, как контракт: прогноз обрывается на подъёме. Поправить тем же текстом, что `stepDownAt` в §1.
- **OpenAPI** (`src/contracts/openapi.ts`): `loyalty.levels` (не в `required`), `Session.discountKind` (не в
  `required`; строка с перечнем видов в описании, как `SessionPriceDiscount.kind`), doc `stepDownAt` — уже смягчён в
  `AURAT-0248-016`, сверяю с новым текстом контракта.
- **README**: кошелёк (`loyalty` → `levels`), сессии (`sessions.discountKind` теперь и на проводе).
- **Пин**: `@aura/contracts` → `#v0.41.0` (`npm install`, переписывает `package-lock.json`).
- **Схема БД, миграции, политика уровней, цены — без изменений.**

## 3. Тесты (чистые, без БД / Redis / Chatwoot)

- `loyalty.service`: `levels` — 8 уровней по возрастанию, совпадают с `LOYALTY_LEVELS`; без `name`; `next` — та же
  форма; программа выключена → `undefined` целиком.
- `toSessionDiscountKind`: три вида + `null`.
- **Инвариант брони** (`it.each` по исходам `priceBlock`: кампания, уровень, оффер, без скидки):
  `toSessionDiscountKind(price.discountKind) === (price.discount?.kind ?? null)` — то, что клиент видел при брони,
  совпадает с тем, что сессия скажет потом. Пара `'campaign'` / `'CAMPAIGN'` записана в `session-discount.ts` трижды,
  новая `Record` — четвёртое место той же связи; тест держит их вместе.
- **`sessions.service` (обязательный, см. §1):** ответ брони / `GET` несёт `discountKind` из записи — `first_session` и
  `null`.
- Разбор ответа схемами `v0.41.0`: `WalletLoyalty` с `levels` и без; `Session` с `discountKind`, с `null` и без поля.
- `tsc`, lint, весь jest.

## 4. Порядок выпуска

1. Ветка `feature/v0.41.0-moon-levels` в `aura-contracts`; `typecheck` + `build`; сборка подкладывается в
   `node_modules` слота — BFF проверяется против неё до тега.
2. Код BFF в слоте (пин пока `v0.40.0`); всё — на ревью манору (`review-backend`): diff BFF и diff контрактов.
3. После ревью, по «да» владельца: `main` + аннотированный тег `v0.41.0` в `aura-contracts`, push обоих.
4. Перепин BFF на `#v0.41.0`, `npm ci` + `tsc` + jest против опубликованного тега.
5. Мёрж в develop — по «да» владельца. Прод — вместе с `AURAT-0248` (после Terms и Privacy), отдельного релиза нет.

## 5. Нужен ответ владельца

1. **`Session.discountKind` — необязательное без `default(null)`** (рекомендация исполнителя; манор согласен, ревью
   `006`): клиент видит разницу между «сервер старый» и «скидки не было». Альтернатива — как `question`,
   `.default(null)`: проще разбор, но старый сервер читается как «без скидки». Цена выбора и защита от неё — в §1 и §3.
2. Остальное — по брифу `001` и ревью манора `006`.

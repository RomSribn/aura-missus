# AURAT-0244-005 — Spec: «первые» бонусы не возвращаются после удаления аккаунта

Date: 2026-12-11 · Status: **draft** (ждёт проверки манора, затем — владельца)
Тип: задача (без нового AURAF; уточняет `AURAF-0017` и правило промокодов `AURAT-0143`).
Репозиторий: `aura-bff`. Privacy — страницы `aura-app.cc` (не BFF и не `aura-web`, см. §7).

## 1. Что меняется для человека

- Удалил аккаунт и зарегистрировался **тем же номером** в пределах срока хранения → скидка первой сессии
  и коды из тех промо-пачек, что уже были погашены удалённым аккаунтом, **не даются**, если удалённый
  аккаунт их **уже получил**.
- Всё остальное как у нового: регистрация, пополнение, чат, сезонные кампании (`discountCampaignId`),
  новые промокоды других пачек. Отказов «вы мошенник» нет: приложение просто показывает обычную цену
  (`firstSessionOffer.active = false`, как у того, кто скидку уже использовал), а промокод получает уже
  существующий отказ `promo_code_campaign_used` («A code from this promotion has already been redeemed on
  this account»). **Контракты не меняются, релиз приложения/веба не нужен.**
- Удалённый аккаунт скидку **не** использовал → вернувшийся её получает.
- Другой номер → всё как у нового. Срок хранения истёк → снова как у нового.

## 2. Данные — миграция `20261211130000_erased_phones`

Отдельная от `AURAT-0241` (`20261211120000_client_platform`), таблицу `users` **не трогает**.

```prisma
// Отпечаток номера удалённого аккаунта (AURAT-0244). Сам номер стёрт; здесь —
// HMAC-SHA256(ключ из env, phoneE164), из которого номер не восстановить без ключа.
model ErasedPhone {
  id            String   @id @default(cuid())
  keyVersion    Int
  digest        String   // hex, 64 символа
  erasedAt      DateTime // последнее удаление с этим номером; от него считается срок
  offerUsed     Boolean  // скидка первой сессии уже получена каким-то из удалённых аккаунтов
  promoBatchIds String[] // пачки, коды из которых погашали удалённые аккаунты
  @@unique([keyVersion, digest])
  @@index([erasedAt])
  @@map("erased_phones")
}

// Для отчёта: аккаунт, у которого номер совпал с удалённым (AURAT-0244 п.7).
model ErasedPhoneReturn {
  userId         String   @id
  user           User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  firstMatchedAt DateTime @default(now())
  @@map("erased_phone_returns")
}
```

- **Не** храним `userId` надгробия рядом с отпечатком: только то, что нужно для решения (два факта о
  бонусах). Отпечаток не ведёт к денежному следу удалённого аккаунта.
- Отдельная таблица, а не поле надгробия — срок хранения живёт сам по себе (как в брифе).
- В `User` добавляется только обратная связь отношения (`erasedPhoneReturn ErasedPhoneReturn?`) — строка в
  модели, без колонки и без изменения `users` в SQL. Возможен текстовый конфликт в `schema.prisma` с
  `AURAT-0241` — разрешается при мёрже, второй мёрж перегенерирует клиента.

## 3. Отпечаток и ключ

- Новый модуль `src/modules/erased-phones/`: `PhoneFingerprint` (чистая функция HMAC-SHA256 через
  `node:crypto`), `ErasedPhonesRepository` (+ Prisma), `ErasedPhonesService`.
- env: `ERASED_PHONE_HMAC_KEY` (≥ 32 символа) и `ERASED_PHONE_HMAC_KEY_VERSION` (целое ≥ 1, по умолчанию 1).
  **Обязательны при `NODE_ENV=production`** (bff-dev и прод) — без них сервис не стартует. Локально и в
  тестах без ключа функция выключена: ничего не пишется, поиск отвечает «нет совпадения».
- Ключи разные на bff-dev и проде (`AURAD-0005`). Кладёт владелец в Coolify; в git, чат, логи — никогда.
- **Смена ключа:** новый `KEY_VERSION` + новый ключ. Поиск идёт только по текущей версии, старые строки
  уборка удаляет сразу — то есть смена ключа **обнуляет защиту** для всех ранее удалённых номеров (на то и
  версия рядом с отпечатком: старое не путается с новым). Менять только при утечке ключа.
- В логах нет ни ключа, ни отпечатка, ни номера.

## 4. Запись при удалении

- `AccountErasureRepository.erase` получает `phoneFingerprint: { keyVersion, digest } | null` — считает
  вызывающий сервис из `UserRecord.phoneE164` (`AccountDeletionService.erase`,
  `AccountErasureService.eraseIfRecreated`). Секрет в репозиторий не попадает.
- В той же транзакции, **до** `removePersonalRows` (после неё сессии уже отвязаны от аккаунта):
  - `offerUsed` = `firstSessionOfferUsed(userId)` > 0 — тот же предикат;
  - `promoBatchIds` = различные `batchId` погашений кошелька этого аккаунта;
  - `INSERT … ON CONFLICT (keyVersion, digest) DO UPDATE`: `erasedAt` = сейчас, `offerUsed` = старое OR
    новое, `promoBatchIds` = объединение. Повторное удаление того же номера срок продлевает от последнего
    удаления и ничего уже записанного не теряет.
- `removePersonalRows` удаляет и строку `erased_phone_returns` этого аккаунта.
- Повтор из журнала после восстановления бэкапа (`AURAT-0073`) снова зовёт `erase` по восстановленной строке
  с номером — отпечаток пишется заново сам.
- Номер нет (`phoneE164` null) или ключа нет — шаг пропускается, удаление как раньше.

## 5. Проверка там, где выдаётся бонус

`ErasedPhonesService.priorUse(phoneE164, now)` → `{ offerUsed, promoBatchIds } | null`: строка текущей версии
ключа с `erasedAt` не старше срока. При совпадении — `INSERT … ON CONFLICT DO NOTHING` в
`erased_phone_returns` (для отчёта; лог `{ userId }` один раз, без номера и отпечатка).

Точки (номер берётся из `UserRecord` после `ensureUser`; файл `users`-репозитория не трогаем):

| Где | Сейчас | Станет |
|---|---|---|
| `SessionsService.getPricing` | `!hasUsedFirstSessionOffer(user.id)` | и `!prior?.offerUsed` |
| `SessionsService` → `book` (под блокировками) | `used = count(firstSessionOfferUsed)` | вход `offerInherited`; `used = offerInherited \|\| count > 0` |
| `WalletService.getBalance` | `firstSessionOffer.active = !offerUsed` | и `!prior?.offerUsed` |
| `PromoRedemptionService.redeem` → `PromoCodesRepository.redeem` | `@@unique([batchId, walletId])` | вход `excludedBatchIds`; пачка кода в списке → отказ `campaign_used` под блокировкой кода, до начисления |

Предикат `firstSessionOfferUsed` остаётся одним местом про сессии; «унаследованное» — второй флаг рядом,
решающий тем же `||` во всех трёх точках, так что бейдж, цена и списание не расходятся.

## 6. Срок хранения и уборка

- Предложение: **12 месяцев** от последнего удаления (константа в коде = текст в Privacy). Решает владелец.
- Уборка — в существующем расписании удалений (`AccountErasureScheduler`, раз в 10 мин; отдельный тип
  задания в той же очереди): `DELETE FROM erased_phones WHERE erasedAt < now − срок OR keyVersion <> текущей`.
  Лог — только число удалённых строк.
- Поиск тоже фильтрует по сроку, так что между прогонами уборки просроченная строка уже не действует.
- Бэкфилла нет: номеров уже нет. Защита — с релиза.

## 7. Privacy Policy и страница удаления

**Где живёт:** не в `aura-bff` и не в `aura-web` (там только ссылка `LEGAL_URLS.privacy =
https://aura-app.cc/privacy/`). Страницы `aura-app.cc` — Netlify, личная учётка владельца, правка —
промпт в Claude Design, публикует владелец, манор снимает и сверяет (как `AURAT-0209-026` / `027`). Основа —
последний снимок. **Публикуется до релиза на прод.** Промпт готовлю отдельным шагом после «да» на текст.

Черновик текста (EN, дословно в промпт после одобрения):

- `/privacy/` §02, подраздел «Account and profile», новый абзац:
  > When you delete your account, we keep a one-way fingerprint of your phone number — a keyed code from
  > which the number cannot be read back — with the date of deletion and whether the account had already
  > received the first-session discount or redeemed a promo code. If the same number signs up again within
  > 12 months, those one-time offers are not given a second time. Nothing else is kept for this.
- §03, строка таблицы: Purpose — «Making sure one-time offers (the first-session discount, promo codes)
  are not claimed again by deleting and re-creating an account»; Legal basis — «Legitimate interests».
- §07, запись: «Phone fingerprint after deletion — 12 months from the last deletion of that number, then
  erased.»
- `/delete-account/`, «Kept»: «A one-way fingerprint of your phone number and whether one-time offers were
  used, for 12 months, so they are not given twice.»

## 8. Отчёт

`ErasureSummary` + страница «Удалённые аккаунты» в бэк-офисе: «Вернулись тем же номером: всего N, за 30 дней
M» (из `erased_phone_returns`) и «Отпечатков хранится: K». Только счётчики, без id.

## 9. Тесты (чистые, в слоте)

- `PhoneFingerprint`: стабильный, зависит от ключа и версии; ключ не попадает в `toString`/ошибки.
- env: без ключа при `NODE_ENV=production` — ошибка загрузки; короткий ключ — ошибка; локально — выкл.
- `erase`: пишет отпечаток с `offerUsed`/`promoBatchIds`, посчитанными **до** отвязки сессий, и стирает
  номер; слияние при втором удалении; без номера / без ключа — не пишет.
- Повторная регистрация тем же номером: цена без скидки, `firstSessionOffer.active = false`, `book` берёт
  `offerUsed`-цену; промокод из погашенной пачки — `campaign_used`, из другой — проходит.
- Удалённый не использовал скидку → вернувшийся получает. Другой номер — скидка. Отпечаток старше срока
  или другой версии ключа — скидка снова; уборка удаляет такие строки.
- Логи удаления, поиска и уборки — без ключа, отпечатка, номера.
- Отчёт: счётчики.

Проверка живьём (манор, после мёржа): удалить тестовый аккаунт на bff-dev → строка в `erased_phones`,
номер в `users` пуст → войти тем же номером → цена без скидки, промокод той же пачки — отказ.

## 10. Порядок выкатки

1. Владелец кладёт `ERASED_PHONE_HMAC_KEY` (+ `_VERSION=1`) в Coolify **bff-dev до мёржа в develop** —
   иначе bff-dev не стартует; **прод — до релиза**.
2. Мёрж в develop — по «да» владельца; проверка на bff-dev (манор).
3. Privacy + `/delete-account/` опубликованы и сверены.
4. Прод — по отдельному «да» владельца.

## Вопросы владельцу

1. **Срок хранения** — 12 месяцев от последнего удаления номера? (предложение: да)
2. **Что не возвращается** — только «первые»: скидка первой сессии и коды уже погашенных пачек; сезонные
   кампании и новые промокоды — как всем. (предложение: да)
3. **Метка в Chatwoot «вернулся после удаления»** — предложение: **не сейчас**. Атрибуты контакта прямо
   сейчас правит `AURAT-0241` (slave-2); метка — отдельной задачей после неё, если поддержке нужна.
4. **Отказ промокода** — тот же `promo_code_campaign_used` (без новой ошибки и релиза приложения).
   (предложение: да)

## Не входит

Защита от другого номера / устройства; лояльность (`AURAT-0245`); бэкфилл; метка в Chatwoot (см. вопрос 3).

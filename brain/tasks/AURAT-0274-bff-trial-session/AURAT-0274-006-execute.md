# AURAT-0274-006 — исполнение: контракты v0.45.0 и BFF пробной сессии

Дата: 2026-12-14. Слот `slave-2`, ветка `feature/AURAT-0274-bff-trial-session` (master от develop `119d599`).
Основа — спека `AURAT-0273-002` (§2, §3, §4, §7, §8, §9, §11, §12, §13) с ответами Р1–Р5 (`005`).
Всё застейджено, **ничего не закоммичено**: коммит, мёрж, тег контрактов, выкатка и env — словом владельца
через манора.

## Проверки в слоте

- `npm run typecheck` (сервер + клиент agent-desk), `npm run lint`, `npm run build` — чисто.
- `jest` — 241 набор, 3787 тестов, все зелёные (новых по пробе — около 90).
- Контракты: `tsc --noEmit`, `npm run build`; собранный `dist/` подложен в `node_modules/@aura/contracts`
  слота. Пин в `package.json` BFF — по-прежнему `#v0.44.0`: меняется на `#v0.45.0` после тега (шаг манора).
- Runtime (миграция на живой БД, webhook → проба, `desk:setup`) — только в маноре.

## Контракты (`aura-contracts`, ветка `feature/v0.45.0-trial-session` от `8cf4003`)

Только добавления, строгие enum (`SessionStatus`, `SessionFinishReason`) не тронуты.

- `session.ts`: `SessionTrial { minutes, clockStartedAt, outcome }`, `SESSION_TRIAL_OUTCOMES`
  (`used` / `unanswered` / `no_show`, на проводе строкой), `Session.trial` (nullable, optional);
  `BookSessionRequest.trial: true` и `termsConsent` (только с `trial`); `SessionPricingQuery` (`?trial=1`);
  `trial: true` у блока цены; `SESSION_DISCOUNT_KINDS += 'trial'`; коды `TRIAL_UNAVAILABLE`,
  `TRIAL_NOT_STARTED`.
- `wallet.ts`: `FreeTrial { active, minutes }`, `WalletResponse.trial` (нет, пока проба выключена).
- `card-top-up.ts`: `CardTopUpRequest.termsConsentSessionId`.
- `chat.ts`: `MESSAGE_MARKERS += 'trial_unanswered'`.
- `package.json` → `0.45.0`, абзац `v0.45.0` в README.

## BFF — что сделано

**Схема и миграция** `20261214120000_trial_session`:
- `DiscountKind += TRIAL`, `enum TrialOutcome`, у `sessions` — `trialMinutes`, `trialAskedAt`,
  `trialClockStartedAt`, `trialOutcome`; `erased_phones.trialBarred` с заполнением из `offerUsed` (Р4);
- CHECK `consents_kind_references`: CARD_TERMS теперь допускает `sessionId` — согласие из шторки пробы
  (с бронью, без попытки оплаты) и попытка оплаты, опирающаяся на него (с обоими). Без этого обе записи упали бы
  в БД — найдено при сверке со схемой. Плюс частичный уникальный индекс `consents_session_terms_key`: одно
  согласие шторки на сессию.

**Правила пробы** (`trial-policy.ts`, `trial-eligibility.query.ts`):
- доступна, если нет своей пробы (кроме отменённой и `unanswered`), нет оплаченной сессии (кроме возвращённой
  целиком) и номер удалённого аккаунта не несёт `trialBarred`; решается под замками в `book`;
- окна ожидания (Р1): не писал и вопроса нет → старт + 15 мин → `no_show` (потрачена); написал или был вопрос →
  сообщение + 10 мин → `unanswered` (возвращается); первое сообщение советника после этого → старт отсчёта,
  `endsAt = сейчас + bookedMinutes` (в пользу человека, если ответ замечен поздно);
- до отсчёта: продление и цена продления → 409 `trial_not_started` (Р5); пуш «осталось 2 минуты» не ставится и
  не шлётся (М1); финиш по потолку — `unanswered` или `no_show`.

**Движение пробы**: `ChatService.onMessageStored` (после сохранения отправленного и принятого сообщения) →
`SessionsService.advanceTrialIn` → `advanceTrial` в репозитории (транзакция под замком советника, обрезка по
следующей брони) → перевзвод `finish-<id>-<endsAt>`, при старте отсчёта — `ending-push-<id>-<endsAt>`, sync,
WS. Подстраховки: `finishIfDue` сначала перечитывает сообщения (ответ, чей хук потерялся, засчитывается),
`sweepDue` двигает все ждущие пробы.

**Цена**: `priceTrialBlock` (subtotal в кредит, к оплате 0, ledger не пишется); продление №1 пробы —
`priceExtension(…, { offerAvailable })` = `max(base, 50)`, `baseKind FIRST_SESSION` (поправка `AURAD-0027`);
`firstSessionOfferUsed` учитывает такое продление.

**Маршруты**: `GET …/sessions/pricing?trial=1` (другое значение — 400); `POST …/sessions` с `trial: true`
(согласие брони не требуется даже с веба; `termsConsent` без `trial` → 400 `consent_invalid`; выключено, только
«сейчас», не та длительность, за горизонтом пробы — 409/400); `extend` / `extension-pricing` — 409
`trial_not_started`; `GET /wallet` — `trial`; `POST …/card-top-ups` — `termsConsentSessionId`: пока проба этого
человека с согласием идёт с отсчётом — строка CARD_TERMS попытки (версия и язык из шторки, время и канал этого
запроса, `sessionId` пробы); до ответа — 409 `trial_not_started`; иначе — как без поля; `termsConsent` побеждает.
Перенос пробы держит окно ожидания, как бронь.

**Чаттеры** (через адаптер Chatwoot): метка `free-trial` (#7ED321), атрибут `aura_session_kind` (paid/trial),
`aura_session_status += waiting`; заметка при старте — «🎁 Free trial — 3 min from your first reply. Answer now;
offer to extend: 10 min −50%.»; при `unanswered` — маркер `trial_unanswered` (⚪) и заметка «🎁 Free trial expired
unanswered — no reply within 10 min of the client's message. The trial goes back to them.»; staff-чат —
«🎁 Free trial 3 min». agent-desk: бейдж «Free trial · 3 min», «ждёт первого ответа» вместо отсчёта,
у идущей — «проба 3 мин, куплено N мин».

**Env** (`.env.example`, `deploy/env/bff.env.example`): `TRIAL_SESSION_ENABLED=false`, `TRIAL_SESSION_MINUTES=3`,
`TRIAL_ANSWER_WAIT_MINUTES=10`, `TRIAL_NO_SHOW_MINUTES=15`, `TRIAL_BOOKING_HORIZON_HOURS` (пусто — общий горизонт),
`TRIAL_SCHEDULED_ENABLED=true`. На загрузке: минуты пробы не должны совпадать с платным блоком
(`SESSION_BLOCK_MINUTES`) — по ним проба отличается в выборе слотов.

## Видно чаттерам — отметить при выкатке

- Значок оффера в agent-desk переименован: **«Trial» → «1st −50%»** (`AURAT-0273-002` §7; пересматривает
  «чип Trial оставить» от 2026-10-17 — отмечено в `AURAF-0017`).
- Инструкция чаттерам (вне кода, §7): отвечать по существу сразу — отсчёт идёт с первого сообщения.

## Шаги манора (не слота)

1. Ревью скиллом `review-backend`.
2. Слово владельца → коммит; тег контрактов `v0.45.0`; пин BFF `#v0.45.0`, `npm install`, повторный прогон.
3. Мёрж в develop → миграция → `npm run desk:setup` на **каждом** окружении (метка `free-trial`, атрибут
   `aura_session_kind`, значение `waiting`).
4. Env: прод — `TRIAL_SESSION_ENABLED=false` до слова владельца (§13); dev — включить для проверки.
5. Юрпроверка формулировок Terms в шторке пробы — до прода (ответ владельца 3).

## Метрики (§12) — запросы к БД BFF

Проба — `sessions."discountKind" = 'TRIAL'`. «Сейчас» отличается от записи тем, что старт назначен в момент
брони: `"startsAt" - "createdAt" < interval '1 minute'`.

```sql
-- Пробы: начато / с ответом / unanswered / no_show — отдельно «сейчас» и запись, за 30 дней.
SELECT CASE WHEN s."startsAt" - s."createdAt" < interval '1 minute' THEN 'now' ELSE 'scheduled' END AS kind,
       count(*) FILTER (WHERE s."startedAt" IS NOT NULL)            AS started,
       count(*) FILTER (WHERE s."trialClockStartedAt" IS NOT NULL)  AS answered,
       count(*) FILTER (WHERE s."trialOutcome" = 'UNANSWERED')      AS unanswered,
       count(*) FILTER (WHERE s."trialOutcome" = 'NO_SHOW')         AS no_show
FROM sessions s
WHERE s."discountKind" = 'TRIAL' AND s."createdAt" >= now() - interval '30 days'
GROUP BY 1;

-- Главная: доля проб (с ответом) с продлением №1 по офферу.
SELECT count(DISTINCT s.id) FILTER (WHERE e."baseKind" = 'FIRST_SESSION')::float
       / NULLIF(count(DISTINCT s.id), 0) AS extended_share
FROM sessions s
LEFT JOIN session_extensions e ON e."sessionId" = s.id AND e.ordinal = 1
WHERE s."discountKind" = 'TRIAL' AND s."trialClockStartedAt" IS NOT NULL
  AND s."createdAt" >= now() - interval '30 days';

-- Доля проб без продления, но с бронью по офферу в течение 7 дней после пробы.
SELECT count(*) FILTER (WHERE EXISTS (
         SELECT 1 FROM sessions b JOIN conversations cb ON cb.id = b."conversationId"
         WHERE cb."userId" = c."userId" AND b."discountKind" = 'FIRST_SESSION'
           AND b."createdAt" > s."finishedAt" AND b."createdAt" <= s."finishedAt" + interval '7 days'
       ))::float / NULLIF(count(*), 0) AS booked_after_share
FROM sessions s JOIN conversations c ON c.id = s."conversationId"
WHERE s."discountKind" = 'TRIAL' AND s."finishedAt" IS NOT NULL
  AND NOT EXISTS (SELECT 1 FROM session_extensions e WHERE e."sessionId" = s.id)
  AND s."finishedAt" <= now() - interval '7 days';

-- Выручка когорты пробы за 7 и 30 дней от старта пробы: списания за сессии минус возвраты (журнал).
SELECT sum(-l."amountMinor") FILTER (WHERE l."createdAt" <= t.started + interval '7 days')  AS revenue_7d_minor,
       sum(-l."amountMinor") FILTER (WHERE l."createdAt" <= t.started + interval '30 days') AS revenue_30d_minor
FROM (SELECT c."userId", min(s."startedAt") AS started
      FROM sessions s JOIN conversations c ON c.id = s."conversationId"
      WHERE s."discountKind" = 'TRIAL' AND s."startedAt" IS NOT NULL
      GROUP BY c."userId") t
JOIN wallets w ON w."userId" = t."userId"
JOIN ledger_entries l ON l."walletId" = w.id
  AND l.type IN ('SESSION_CHARGE', 'SESSION_REFUND') AND l."createdAt" >= t.started;

-- Минуты чаттеров на пробы (от первого ответа до конца, продления включены) за 30 дней.
SELECT sum(extract(epoch FROM (s."finishedAt" - s."trialClockStartedAt")) / 60) AS chatter_minutes
FROM sessions s
WHERE s."discountKind" = 'TRIAL' AND s."trialClockStartedAt" IS NOT NULL AND s."finishedAt" IS NOT NULL
  AND s."createdAt" >= now() - interval '30 days';

-- Время до первого ответа: медиана и p90, в секундах.
SELECT percentile_cont(0.5) WITHIN GROUP (ORDER BY extract(epoch FROM s."trialClockStartedAt" - s."trialAskedAt")) AS p50_s,
       percentile_cont(0.9) WITHIN GROUP (ORDER BY extract(epoch FROM s."trialClockStartedAt" - s."trialAskedAt")) AS p90_s
FROM sessions s
WHERE s."discountKind" = 'TRIAL' AND s."trialClockStartedAt" IS NOT NULL
  AND s."createdAt" >= now() - interval '30 days';
```

Сессии удалённых аккаунтов отвязаны от диалога (`conversationId` NULL) и в запросы по людям не попадают — это
ожидаемо, их мало.

## Брейн

- `AURAD-0027` — поправка 2026-12-14 (продление №1 пробы получает оффер) — §11 спеки, дословно.
- `AURAF-0017` — решение владельца 2026-12-14 и строка скоупа `AURAF-0017-013`; пометка о переименовании чипа.

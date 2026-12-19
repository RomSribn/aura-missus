# AURAT-0303-007 — исполнение

Дата: 2026-12-17. Слот `slave-2`, ветка `feature/AURAT-0303-bff-trial-live-start`. Ничего не закоммичено —
всё застейджено (`git add -A` в master и missus) на ревью.

## Контракты

- `aura-contracts` `v0.51.0` (`de06861`, тег запушен манором): `SessionTrial.waitingFor`, `TRIAL_WAITING_FOR =
  ['advisor','you']`, исход `away`.
- BFF: `"@aura/contracts": "github:RomSribn/aura-contracts#v0.51.0"`, lock — `de0686107df4…`, `npm ci` выполнен.

## Что сделано (по §§ спеки 005)

**§1 правило «живой пары» — `trial-policy.ts`** (чистые функции): `latestSign`, `isPresent` (W ≤ 0 — правило
выключено), `onAdvisorReply` → `clock | await-client`, `onClientBack` → `clock | answer-wait`,
`trialAwaitClientLimit`, `isAwaitingClient`, `trialWaitingFor`, `trialOutcomeAtEnd(trial, awayBefore)` (ждала
человека → `AWAY`, повторно → `NO_SHOW`).

**§1 переходы — `prisma-sessions.repository.ts` `advanceTrial`**: в одной транзакции под замком советника, до трёх
шагов подряд (запоздавший backstop делает все пропущенные переходы по порядку: `await-client` → `back-clock`).
Возвращает `steps`. Человек вернулся при занятом советнике (другая его сессия по календарю) — проба ждёт дальше,
sweep повторит через минуту.

**§2 данные — миграция `20261218120000_trial_live_start`**: `trialAwaitingClientAt`, `trialClientBackAt`,
`TrialOutcome += AWAY`. Колонки — `TIMESTAMP(3)`, как все в `sessions` (спека §2 говорила `timestamptz` — так в
таблице не принято).

**§3 календарь** — замечание манора 1 (диапазон от P): ограничение `sessions_no_overlap_per_advisor` пересоздано —
ждущая человека проба календарь не держит; после возвращения — `tsrange(COALESCE("trialClientBackAt",
"startsAt"), "endsAt")`. Те же правила во всех чтениях (`calendarOverlap`, `calendarStart`): занятость советника и
человека, записи советника, продление, `nextBoundary`. Кейс манора (ждала с 14:01, запись 16:00–16:10, вернулся
15:50 → [15:50, 16:00)) — отдельный тест.

**§4 провод**: `trial.waitingFor` (`advisor` | `you` | null), исход `away`; OpenAPI обновлён.

**§5 пуш** — замечание манора 3: тип B (announcement), `data {advisorId}`, заголовок — имя советника, текст из
`trial-push-texts.ts` в 24 языках с формами `Intl.PluralRules` (CLDR: cs/sk/pl/lt — one/few/many/other, sl — с
two, ga/mt — пять форм, lv — zero, ro — few, es/fr/it/pt — many). Язык — язык согласия на условия карты, иначе
`chatLanguage`, иначе en. Отдельная задача очереди `trial-await-push` (jobId по сессии — один раз), шлёт только если
проба всё ещё ждёт. Логи — только счётчики.

**§6 стол**: заметки чаттеру (`DeskNoteChannel`, с упоминанием назначенного): «ждём клиента … до ‹дата›», «клиент
вернулся — проба идёт до ‹время›», «клиент вернулся — ответь до ‹время›»; на закрытии — «не вернулся за 24 ч,
проба возвращается» / «второй раз — потрачена». В чат персонала эти виды не идут. Атрибут — фактически
**`aura_session_status`** (в спеке ошибочно назван `session_state`): новое значение `waiting_client`, старые не
менялись. **Нужен `desk:setup` на каждом окружении.**

**Исходы и письма** — замечание манора 2: `AWAY` — как `NO_SHOW` по письмам (только маркетинговая серия при
согласии, отдельного сервисного письма нет), в письме строка «бесплатные минуты снова ваши». `trialBarred`: `AWAY`
пробу не запрещает (как `UNANSWERED`); второй раз записывается `NO_SHOW`, поэтому повтор закрыт без нового запроса.

**Другая сессия начинается в том же чате** (активация записи, мгновенная запись): ждущая человека проба
закрывается сразу (`AWAY`/`NO_SHOW` по правилу выше), а не через сутки — иначе индекс «один ACTIVE на разговор»
не дал бы начать. Сделано в сервисе (`closeSpentSession` → `runDown`), не в `activate`/`book` репозитория, как
было в §11.

**§8 настройки**: `TRIAL_LIVE_PAIR_MINUTES` (0–30, 5), `TRIAL_AWAIT_CLIENT_HOURS` (1–72, 24) — схема env,
`.env.example`, `deploy/env/bff.env.example`. На bff-dev для №6–№10 поставить `TRIAL_AWAIT_CLIENT_HOURS=1`.

**Пополнение картой при ждущей пробе**: отсчёт не начался → 409 `TRIAL_NOT_STARTED`, как до ответа советника
(ничего не продаётся) — без изменений кода.

## Края, о которых знать

- Мгновенная запись закрывает ждущую пробу до попытки записи; если запись затем не удалась — проба уже закрыта
  (`AWAY`, возвращена один раз). Редкий край, принят.
- Сообщения ассистента (`AURAT-0300`) в «знак советника» не должны попадать: считается только `direction = ADVISOR`.
- `AURAT-0297`: 30-секундная заметка ставится при старте отсчёта — у нас старт бывает в `clock` и `back-clock`
  (оба через `advanceTrial` сервиса); `sessionFactsFor` — кто мёржит вторым, добавляет состояние «ждёт человека».

## Метрики (SQL манору)

```sql
SELECT
  count(*) FILTER (WHERE "trialClockStartedAt" IS NOT NULL AND "trialAwaitingClientAt" IS NULL) AS live,
  count(*) FILTER (WHERE "trialAwaitingClientAt" IS NOT NULL)                                  AS awaited,
  count(*) FILTER (WHERE "trialClientBackAt" IS NOT NULL)                                      AS came_back,
  count(*) FILTER (WHERE "trialClientBackAt" IS NOT NULL AND "trialClockStartedAt" IS NOT NULL) AS started_after_back,
  count(*) FILTER (WHERE "trialOutcome" = 'AWAY')                                              AS away,
  count(*) FILTER (WHERE "trialOutcome" = 'NO_SHOW' AND "trialAwaitingClientAt" IS NOT NULL)    AS away_twice,
  count(*) FILTER (WHERE "bookedMinutes" > "trialMinutes")                                     AS extended
FROM sessions
WHERE "discountKind" = 'TRIAL' AND "createdAt" >= now() - interval '14 days';
```

## Проверки в слоте

- `npm run typecheck` (сервер + agent-desk client) — чисто.
- `npm run lint` — чисто.
- `npx jest` — 258 наборов, 4273 теста, все зелёные. Новое: таблицы `trial-policy`, `advanceTrial` на хронологии
  сообщений (ждёт человека, вернулся к советнику/в пустой чат, ответ на возвращение без повторной проверки,
  советник занят, несколько шагов разом, возвращение после потолка, правило выключено, кейс манора), сервис (пуш +
  заметка, исходы AWAY/NO_SHOW, закрытие другой сессией, `waiting_client`, `waitingFor` на проводе), тексты пуша
  (формы на 1–60 для всех языков, NFC, кавычки, обращение), сам пуш, заметки стола, письма, атрибут.
- `npm run build`, `prisma validate` — ок.

## Манору после мёржа

1. `prisma migrate deploy` (ALTER TYPE … ADD VALUE + пересоздание EXCLUDE).
2. `desk:setup` на каждом окружении — значение `waiting_client`.
3. bff-dev: `TRIAL_AWAIT_CLIENT_HOURS=1`, проверки №6–№10 по §11.

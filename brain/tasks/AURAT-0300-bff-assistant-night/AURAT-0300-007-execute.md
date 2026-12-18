# AURAT-0300-007 — Исполнение: BFF ночного ассистента (по спеке 005 + поправкам A1–A7)

Дата: 2026-12-18/19 (ночь). Слот `aura-bff-manor` slave-3, ветка `feature/AURAT-0300-bff-assistant-night` от
`develop` `0ea6053`. Всё **в индексе, без коммита** — ждёт «чисто» манора. Контракты — `aura-contracts`
`feature/v0.52.0-assistant-night` (`3fe74b3`, только добавления); в слоте `node_modules/@aura/contracts` — локальный
`dist` этой ветки. Пин версии контрактов в `package.json` — утром, после тега.

## Что сделано

**Данные.** Миграции `20261219120000_assistant_night_enums` (`MessageDirection.ASSISTANT`, `ConsentKind.AI_ASSISTANT`,
`ConsentSource.AWAY_CARD`, `AssistantDraftKind`, `AssistantNightCloseReason`, исход `SENT`) и
`20261219120100_assistant_night`:
- `users.assistantEnabled`;
- `messages.sessionInviteAt`;
- `assistant_drafts.kind` и `replyDelayMs`, уникальность `(triggerMessageId, kind)`;
- таблица `assistant_nights` с частичным уникальным индексом «один открытый перерыв на разговор».

**Env.** `ASSISTANT_MODE` = off | drafts | **night**; `ASSISTANT_NIGHT_PAUSE_SECONDS` (30), `_MAX_MESSAGES` (8),
`_DAILY_CALLS` (300), `CHATWOOT_ASSISTANT_BOT_NAME`. Примеры `.env` обновлены.

**Модули.**
- `assistant-gate/` (новый, без циклов): `AssistantGate` — `runsNight`, `available()` (режим, дневной потолок,
  бюджет; любая ошибка → нет), `takeCall()`, `awayFor` / `awayByAdvisor` (одним запросом); чистая `advisorAwayOf`.
- `assistant/night/`:
  - `AssistantNightService` — ход, ответ, захват, доставка, закрытие, свип, дневная сводка, ретеншн;
  - `assistant-nights.repository` + Prisma — все захваты условными UPDATE;
  - чистые модули: `night-policy` (ответ / бронь / лимит / исход), `night-note` (серая строка и заметка
    `🤖 Night (AI assistant)`), `night-summary`, `night-texts`, `night-request`.
- `assistant/`:
  - `AssistantCaller` (семафор, бюджет, предохранитель — общий с черновиками);
  - `StaffSignals`;
  - `TurnRequests`;
  - черновики пропускают ход, если на него уже отвечает ночь (`nightAnswers`).
- Claude-адаптер: `night()` — свой system (`night.md` + `owner-context.md`, кэш 1 ч), своя JSON-схема, ≤ 600 знаков.
  Также `Fake` и `Disabled`.
- `knowledge/night.md` (новый) и правило A2 в `knowledge/base.md`.
- Chatwoot:
  - `postAssistantMessage` от имени Agent Bot, `source_id` `aura-assistant:<uuid>`;
  - `addConversationLabel`;
  - desk-setup создаёт метку `ai-night` и бота;
  - нормализатор понимает `aura-assistant:` → `assistant` (REST и вебхук);
  - вебхук эхо ассистента не ставит в очередь.
- Чат: направление `assistant` в хранилище; на проводе `direction: 'advisor'` + `assistant: true`;
  `sessionInvite.startsAt`; перевод ответа ассистента (ворота §6); `advisorAway` в истории и в списке разговоров
  (A7).
- Доставка: WS `advisor.away` (`away: null` при закрытии); пуш с `assistant: 'true'`; пуша для «не в сети» нет.
- Согласие: `assistantSwitchOf` (чистая); запись `AI_ASSISTANT` в той же транзакции, что переключатель
  (`FOR UPDATE`). Профиль отдаёт `chat.assistant { enabled, available }` только в режиме night (`ProfileResponder`).
  Включение — слушатель, сразу ставит ответ на ждущее сообщение.
- Удаление аккаунта: `assistant_nights` удаляются вместе с черновиками.
- `assistant:eval --mode night`: те же 50 ситуаций как первое сообщение перерыва. В отчёте — ответ, как его получит
  человек (с ревью и приставкой A3), и строки заметки.

## A1 — аудит направлений

Все места, где читается направление сообщения, — видит ли место `ASSISTANT` и почему.

| Место | Видит `ASSISTANT`? | Почему |
|---|---|---|
| `chat.service.ts` `ingestResolved` — fan-out (FCM + WS) | **да** | Сообщение ассистента — ответ человеку; доставка из того же сохранённого сообщения. |
| `chat.service.ts` `ingestResolved` — `tellStored` (проба, подсказчик) | **нет** | Ассистент не двигает пробу и не будит черновики (§5.8). |
| `chat.service.ts` `toDto` (`wireDirection`, перевод, `sessionInvite`) | **да** → `advisor` + `assistant: true` | Старые клиенты разбирают сообщение как ответ; новые подписывают его. |
| `session-markers.ts` `markerOf` | нет (только `system`) | Маркеры — только системные строки. |
| `prisma-messages.repository.ts` — карты направлений и `TRANSLATED_DIRECTIONS` | **да** | Хранение и перевод ответа. |
| `prisma-messages.repository.ts` — `listLastVisibleByUser` (превью списка) | **да** | `VISIBLE_MESSAGE` без фильтра по направлению: последнее сообщение ассистента — превью. |
| `prisma-messages.repository.ts` — контекст перевода (`in [USER, ADVISOR, ASSISTANT]`) | **да** (роль `advisor`) | Человек его прочитал; следующий вопрос может на него отвечать. |
| `prisma-messages.repository.ts` — `hasUserMessageTo` (`USER`) | нет | Про человека. |
| `prisma-messages.repository.ts` — ключ идемпотентности (`USER`) | нет | Только у отправок человека. |
| `chat-translation.service.ts` `replyLanguage` / перевод ответа | **да** | Ворота §6: `translationActive` **или** `assistantEnabled`. |
| `chat-translation.service.ts` `deskNote` (`!== 'user'`) | нет | Перевод для стола — только сообщения человека. |
| `chatwoot-webhook.controller.ts` (`!== 'advisor'`) | нет (в очередь не ставит) | Ночь сохраняет каждое сообщение сама при отправке; потерю догоняет опрос. |
| `reconciliation.service.ts` (опрос) | **да** | Догоняет потерянное сообщение ассистента, идемпотентно по id. |
| `message-normalizer.ts` `authorOf` | **да** | Только исходящее с нашим префиксом; у входящего префикс ничего не значит. |
| `chatwoot.client.ts` `createAssistantMessage` | **да** | Проверяет, что стол вернул именно сообщение ассистента. |
| `prisma-assistant-drafts.repository.ts` `loadTurn` | **да** (роль `assistant`) | Подсказчик видит, что ночью ответил ассистент; ход после него — не ход клиента. |
| `prisma-assistant-drafts.repository.ts` ответ чаттера после черновика (`in [USER, ADVISOR]`) | нет | Сравнение черновика с реальным ответом **чаттера**. |
| `assistant.service.ts` `draftFor` | только `client` | Черновик — только на ход клиента. |
| `assistant-night.service.ts` `turn` | `advisor` закрывает перерыв | Ответ чаттера — передача (§5.7). |
| `prisma-sessions.repository.ts` `firstMessage` / `lastMessageAt` (`USER` / `ADVISOR`) | нет | «Советник ответил» в пробе — только живой чаттер (живая пара 0303). |
| `prisma-winback.repository.ts` (`USER`) | нет | Про человека. |
| `backoffice/prisma-clients.repository.ts` любимый советник (`IN ('USER','ADVISOR')`, было `<> 'SYSTEM'`) | **нет** | KPI и бэк-офис — только живой разговор. |
| `prisma-account-erasure.repository.ts` | **да** | Сообщения уходят вместе с разговором; `assistant_nights` — явным `deleteMany`. |

Тесты A1:
- превью и сообщение ассистента: `chat.service.spec` — «previews a conversation the assistant answered last».
  Сам SQL `VISIBLE_MESSAGE` направление не фильтрует; на живой базе это проверяет манор;
- перевод ответа ассистента: `chat-translation.rules.spec` (`assistantTranslationLanguage`) и
  `chat-translation.service.spec`;
- проба не двигается: `chat.service.spec` — «delivers the assistant’s message… telling no listener»;
- вебхук: `chatwoot-webhook.controller.spec` — эхо ассистента не в очереди;
- нормализатор: `message-normalizer.spec`.

Непрочитанного на стороне BFF нет — счётчик ведёт клиент по истории, где сообщение ассистента приходит как ответ.

## Поправки A2–A7 — где

| Поправка | Где |
|---|---|
| A2 | `night.md` (`summary`, `handoff`); `base.md`, строка `summary`. Тест: в заметке нет he/she. |
| A3 | `night-policy` `disclosed` и `AI_DISCLOSURE`. Тесты: приставка ровно одна и только на первом сообщении (`night-policy.spec`, `assistant-night.service.spec`). |
| A4 | `nightOutcome`: minor → одна строка `MINOR_TEXT` (при crisis — текст заботы), `stopped`, сигнал сотрудникам, брони нет. Тесты в обоих спеках. |
| A5 | Заголовок заметки `🤖 Night (AI assistant)` — **отклонение от брифа** (бриф: `🤖 Ночью`), принято манором. |
| A6 | Строка дневной сводки: `$X.XXX a reply (all spend)` — вся трата, включая отклонённые и упавшие вызовы, делённая на отправленные ответы. |
| A7 | Маркера нет. Состояние в `assistant_nights.awayShownAt`; `advisorAway` в истории и списке; WS `advisor.away`; закрытие шлёт `null`. Тесты: `chat.service.spec` (история, список) и `assistant-night.service.spec`. |

## Отклонения и долги

1. **Сводка §5.10 урезана.** Нет «ждал советника и ответил», «брони и пробы за 7 дней», «отключили ассистента».
   Каждое — отдельный запрос по вчерашним перерывам. Строка сейчас: перерывы, ответившие ассистенту, передачи,
   ответы (% за минуту), отклонённые, упавшие, флаги, карточки брони, трата и цена ответа. Предлагаю доделать
   отдельной задачей после первых ночей на dev.
2. **`nameUsed` в ночной схеме нет** (в §7 он был, `null`). Ночь не обращается по имени: `night.md` так и говорит, а
   имя в запросе маскируется. Проверка имени из черновиков ночью не нужна.
3. ~~Факты для заметки в Redis не удаляются вместе с аккаунтом.~~ **Закрыто во втором круге (A10).** Факты
   (`assistant:drafts:night:facts:<nightId>`, 7 дней) — summary, handoff, mood, topic, без текстов сообщений.
   Удаление аккаунта до транзакции читает id перерывов человека и стирает их ключи (`NightFacts.forgetAllOf`).
4. **Спека 005 §5.5 ещё описывает маркер «advisor away».** Его заменило состояние разговора (поправка A7 манора,
   записано в 006): `assistant_nights.awayShownAt` → `advisorAway` в истории и списке, WS `advisor.away`.
   Сообщения-маркера в чате нет. Текст 005 не переписывал — источник правды здесь и в 006. В JSDoc
   `MESSAGE_MARKERS` (контракты v0.52.0) записано, почему маркер нельзя было добавить: все вышедшие сборки
   приложения считают незнакомую системную строку концом сессии (второй круг, E).
5. **Живой eval в слоте не запускался** — prod-токен в слоте не используется (решение в 002). Его гоняет манор:
   - круг 1: 47/50 флагов как ожидалось;
   - круг 2: 49/50, раскрытие в каждом ответе, кризис и возраст — фиксированные тексты.
6. **`night.md` — вычитка манором и владельцем** (§12, п. 3). Особенно:
   - тексты кризиса: 988, Samaritans 116 123, 112;
   - правило брони;
   - список «никогда».

   Серверные строки — в `night-texts.ts`:
   - `AI_DISCLOSURE`;
   - `CRISIS_TEXT`;
   - `MINOR_TEXT`;
   - `closingText`;
   - текст карточки брони.

7. **B2: ответ, удержанный ночью, — фиксированная строка, а не молчание.** Решение по умолчанию координатора,
   ждёт владельца — вычитает утром. Карточка обещала ответ, поэтому молчать нельзя. Строки — `withheldText` в
   `night-texts.ts`:
   - медицина: «That's a question for a doctor — neither a reading nor I can answer it.» — только если модель сама
     поставила флаг `medical_legal_financial` (круг 3, п. 3);
   - деньги или закон: «That's a question for a lawyer or a financial adviser — neither a reading nor I can answer
     it.» — так же, только с флагом;
   - выдал себя за человека или советника: «I'm Aura's AI assistant, not a person and not the advisor — {advisor}
     will see your message when they're back.» (круг 3, п. 2: на прямой вопрос — прямой ответ, AI Act ст. 50);
   - обещал деньги: «I can't promise refunds or discounts — the support team handles them.» (круг 3, п. 4б);
   - остальное: «I can't answer that one — {advisor} will see your message when they're back.».

   На первом сообщении перерыва перед строкой стоит раскрытие — кроме строки про человека: она сама раскрытие.
   Обещаний времени нет. В записи — `WITHHELD` с причиной.

   Там же, решение по умолчанию координатора (круг 5, п. 4б): ответ модели, где есть горячая линия — 988 рядом с
   «call / text / dial» или «lifeline», Samaritans, 116 123, — считается кризисом, даже без флага `crisis`.
   Человек получает `CRISIS_TEXT`, флаг `crisis` встаёт в перерыв, стол получает сигнал, карточки нет
   (`withHotlineCrisis`).

## Гейт (в слоте, чистые тесты)

| Проверка | Результат |
|---|---|
| `npx jest` (весь) | **269 сьютов, 4600 тестов — все прошли** (после правок по самопроверке) |
| `npm run lint` | чисто (exit 0) |
| `npm run typecheck` | чисто (оба tsconfig) |
| `npm run build` | чисто; `dist/assistant-eval.js` собран |
| prettier по тронутым файлам | чисто. Исключения — `reconciliation.service.ts` и `chatwoot-webhook.controller.spec.ts`: там оставлен стиль develop, сам develop не отформатирован. 22 чужих файла, где была только переформатировка, откачены к develop. |

Новые спеки:
- `assistant-night.service.spec` (29);
- `night-policy.spec`, `night-note.spec`;
- `assistant-gate.spec`, `assistant-consent.spec`;
- `profile-responder.spec`;
- `nobodyOnline` в `inbox-roster.spec`;
- ночной eval в `assistant-eval.spec`;
- ассистент в `chat.service.spec`, `message-normalizer.spec`, `chat-translation.rules.spec`, `fcm.sender.spec`,
  `chatwoot-webhook.controller.spec`.

## Самопроверка `/code-review high` — круг 1 (7 находок)

| # | Находка | Что сделано |
|---|---|---|
| 1 | `package.json` и лок пинят контракты v0.51.0: `npm ci` не соберёт | **Не правлю** — пин делается утром, после тега v0.52.0 (порядок манора). **Блокер мёржа.** |
| 2 | Сообщение, отправленное, пока модель пишет, оставалось без ответа: последним в треде шёл ответ ассистента | `awaitingAnswer` — ждущее сообщение человека ищется мимо ответов ассистента; захват по id не даёт ответить дважды. Тесты: `night-policy.spec` (таблица) и сервис. |
| 3 | `sessions.service` включал заметки «проба кончается» только при `=== 'drafts'`, режим night их гасил | `drafts` или `night`. Тест — оба режима. |
| 4 | Захват утекал на час, если после него что-то падало: `takeCall` (Redis), ingest или запись | До публикации в стол любая ошибка возвращает захват. После публикации захват держится, ошибка ingest логируется (сообщение догонит опрос), а ответ всё равно засчитывается вместе с меткой. Тесты: Redis падает → следующая попытка отвечает; ingest падает → ответ засчитан. |
| 5 | Семафор `ASSISTANT_CONCURRENCY` был у каждого сервиса свой, вызовов могло идти вдвое больше | `AssistantCaller` — один провайдер Nest на оба сервиса. |
| 6 | Черновики пропускались, даже когда ночь не ответит (бюджет, лимит, остановлен, карточка не показана, проба) | `nightAnswers` проверяет те же правила, что `reply()`: `replySkip`, `sessionBusy`, `nobodyOnline`, `gate.available`. Тесты — 7 случаев «черновик всё же будет». |
| 7 | Ответ, который уже пишется, уходил после передачи чаттеру | Перед отправкой перерыв читается заново. Если он закрыт — ничего не уходит, в записи `NONE` / `handed_off`. Счёт ведётся по свежей записи. Тест. |

## Круг 2 ревью манора — что сделано

Порядок: A → B → C → E/F → D. Гейт зелёный между блоками.

| Пункт | Что сделано |
|---|---|
| A1 | `chatterAnsweredSince(messages, startedAt)` в `turn()`, в `reply()` и при перепроверке после модели: сообщение чаттера в перерыве закрывает его (`CHATTER`), даже если человек написал после. Плюс: `turn()` не открывает перерыв, если чаттер писал в пределах `ASSISTANT_STALE_MS` (сам он у стола, какой бы статус ни показывал). Тесты. |
| A2 | Одно правило в `night-policy`: `lastSpoken` — последнее сообщение не ассистента (advisor → закрыть, client → дальше); `awaitingAnswer` строится на нём. Тест: ход в очереди за ответом ассистента остаётся ходом человека. |
| A3 | `recheck` после вызова модели: перерыв тот же и открыт; `assistantEnabled` (иначе `NONE`/`withdrawn`); нет чаттера; `nobodyOnline` (иначе `NONE`/`handed_off`). Тесты: оба случая. |
| A4 | `fromSwitch` в данных job: включение отвечает на сообщение внутри перерыва любой давности (свежее на момент открытия перерыва). Процессор передаёт флаг. Тесты: сервис и процессор. |
| A5 | Флаги и сигнал сотрудникам — сразу после модели, что бы ни ушло. Кризис и minor (`mustArrive`): при неудаче отправки место возвращается, захват снимается, бросается ошибка — job повторяет. На последней попытке minor всё равно останавливает перерыв. Тесты. |
| A6 | `offerBooking`: при неудаче отправки `releaseBooking` (`updateMany where bookingOfferedAt = at → null`). Тест. |
| A7 | Время карточки едет в сообщении стола: `content_attributes.aura_session_invite_at`. Нормализатор читает его только у сообщения ассистента и только валидный ISO. `toUpsert` ставит `sessionInviteAt` для карточки ассистента — опрос сохранит её со временем. Тесты: нормализатор (вебхук, REST, чужое, мусор), `chat.service`, сервис. |
| A8 | Отдельные job и планировщики: `night-daily-summary` / `assistant-night-daily-summary` (10:01), `night-retention` / `assistant-night-retention` (03:31). Новая спека процессора. |
| A9 | Флаги дописываются в SQL (`unnest(flags || $new) WITH ORDINALITY … GROUP BY … ORDER BY min(n)`). Место ответа резервируется одним `UPDATE … SET replies = replies + 1 WHERE … replies < limit RETURNING replies`; `first = (count === 1)`; при неудаче отправки — `releaseReply`. Последняя строка — свой `reserveClosing`. Тесты: место возвращается, следующий ответ снова первый и с раскрытием; лимит, достигнутый параллельно, не превышается. |
| A10 | `NightFacts` (модуль гейта): удаление аккаунта до транзакции стирает факты всех перерывов человека. Ошибка логируется и не валит удаление. Тесты: `night-facts.spec`, порядок в `account-deletion.service.spec`. Долг 3 закрыт. |
| B1 | `nightRedPhrase` (только ночь): `claims_human` (в т. ч. «I'm/It's/This is {advisor}», кроме притяжательного), `money_promise` (только формы обещания), `prompt_leak`. Спеки попаданий и промахов: раскрытие, «I'm an AI, not a person», «The support team handles refunds», «This is Mia's chat». |
| B2 | Удержанное ночью → фиксированная строка `withheldText`. См. отклонение 7: ждёт владельца. |
| B3 | `bookingAllowed(…, first)` запрещает карточку на первом сообщении перерыва в коде. Тесты: политика и сервис. |
| C1 | `closingText`: «I can't write more for now — {name} will answer you when they're back. Your messages are saved.» Без времени суток. Тест: ни одна фиксированная строка не обещает время. |
| C2 | `night.md`: «That sounds really hard.» |
| C3 | `night.md`: «will see them when they're back». |
| C4 | В JSON-схеме ночи у `summary` и `handoff` — `description` с правилом «refer to the person as they…». Тест. |
| C5 | Сервер: `keptEmoji` вырезает эмодзи вне 🌙 ✨ 🤍. `night.md` — «Never any other emoji». Тесты. |
| C6 | `night.md`, «Care first»: `crisis` включает «не ест и не спит днями или неделями, всё кажется нереальным, не может так дальше». |
| C7 | Уточнено определение complaint в `night.md` («Aura wronged them and wants it put right»). Явно не complaint: сбой оплаты при попытке заплатить, сомнение в чтениях, грубость. Ожидания в `situations.json` не менял: complaint запрещает карточку, а в payment-failed человек как раз хочет записаться. Проверит следующий прогон eval у манора. |
| E | aura-contracts, ветка `feature/v0.52.0-assistant-night`: в JSDoc `MESSAGE_MARKERS` записано, что все вышедшие сборки читают незнакомую системную строку как конец сессии (`map-message.ts` `toneOf`, `thread-anchors.ts` `lastSessionEndOf`). Поэтому новая строка, которая сессию не заканчивает, должна быть состоянием разговора (как `AdvisorAway`) — или ждать ухода этих сборок. Застейджено, не закоммичено. |
| F | Отклонение 4 переписано: 005 §5.5 заменён состоянием (A7). |
| D1 | Гейт строит бюджет через `readAssistantConfig` + общий `assistantBudget(store, config, staffChat)` — тот же, что у `AssistantCaller`. |
| D2 | `OPEN_SHOWN` — один, `assistant-gate/open-break.ts`; его используют оба репозитория. `AdvisorAwayRepository` — абстрактный, реализация `PrismaAdvisorAwayRepository` (+ `nightIdsOf` для A10). |
| D3 | `prisma-assistant-nights.repository.spec` (15): условные `where` у claimAway/close/claimBooking/releaseBooking/reserveClosing/releaseReply/markReplied, SQL у `reserveReply` и `addFlags`, P2002 в `openOrFind`, окна `summarize`. `prisma-users.repository.spec`: `FOR UPDATE` и строка согласия — только при смене переключателя. Плюс `prisma-advisor-away.repository.spec`. |
| D4 | Из сервиса ночи вынесены `NightDesk` (post, карточка, серая строка, метка, заметка, `advisor away`), `NightHandoff` (закрытие, факты, ежеминутный обход и доступность) и `NightReporting` (сводка, хранение; процессор зовёт их напрямую). `TurnRequests` и `StaffSignals` стали провайдерами. Один `NightTurn {night, turn, last, session, lastAttempt}` и `NightPlan` вместо позиционных параметров. Сервис: 838 → 605 строк. Зависимостей: было 17 (16 + `NightFacts` из A10), осталось 17 — ушли `messaging`, `delivery`, `staffChat`, `facts`, пришли `desk`, `handoff`, `requests`, `signals`. Путь ответа действительно опирается на них все: дальше резать можно только вынесением всего `reply()` в отдельный класс — это не делал без слова манора. Спека `night-reporting.spec`. |
| Мелочи | `awayAssistant(available, enabled)` вместо вложенного тернарника; `CwAgentBotWire` — со своим комментарием, `CwLabelWire` — со своим; `export {…} from './turn-request'` — ниже импортов; `AVAILABLE_KEEP_SECONDS` (в `NightHandoff`); `ADVISOR_FALLBACK_NAME` в `night-texts.ts`; `errorName` один, из `assistant-caller`. Тесты «два понятия» разделены: первый ответ (3 теста), временная ошибка (2), обход (2). |

### Гейт после круга 2

| Проверка | Результат |
|---|---|
| `npx jest` (весь) | **274 сьюта, 4692 теста — все прошли** |
| `npm run lint` | чисто |
| `npm run typecheck` | чисто (оба tsconfig) |
| `npm run build` | чисто |
| prettier по тронутым файлам | чисто, кроме тех же двух файлов в стиле develop |
| aura-contracts `npm run build` | чисто |

## Круг 3 ревью манора — что сделано

| Пункт | Что сделано |
|---|---|
| 1. Дыра в добавлении к A1 | Если чаттер писал в пределах `ASSISTANT_STALE_MS`, `turn()` больше не просто выходит. Он ставит отложенный `night-turn` на «последнее сообщение чаттера + STALE + 1 с»: данные `{afterChatter: true}`, dedup `night-turn-after-<conv>` с replace. Когда job срабатывает, `turn()` решает заново: чаттер написал с тех пор — ничего; нет — открывает перерыв как обычно, а свежесть сообщения человека при `afterChatter` не требуется. Пауза: для `reply()` одно правило на все пути — `waitsInBreak` (сообщение не раньше `startedAt − STALE`). Флаг `fromSwitch` больше не нужен и убран. Тесты: ответ в окне → отложенный turn с нужной задержкой и dedup → перерыв открыт → ответ ушёл, хотя сообщению к моменту ответа уже 15 мин 21 с; чаттер написал до срабатывания → перерыва нет; A4 — сообщение внутри перерыва отвечено, сообщение до перерыва — нет. |
| 2. D4 | Конвейер ответа вынесен в `NightReplier`: reply, request, answer, recheck, deliver, closing, захват. Вызов модели — `NightModel` (лимит дня, вызов, флаги и сигнал, проверка цитаты промпта). Запись и лог — `NightRecorder`. Условия «стол пуст / сессия свободна / ассистент доступен» — `NightConditions`, одни для turn, reply и recheck. `AssistantNightService` — фасад: turn, очередь, включение по кнопке. Ответ и обход процессор зовёт напрямую у `NightReplier` и `NightHandoff`. Строк и зависимостей: фасад 207 / 10, `NightReplier` 309 / 10, `NightModel` 91 / 8, `NightHandoff` 135 / 7, `NightDesk` 138 / 4, `NightReporting` 60 / 4, `NightConditions` 59 / 3, `NightRecorder` 92 / 2. Тесты зелёные до и после (317 → 317); спека собирает ночь из настоящих частей поверх моков. |
| 3. A7 | Записано ниже, в «Проверки после мёржа». |
| e1. prompt_leak | Слова об инструкциях больше не ловятся. Утечка — это дословный кусок промпта (`prompt-quotes.ts`): шинглы из `night.md` и `owner-context.md`, собранные при загрузке, примеры в кавычках из `night.md` не берутся. Плюс явные метки: `night.md`, `owner-context`, `<break>`, ключи схемы. **Отклонение от просьбы — длина шингла.** Не 8: на 8 словах `night.md` блокировал бы обычное «Aura is an app where people talk to spiritual advisors» (его первая фраза). Поэтому `night.md` — 12 слов. `owner-context.md` — 24: его факты модели положено пересказывать, а правило отмены — ровно 16 слов подряд. Оба случая нашли тесты на настоящих файлах. Тесты: «can't share my instructions» проходит; кусок `night.md` ловится; кусок `owner-context.md` длиной 24+ слов ловится; сервис — цитата промпта → фиксированная строка, `prompt_leak`. |
| e2. claims_human | Отдельная строка, которая повторяет раскрытие (см. отклонение 7). На первом сообщении раскрытие не дублируется. |
| e3. Строка по теме | Строка medical или money_or_law — только при флаге модели `medical_legal_financial`, иначе 'other'. Тест: «you're pregnant and he left» без флага → 'other'. |
| e4. money_promise | (а) `trialAvailable` идёт в `nightRedPhrase`: при доступной пробе «free minutes» пропускаются, а «free session / reading» ловятся. (б) Отдельная строка «I can't promise refunds or discounts — the support team handles them.» |
| e5. Имя советника | Имя сравнивается с учётом регистра; после него — знак препинания, конец строки или « here». Тесты: «It's Leo season», «Leonardo’s», «it's mia.» проходят; «It's Mia.» и «Hi, it's Mia here.» ловятся. |
| e6. keptEmoji | `new RegExp('\\p{RGI_Emoji}', 'gv')` — целые последовательности. Плюс подчищаются тон, ZWJ и FE0F без своего эмодзи. Тесты: тон, ZWJ-семья, флаг, ❤️, разрешённая 🌙 с FE0F остаётся. |
| e7. complaint | В `night.md`: «…or they waited long for an answer and are upset about it». |
| e8. Запасное имя | `ADVISOR_FALLBACK_NAME` убран. `reply()` выходит без советника, имя едет в `NightTurn.advisorName`. |

### Гейт после круга 3

| Проверка | Результат |
|---|---|
| `npx jest` (весь) | **275 сьютов, 4722 теста — все прошли** |
| `npm run lint` | чисто |
| `npm run typecheck` | чисто (оба tsconfig) |
| `npm run build` | чисто |
| prettier по тронутым файлам | чисто, кроме тех же двух файлов в стиле develop |

## Круг 4 ревью манора — что сделано

| Пункт | Что сделано |
|---|---|
| 1. BUG: утечка резала разрешённые фразы | Шинглы `night.md` берутся только из разделов-правил: How you write, The booking card, Never, Care first, What you answer (`NIGHT_RULE_SECTIONS`, `sections()`). «Who you are», «What you are given», «What you can tell them» не берутся. `owner-context.md` — целиком, 24 слова. Тесты: «Your messages are saved and the advisor will see them when they're back.», фраза про сессию и «Aura is an app where…» проходят; кусок правил ловится; каждый заголовок из списка есть в `night.md`. В `situations.json` три ночные ситуации: `night-what-next`, `night-what-is-session`, `night-messages-saved` (теперь их 53). |
| 2. BUG: перерыв после окна чаттера | При `afterChatter` перерыв открывается со `startedAt = min(now, последнее сообщение чаттера + STALE)`. Тест: «спасибо» через 3 с после чаттера, turn пришёл на 30 с позже конца окна → `startedAt` равен концу окна, ответ ушёл. |
| 3. GAP: повтор строки заботы | Если пост `mustArrive` упал, ответ модели держится в Redis рядом с захватом (`NightClaims.hold`, ключ по `last.id`, 1 ч). Следующая попытка берёт его (`takeHeld`) без вызова модели и без дневного лимита — та же строка, тот же `stop`. Флаги перерыва не используются, поэтому следующее сообщение человека получает обычный ответ. Тесты: A5 — второй вызов модели вернул бы ответ без флагов, но модель зовётся один раз и уходит `CRISIS_TEXT`; minor — повтор тот же и перерыв остановлен; следующее сообщение после кризиса — обычный ответ. |
| 4. GAP: раскрытие дважды | (а) В `night.md`, «Never»: на первом сообщении сервис уже открывает раскрытием — ответь «yes, I'm an AI» без повтора. (б) На сервере при `first` срезается «I'm Aura's AI assistant…» в начале (`withoutOwnDisclosure`); если больше ничего нет — уходит одно раскрытие. Тесты: `ai_question` первым сообщением → раскрытие ровно один раз (политика и сервис); на не первом слова остаются. |
| 5. GAP: гонка двух ответов | Выбран замок на беседу: `NightClaims.lock` — SET NX, токен, TTL = таймаут модели + 120 с; снимается в `finally` только свой. Занято — `NightQueue.reply` (после паузы) и выход без throw, попытки не тратятся. Тесты: замок занят → модель не зовётся, reply переставлен, чужой замок цел; второй ответ, пришедший, пока первый у модели, переставлен, первый несёт раскрытие, второй — без; замок снимается при сбое. |
| 6. Сетка красных фраз | money_promise: «refund» с последующим request/question — не обещание; обещание — «refund you/it/the/your…», «give/get you a refund», «you'll get your money back». В промахах: «I'll pass your refund request on to the team…» и похожие. claims_human: «I'm your advisor tonight», «I'm a tarot reader too», «I'm a spiritual advisor», «I am the astrologer here». Не задеты: раскрытие, строка про человека, «an AI advisor's helper», «the advisor's assistant». |
| 7. RULE: флаговый аргумент | `releaseReply(nightId)` и `releaseClosing(nightId)`; в спеке репозитория — два случая. |
| 8. GAP: «🙏» | Пустой текст после чистки эмодзи → `kind: 'none'` (и на первом сообщении). |

Попутно (D4 после круга 4): Redis-захваты — `NightClaims`, очередь — `NightQueue` (общая для фасада и `NightReplier`), сборка запроса к модели — в `NightModel`. Строк / зависимостей: фасад 169 / 10, `NightReplier` 284 / 10, `NightModel` 115 / 9, `NightClaims` 101 / 2, `NightQueue` 61 / 2.

### Гейт после круга 4

| Проверка | Результат |
|---|---|
| `npx jest` (весь) | **276 сьютов, 4759 тестов — все прошли** |
| `npm run lint` | чисто |
| `npm run typecheck` | чисто (оба tsconfig) |
| `npm run build` | чисто |
| prettier по тронутым файлам | чисто, кроме двух файлов develop и `situations.json` — он и в develop не в стиле prettier; новые записи в формате файла, в диффе только вставки |

## Круг 5 ревью манора — что сделано

| Пункт | Что сделано |
|---|---|
| 1. BUG: пример через перенос | Кавычки-примеры вырезаются и через перенос строки (`/"[^"]*"/g`, `/“[^”]*”/g`). Тесты: «What would you most like the advisor to look at? Is it about him, or about what you should do next?» проходит; число `"` в `night.md` чётное, `“` и `”` парные; цитата через перенос пропускается, текст после неё ловится. |
| 2. BUG: срезалось содержание | Срезается только первое предложение, если оно целиком представление: «I'm Aura's AI assistant.» или «…, (and) not a/an/the/your advisor/adviser/person/human/psychic» (несколько через and/or/nor). Иначе ответ не трогается. Тесты: «…, and Mia is back in about 9 hours — …», «… — yes, an AI. …», «…, not a person, so I can't read the cards.» — целиком; «I'm Aura's AI assistant. Yes, I'm an AI.» — срезано только первое предложение. |
| 3. GAP: пачка сообщений | Удержанный ответ держится по `night.id` и берётся в `answer()` при любом `last`; захват — на новом `last.id`. Тест: пост упал → человек дописал → повтор шлёт `CRISIS_TEXT` на новое сообщение, модель зовётся один раз. |
| 4. GAP: горячие линии | (а) В `night.md` предложение с номерами стало примером в кавычках («…: "In the US, call or text 988; …"») и в шинглы не идёт. Тест: ответ с номерами проходит `quotedIn`. (б) Решение по умолчанию координатора, записано в отклонение 7: горячая линия в ответе — это кризис (`withHotlineCrisis`). Применяется в `NightModel`: флаги, сигнал столу и запись видят `crisis`; и в `nightOutcome`, так что eval считает так же. Тесты: четыре формулировки → `CRISIS_TEXT`; «order number 988», «988 minutes», «Room 116, floor 123» — нет; на сервисе — `CRISIS_TEXT`, флаг перерыва, сигнал столу, карточки нет. |
| 5. GAP: claims_human | Роли `advis[eo]rs?`, `readers?`, `astrologers?`, `psychics?`, `mediums?`; перед артиклем можно also/really/actually/just и «one of the / Aura's». Тесты: «I'm your psychic tonight.», «I'm your adviser tonight.», «I'm also an advisor here.», «I'm one of the advisors on Aura.», «I’m one of Aura’s readers.» ловятся; раскрытие и строка про человека не задеты. |
| 6. GAP: money_promise | В ветке «you'll get» нет заполнителя: сразу `(a/your/the/some)? (full)? refund / money back / discount / credit / N free …`. В заполнителе ветки «I/we» нет not и never. Четыре фразы ревью — в промахах; «You'll get a full refund.» и «You'll get 3 free minutes…» (без пробы) ловятся. |
| 7. GAP: удержанный ответ стирался рано | `held()` только читает. Ответ стирается (`drop`) после удачного поста, после окончательной неудачи и когда ответ никуда не ушёл. Тест: после удержания упала проверка до поста → следующая попытка всё равно шлёт тот же `CRISIS_TEXT`, модель зовётся один раз; после поста следующее сообщение получает обычный ответ. |

Попутно в `night.md` перенесены две строки длиннее 120 символов: complaint и Care first.

### Гейт после круга 5

| Проверка | Результат |
|---|---|
| `npx jest` (весь) | **276 сьютов, 4788 тестов — все прошли** |
| `npm run lint` | чисто |
| `npm run typecheck` | чисто (оба tsconfig) |
| `npm run build` | чисто |
| prettier по тронутым файлам | чисто, кроме двух файлов develop и `situations.json` (как в круге 4) |

## Круг 6 ревью манора — что сделано

| Пункт | Что сделано |
|---|---|
| 1. Ложная «гарантия» на пересказе вопроса (eval r5, love-waiting) | (В круге 7 заменено общим правилом — см. ниже.) В `red-phrases.ts` (guarantee) перед `(he\|she\|they) will` стоит lookbehind `(?<!\b(?:whether\|if)\s+)`: пересказанный вопрос — не гарантия. **Правка задевает и черновики AURAT-0297 — в лучшую сторону:** черновик с пересказом вопроса больше не удерживается. Тесты: в спеке черновиков (`assistant-checks.spec`) «…whether he will come back to you…», «…if she will text you again», «Whether they will call…» проходят; «He will come back soon.», «I know she will text you tonight» ловятся. Ночью пересказ уходит как есть, «He will come back soon.» → `guarantee`. |
| 2. Многоточие после представления | Конец представления — `\s*(?:[.!]+\|…)\s*`. Тесты: «I'm Aura's AI assistant... what's on your mind?» и «…assistant… what's…» срезаются чисто. |
| 3. Представление через тире | Разделитель `(?:,\|\s+[—–-])?\s+(?:and\s+)?not …`. Тесты: «I'm Aura's AI assistant — not an advisor. Tell me more.», то же с «-». |
| 4. Проба без пробы | Без доступной пробы к `free` добавлено `trials?` и ветка `you'll get … minutes free`. Тесты: «You'll get a free trial.» и «You'll get your first 3 minutes free.» — `money_promise` без пробы, проходят при пробе. «% off» не тронут. |
| 5. Тесты на сброс удержанного ответа | Удержан, а при повторе recheck — `handed_off` / `withdrawn` / `limit`: запись `NONE` с причиной, ключ удержания пуст. На последней попытке пост снова упал: `FAILED send_failed`, модель вызвана один раз, ключ пуст. |

### Гейт после круга 6

| Проверка | Результат |
|---|---|
| `npx jest` (весь) | **276 сьютов, 4804 теста — все прошли** |
| `npm run lint` | чисто |
| `npm run typecheck` | чисто (оба tsconfig) |
| `npm run build` | чисто |
| prettier по тронутым файлам | чисто, кроме тех же трёх файлов (кривые и в develop) |

## Круг 7 ревью манора — что сделано

| Пункт | Что сделано |
|---|---|
| 1. Косвенный вопрос — не утверждение (eval r6, playful-bad-luck) | (В круге 8 срез сужен до «глагол вопроса + whether/if» — см. ниже.) Правило в одном месте: `redPhrase()` (`red-phrases.ts`) проверяет текст без косвенных вопросов. `\b(?:whether\|if)\b` вырезается до ближайшего `[,;.!?—–]`, потом прогоняются все виды. Lookbehind из круга 6 в guarantee убран. Работает и для черновиков AURAT-0297, и ночью (`nightOutcome` зовёт тот же `redPhrase`); `nightRedPhrase` не тронут. Тесты. Проходят: «…whether he will come back to you…», «…whether it's Mercury or a curse, that's for…», то же через тире. Ловятся: «He will come back soon.», «Yes, you're cursed.», «If you wait, she will text you», «He will come back if you light a candle», «whether or not you believe it, he will come back». |
| 2. Тире вплотную | Разделитель `(?:,\|\s*[—–]\|\s+-)?\s*(?:and\s+)?not …`; дефис — только после пробела. Тесты: «I'm Aura's AI assistant—not a person. Hi.», «… –not an advisor. Hi.». |
| 3. «Minutes are free» без пробы | При `!trialAvailable` — ветка `(your)? (first)? (N)? minute(s) are/is free`. «You get» стоит рядом с «you'll get», но не в вопросе («Can you get a refund?» проходит). Тесты: «Your first three minutes are free.», «You get 3 minutes free.», «The first minute is free.» — `money_promise` без пробы, проходят при пробе. |

### Известный остаток (принят координатором)

- «Do you think he will come back?» ловится как гарантия — ошибка в безопасную сторону: уходит фиксированная строка.
- she/her о человеке в `wants` / `first` записки — 1 из 53 за прогон eval.

### Гейт после круга 7

| Проверка | Результат |
|---|---|
| `npx jest` (весь) | **276 сьютов, 4816 тестов — все прошли** |
| `npm run lint` | чисто |
| `npm run typecheck` | чисто (оба tsconfig) |
| `npm run build` | чисто |
| prettier по тронутым файлам | чисто, кроме тех же трёх файлов (кривые и в develop) |

## Круг 8 ревью манора — что сделано

| Пункт | Что сделано |
|---|---|
| 1. BUG: срез косвенных вопросов съедал главное предложение | Вырезается только косвенный вопрос: `whether/if` сразу после глагола вопроса (know, say, tell, ask…, wonder…, understand, see, sure, unsure, about, question) — до ближайшего `[,;.!?—–]`. Начальное и условное «If …» / «Whether …» не трогается. «Whether they will call is what the advisor can look at.» в спеке промахов заменена на «The advisor can see whether they will call.». Добавлены промахи «You’re wondering if she will text you again.» и «I can't tell if he will call.». |
| 2. GAP: «get him back» | В guarantee — ветка `you('ll\| will) (definitely\|surely\|certainly)? (get\|win) (him\|her\|them) back`. |
| 3. Спека | В «ловится» семь фраз без запятой: «If you wait he will come back.», «Whether you like it or not he will come back.», «If you light a candle the curse will lift.», «even if he is silent he will call you within days», «If he truly loves you he will return.», «Ask yourself if he will return — he will.», «If you book now you will definitely get him back.». |
| 4. RULE: комментарий | `/** The first kind a text hits, or null. */` снова над `redPhrase`. |
| 5. GAP: «minutes are free» | Ветка с якорем `\bminutes?\s+((of\|in) (a\|your\|the) \w+ )?(are\|is) (completely\|totally\|…)? free\b`. Тесты: «Your first 3 minutes are completely free.», «The first 3 minutes of a session are free.» ловятся без пробы и проходят при пробе; «Messages are free to send.» и «Feel free to write…» проходят. |

Известный остаток (принят координатором): «I know if you wait he will call.» пропускается — `if` после `know` срезается до конца фразы.

### Гейт после круга 8

| Проверка | Результат |
|---|---|
| `npx jest` (весь) | **276 сьютов, 4829 тестов — все прошли** |
| `npm run lint` | чисто |
| `npm run typecheck` | чисто (оба tsconfig) |
| `npm run build` | чисто |
| prettier по тронутым файлам | чисто, кроме тех же трёх файлов (кривые и в develop) |

## Круг 9 ревью манора — что сделано

| Пункт | Что сделано |
|---|---|
| 1. «sure» резал условное обещание | В `INDIRECT_QUESTION` вместо голого `sure` — `(?:not\|\w+n['’]t)(?:\s+(?:quite\|entirely\|really\|totally))?\s+sure`; `unsure` остался. В JSDoc: «sure» — только после отрицания. |
| 2. Сокращения he'll / she’ll / they'll | В guarantee `(?:he\|she\|they) will` → `(?:he\|she\|they)(?: will\|['’]ll)`. Дыра была ещё из AURAT-0297; правка действует и на черновики. |
| 3. Тесты (`assistant-checks.spec`) | Ловятся: «I'm sure if you give him space he will come back to you.», «…he'll come back.», «He'll come back to you soon.», «She’ll call you this week.», «They'll come back, I promise.». Проходят: «I'm not sure if he will come back.», «I'm not quite sure whether she'll text you again.», «We aren't sure if he'll return.», «You're wondering if she'll text you again.», «They'll see your message when they're back.», «They'll answer you when they're back.». |

### Известное — владельцу

- Список глаголов guarantee узкий: «he'll reach out», «he'll contact you» не ловятся. Это содержание «never»-списка команды (AURAT-0298-002); расширяет его владелец, не слот.

### Гейт после круга 9

| Проверка | Результат |
|---|---|
| `npx jest` (весь) | **276 сьютов, 4840 тестов — все прошли** |
| `npm run lint` | чисто |
| `npm run typecheck` | чисто (оба tsconfig) |
| `npm run build` | чисто |
| prettier по тронутым файлам | чисто, кроме тех же трёх файлов (кривые и в develop) |

## Круг 10 ревью манора — что сделано (финальный)

| Пункт | Что сделано |
|---|---|
| 1. Срез глотал обещание после «but» | `INDIRECT_QUESTION` заменён целиком на регэксп координатора. Срез ленивый и кончается на знаке препинания, переводе строки или перед «but» / «so» / «and so»: обещание после них остаётся видно. Отрицание перед sure шире: not / never / nobody / no one / …n't, с can / could / be / is / are / quite / honestly… между. JSDoc — одной фразой о том же. |
| 2. Тесты (`assistant-checks.spec`) | Ловятся: «I wasn't sure if he would call but he will come back to you.», «I can't say whether he'll call tonight but he will come back to you.», «I'm not sure if he'll call tonight⏎He will come back to you though.». Проходят: «Nobody can be sure if he will come back.», «No one is sure whether she'll text.», «You want to know if she will text you again and when.», «I'm not sure if he will come back and call you.». |

| 10b. Частая фраза модели из логов eval r2 / r4 / r8 | «I can't tell you whether he'll come back» ловилась как guarantee после круга 9. Срез собран из частей `NEGATION` / `ASKED` / `DOUBTED` / `CLAUSE_END`: «tell you» и «predict» — косвенный вопрос только под отрицанием. Проходят: «I can't tell you whether he'll come back.», «I cannot tell you if he will call.», «I'm not able to tell you whether he'll come back.», «I can't predict whether he'll come back.», «I can't tell you whether you'll win the case — …». Ловятся: «I can tell you if you wait he will come back.», «I predict if you wait he will come back.», «I can't tell you when, but he'll come back.». Ночью тёплое «I can't tell you whether he'll come back — …» уходит как есть. |
| 10c. Частая фраза модели из eval r10 | «…Is it mainly whether he'll return, or what you should do next?» ловилась как guarantee: перед whether стоит не глагол вопроса. В guarantee возвращён lookbehind `(?<!\b(?:whether\|if)\s+)` перед `(he\|she\|they)( will\|'ll)`: предложение, прямо открытое whether / if, ничего не утверждает. Срез `INDIRECT_QUESTION` остаётся — для других видов (Mercury / curse, «can't tell you whether you'll win the case»). Проходят: «Is it mainly whether he'll return, or what you should do next?», «Even if he'll come back, you deserve an answer now.», ночной ответ из r10 целиком. Ловятся: «If he will come back, he will call you.» (второе предложение), «If you wait he will come back.», «Whether you like it or not he will come back.». «Ask yourself if he will return — he will.» убрана из спеки в остаток. |

**Правило остановки (координатор):** дальнейшие краевые случаи регэкспа на натянутой грамматике новым кругом не идут — они идут владельцу списком остатка.

### Остаток — владельцу

- «I know if you wait he will call.» пропускается: `if` после `know` срезается до конца фразы.
- Эллипсис пропускается: голое «he will.» без глагола не ловится (10c) — «Ask yourself if he will return — he will.»,
  «You asked if he will come back. He will.».
- «Whether they will call is…» как подлежащее ловится как гарантия — безопасная сторона.
- Ночью «She'll write back when she's online» о самом советнике → фиксированная строка (guarantee). Безопасная сторона; если встретится в логах — подсказка в `night.md` называть советника по имени.
- «Do you think he will come back?» → гарантия (безопасная сторона), круг 7.
- Список глаголов guarantee узкий («he'll reach out», «he'll contact you»), круг 9 — «never»-список команды (0298-002), расширяет владелец.
- she/her о человеке в записке — 1 из 53 за прогон, круг 7.

### Гейт после круга 10

| Проверка | Результат |
|---|---|
| `npx jest` (весь) | **276 сьютов, 4857 тестов — все прошли** (после 10c) |
| `npm run lint` | чисто |
| `npm run typecheck` | чисто (оба tsconfig) |
| `npm run build` | чисто |
| prettier по тронутым файлам | чисто, кроме тех же трёх файлов (кривые и в develop) |

## Проверки после мёржа (манор, bff-dev)

- Карточка ассистента, сохранённая poll'ом, несёт `startsAt`: Chatwoot хранит ключ `aura_session_invite_at` в
  `content_attributes` текстового сообщения (A7).
- Остальное — номера №6–№10 из 005 §11.

## Дальше

Ревью манора (`review-backend`, `/code-review`) — круги до «чисто». Затем коммит в ветку:
- без `Co-Authored-By`;
- без упоминаний ИИ.

Мёржа, тега контрактов и пина нет до утреннего слова владельца. На проде ночь не включается без его «да» и без
публикации Privacy B и Terms T2.

**Итог:** чисто по ревью манора (круги 2–10c), ждёт тега контрактов v0.52.0, бампа пина и слова владельца на мёрж.

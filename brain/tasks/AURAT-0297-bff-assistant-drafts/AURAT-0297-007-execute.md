# AURAT-0297-007 — Сделано: ассистент-подсказчик в BFF

Дата: 2026-12-17. Слот `slave-1`, ветка `feature/AURAT-0297-bff-assistant-drafts` (от develop `0016527`).
Всё лежит в индексе (`git add -A`), **не закоммичено** — ждёт ревью.

## Проверки в слоте

- `npx tsc --noEmit` — чисто.
- `eslint` по всем изменённым файлам — чисто.
- `jest` целиком — **261 набор, 4335 тестов, все зелёные**.
- `nest build` — собирается; файлы знаний и `eval/situations.json` попадают в `dist/modules/assistant/knowledge/`.
- `prettier` — только по файлам, которые на develop были чистыми (перенесённые из перевода файлы и так были
  не по prettier; их не форматировал, чтобы перенос читался как перенос).

## Что сделано (93 файла, +5027 / −466)

### 1. Общий слой Claude — `src/modules/llm/` (спека §1, решение 1)

- Перенесено из `translation` с сохранением истории (`git mv`):
  - клиент, повторы, ошибки, thinking, цены;
  - семафор, бюджет (`SpendBudget`), предохранитель (`ProviderBreaker`), хранилище и сигналы.
- Новое:
  - `LlmModule` — один клиент SDK (`ClaudeClient`) на перевод и ассистента;
  - `llm-error.ts`: `LlmUnavailableError` — переименование в ~21 файле, без алиаса;
  - `llm-settings.ts`;
  - `claude-send.ts` — общий вызов с повторами и чтение текстового блока ответа; перевод тоже на нём.
- Ключи Redis перевода прежние (`translation:<profile>:…`), подписи сигналов перевода прежние. Тесты охраны
  гоняются на профиле `translation:campaign`.
- `prices.ts`: чтение кэша Sonnet 5.5 — $0.10 (было $0.20).

### 2. Модуль `src/modules/assistant/`

| Файл | Что |
|---|---|
| `assistant.port.ts` | абстрактный `Assistant`, запрос и ответ — наши типы |
| `claude/claude.assistant.ts` | адаптер: `json_schema`, запасная модель сервера, учёт стоимости, кэш знаний на 1 ч на последнем блоке `system` |
| `fake.assistant.ts`, `disabled.assistant.ts` | `fake` — для локального стека и тестов (на проде запрещён схемой env), `off` |
| `knowledge.ts` + `knowledge/*.md` | `base.md` — мой текст (роль, формат ответа, «никогда», флаги, сессии); `rules` / `style` / `owner-context` / `examples` — заглушки `<!-- STUB -->` до `AURAT-0298`. Версия знаний — 12 знаков sha256, пишется в каждую запись и в лог старта |
| `assistant-request.ts` | переменная часть промпта: персона, первое слово имени, язык, местное время, факты, 20 сообщений |
| `assistant-scrub.ts` | маскировка почт, телефонов, ссылок; даты (дата рождения) остаются |
| `draft-review.ts`, `red-phrases.ts` | проверка имени и языка (всегда `en`), красные фразы → черновик скрыт, `crisis` / `minor` → без приглашения |
| `assistant-note.ts` | заметка в стол (формат §9) и «Draft withheld» |
| `assistant-signals.ts` | сигналы с нейтральными заголовками (поправка 2) |
| `fingerprint.ts` | отпечаток (хэши словесных триграмм), оценка `AS_IS` / `EDITED` / `MISSED` |
| `assistant-summary.ts` | строка дня в чат сотрудников |
| `assistant-drafts.repository.ts` + Prisma | чтение разговора одним запросом, записи `assistant_drafts` |
| `assistant.service.ts` | решение «писать ли», факты, охрана, запись, заметка, сигналы, оценка, сводка, чистка |
| `eval/assistant-eval.ts` + `src/assistant-eval.ts` | прогон ситуаций: `npm run assistant:eval -- --models … --out …` (на сервере — `node dist/assistant-eval.js`) |

### 3. Очередь, задачи, подключение

- Очередь `assistant`, задачи:
  - `draft` — дебаунс по разговору, пауза `ASSISTANT_PAUSE_SECONDS`;
  - `score` — через 10 мин после ответа чаттера;
  - `daily-summary` — 10:00 по `STAFF_TIME_ZONE`;
  - `retention` — 03:30, удаляет записи старше 90 дней.
- `AssistantProcessor` тонкий, конкурентность — `ASSISTANT_CONCURRENCY`. `AssistantScheduler`.
- `AssistantModule` подключён в `AppModule` и `JobsModule`.

### 4. Сессии (спека §8, §14)

- `session-facts.ts`: `sessionFacts()` — состояния `none` / `scheduled` / `waiting` / `running` / `ended`
  (<2 ч; `counted` — минуты шли).
- `SessionsService.factsFor(conversationId, user)` — факты и «доступна ли проба». Это фасад, который в спеке назван
  `sessionFactsFor`.
- Новый метод репозитория: `findLastFinishedByConversation`.
- Задача `trial-ending-note`:
  - ставится рядом с `ending-push` (старт отсчёта в `advanceTrial` и перестановка в `sweepDue`) — только для пробы
    и только при `ASSISTANT_MODE=drafts`;
  - за 30 с до конца пишет в стол «⏳ Free trial ends in 30 s — offer to continue…»;
  - не пишет, если проба уже не та: кончилась, продлена в платную, другой конец, ещё ждёт или режим выключен.

### 5. Данные

- Prisma: модель `AssistantDraft` (`assistant_drafts`), перечисления `AssistantDraftOutcome` и
  `AssistantDraftVerdict`. Текстов нет.
- Миграция `20261217180000_assistant_drafts`.
- Удаление вместе с аккаунтом: каскад от разговора плюс явный шаг в `prisma-account-erasure.repository.ts`
  (поправка 3).

### 6. Настройки

- `env.schema.ts`: `ASSISTANT_*` по спеке §3. `drafts` без провайдера — ошибка; `claude` требует модель, бюджет и
  ключ; `fake` на проде запрещён.
- `.env.example`, `deploy/env/bff.env.example` — блок «Chat assistant».
- `nest-cli.json` — `assets` для `modules/assistant/knowledge/**/*`.

## Названные константы (поправка 3)

- `ASSISTANT_DRAFT_RETENTION_DAYS = 90` — константа в `assistant-config.ts`, не env. Чистка — ежедневная задача
  `retention`.
- Отпечаток в Redis — `ASSISTANT_FINGERPRINT_SECONDS` = 24 ч.
- Сигнал — не чаще раза в 6 ч на пару (разговор, вид): `ASSISTANT_SIGNAL_EVERY_SECONDS`.
- Оценка — через 10 мин после ответа чаттера: `ASSISTANT_SCORE_DELAY_MS`.
- Свежесть сообщения — 15 мин: `ASSISTANT_STALE_MS`.
- Контекст — 20 сообщений: `ASSISTANT_CONTEXT_MESSAGES`.

## Отклонения от спеки — сообщаю манору

1. **Условие черновика — `translationActive(user)`** (поправка 1): действующее согласие И «Translate my chat».
   Черновик всегда по-английски, проверка языка ждёт `en`. Факт «перевод включён» модели больше не передаю —
   он всегда «да».
2. **Мера оценки — «доля триграмм черновика, найденных в ответе», а не симметричный Жаккар.** Чаттер должен
   вписать видение вместо `[your reading here]`. При Жаккаре длинное видение, добавленное к черновику, отправленному
   как есть, опускало бы его в «с правкой» или «мимо». Пороги прежние: ≥ 0.8 — как есть, ≥ 0.4 — с правкой.
   Тексты по-прежнему не хранятся.
3. **В заметке есть строка `↳ <summary>`** (одна строка модели «что человек хочет»): поле ответа было в спеке
   (§6), а в образце заметки (§9) места ему не нашлось. Без имени — так велит `base.md`.
4. **Заметка о скрытом черновике** — `🤖 Draft withheld (AI) · <вид> — write this one yourself`, под ней строка `⚑`
   с флагами: кризис виден чаттеру и при скрытом черновике.
5. **Миграция написана руками.** `prisma migrate diff` в слоте падает с пустой ошибкой Schema engine даже с
   `--from-empty`. Сверить на dev: `prisma migrate deploy` и `prisma migrate diff` против живой базы.
6. **Повторы задачи `draft`.** Повторяются только сбой вызова и недоступный Redis. Бюджет, предохранитель, отказ
   модели и последняя попытка пишут запись `FAILED` с причиной. Повтор одного сообщения не даёт второй заметки:
   Redis-заявка на сообщение и уникальный `triggerMessageId`.
7. **Не дошедшая заметка не повторяется.** Если стол не принял заметку, это пишется в лог, задача не повторяется:
   модель уже оплачена.
8. **Ситуации для прогона** — 3 мои заглушки (`"stub": true`) до 50 из `AURAT-0298`. Отчёт прогона это помечает.
9. **Выжимки стиля нет** (решение 7). В строке `AURAT-0297` таблицы задач `AURAF-0026` она упомянута — поправить
   строку манору.
10. **Маскировка** не трогает даты вида `12.03.1990`: дата рождения нужна для гадания.

## Как включить на dev (манору)

1. Положить знания `AURAT-0298` в `src/modules/assistant/knowledge/` и убрать `<!-- STUB -->`. С заглушками и
   `ASSISTANT_PROVIDER=claude` сервис не стартует — проверено тестом.
2. Задать переменные:
   - `ASSISTANT_MODE=drafts`
   - `ASSISTANT_PROVIDER=claude`
   - `ASSISTANT_MODEL=claude-sonnet-5-5`
   - `ASSISTANT_MONTHLY_BUDGET_USD=60`
3. Проверки — спека §17. Прогон ситуаций:
   `node dist/assistant-eval.js --models claude-sonnet-5-5,claude-opus-5-5 --out eval.md`.

## Открыто

- Знания и 50 ситуаций — `AURAT-0298`.
- Прод — только после Privacy (`AURAT-0299`) и слова владельца.
- `AURAT-0303`. Скорее всего, ничего добавлять не придётся:
  - «ждёт человека» — проба ACTIVE без старта отсчёта, `isWaitingTrial` её уже ловит → `waiting`, черновик
    пишется;
  - `away` — `counted` истинно только для `USED`, так что `away` будет `counted: false`.

  Кто мёржится вторым, сверяет это в `session-facts.ts` / `session-facts.spec.ts`.

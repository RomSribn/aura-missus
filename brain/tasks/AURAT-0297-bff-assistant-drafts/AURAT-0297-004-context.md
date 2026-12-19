# AURAT-0297-004 — Контекст

Дата: 2026-12-17. Код — develop `0016527` (slave-1). Источники: `AURAF-0026`, `AURAT-0298-001/002`, `AURAT-0303-001`,
код BFF, справочник цен Claude API (platform.claude.com/docs/en/about-claude/pricing, 17.12).

## Что есть в коде и переиспользуется

- **Модуль перевода** (`src/modules/translation`): порт `Translator`, адаптер `claude/*` — клиент SDK
  (`claudeMessages`, `maxRetries: 0`), свои повторы (`claude-retry.ts`), классификация ошибок (`claude-errors.ts`),
  thinking по моделям (`claude-thinking.ts`), цены (`prices.ts`, `responseCost` с `iterations` и запасной моделью).
  `TranslationService` даёт на профиль семафор, месячный бюджет (Redis `translation:<profile>:spend:<период>`,
  сигналы 80 % / 100 %), предохранитель (`translation:<profile>:breaker*`), сигналы в чат сотрудников. Один клиент
  SDK на все профили перевода. Ошибка — `TranslationUnavailableError` (используется в 17 файлах).
- **Крючок «сообщение сохранено»** — `ChatService.onMessageStored(listener)` (`chat.service.ts:94`), зовётся на всех
  трёх путях (отправка из приложения, вебхук, сверка), только для USER и ADVISOR, после вставки. Передаёт только
  `conversationId`. Его же слушает `SessionsService` (старт отсчёта пробы) — это место меняет `AURAT-0303`.
- **Сообщения человека не идут через вебхук**: они сохраняются в `ChatService.sendMessage` и сверкой; вебхук берёт
  только ответы чаттера (`chatwoot-webhook.controller.ts:109`). Бриф п. 3 («путь вебхука») — уточняю: крючок выше.
- **Английский текст стола не хранится**; у вложений нет подписей. Модели уходит текст как его написал человек
  (Sonnet читает любой язык), у вложения — метка вида `[photo]`.
- **Согласие на чат** — поля `User.chatConsentVersion` / `chatConsentGivenAt`; сервиса нет, проверка
  `chatConsentVersion === CHAT_CONSENT_VERSION`.
- **Сессии и проба**: `SessionsRepository.findActiveByConversation`, `findWaitingTrial`; `TrialState` и
  `isWaitingTrial` в `trial-policy.ts`; конец — `finishIfDue` / `finishEarly`, задачи очереди `sessions`
  (`ending-push-<id>-<endsAt>` за 2 мин, ставится в `advanceTrial` при старте отсчёта и переставляется в `sweepDue`).
  `trialAvailableTo(user)` — приватный метод `SessionsService`.
- **Ростер**: `InboxRoster.anyoneOnline()`; «когда ближайшая смена» — метода нет, есть `poolHours(from, to)`.
- **Заметки**: `ChatwootMessagingPort.postPrivateNote(conversationId, content, { mentionAssignee })`; ссылка на
  разговор — `deskConversationUrl(conversationId)`; формат «About the client» — `desk-client-note.ts`.
- **Чат сотрудников**: `StaffChatPort.post({ headline, lines, link })`, `null` без Telegram; «один раз» — Redis
  `SET NX EX` (`TranslationBudget.once`), `postQuietly`.
- **Персона**: `Advisor.name`, `gender`, `tagline`, `bio`, `specialties`, `priceMinorPerMinute`; поля «тон» нет.
  Длины блоков — `SESSION_BLOCK_MINUTES`, `TRIAL_SESSION_MINUTES`.
- **Человек**: `displayName`, `chatLanguage`, `timeZone`; **пола нет**.
- **Бэк-офис**: страницы расходов перевода нет; образец страницы отчёта — `backoffice-signups.controller.ts`.
- **CLI**: образец — `desk-setup.ts` + `OperatorCliModule`, на проде `node dist/<имя>.js`.
- **Очереди**: BullMQ 5.80 — есть `deduplication` с `extend`/`replace` (режим «дебаунс»): пауза ~30 с после
  последнего сообщения пачки делается штатно.
- **Версии**: `@anthropic-ai/sdk` 1.6.0, Nest 11, Prisma 7.8, zod 3.25.

## Цены (бриф п. 11) — проверено

Справочник Claude API, 17.12: чтение кэша Sonnet 5.5 — **$0.10/MTok** (0.05× от входа), Opus 5.5 — $0.20. В
`prices.ts` у Sonnet 5.5 стоит $0.20 — ошибка в нашу пользу (переплачиваем в учёте), правится на $0.10. Остальные
строки таблицы совпадают.

## Пересечения с AURAT-0303 (slave-2)

1. Факты о пробе для черновика и пометок: `0303` добавляет состояние «ждёт человека» (`trial.waitingFor`) — читаю
   пробу через одну функцию-фасад, второй по мёржу добавляет туда новое состояние.
2. Пометка «за 30 с до конца пробы» ставится там же, где `ending-push` (старт отсчёта в `advanceTrial`, `sweepDue`), —
   а момент старта меняет `0303`.
3. `onMessageStored` не трогаю (сигнатуру не расширяю), чтобы не конфликтовать со слушателем пробы.

## Противоречия

- Бриф п. 3 «путь вебхука» — сообщения человека по вебхуку не приходят; крючок — `onMessageStored` (выше).
- Бриф п. 4 «английский текст стола» — не хранится; модели уходит исходный текст.
- Правило стиля 4 «язык — язык человека» vs бриф п. 5 «черновик по-английски»: при включённом переводе ответов чаттер
  пишет по-английски, иначе — на языке человека. Решается в спеке.
- Пол человека нигде не записан — проверка пола только по разговору (см. спеку).

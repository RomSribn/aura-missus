# AURAT-0302-005 — Спека: приложение — карточка «не в сети», согласие на ИИ-ассистента, его сообщения

Дата: 2026-12-18 (ночь). Пишет слот `aura-app-manor` slave-2. Основа — `AURAF-0026`, серверная спека `AURAT-0300-005`
§8–9 + `006`, контракты v0.52.0 (`8afb63e`). Одобряет манор по слову владельца «доделай бота»; новые продуктовые
решения — §10, с пометкой **«рекомендую»**.

Android; iOS — вместе с `AURAT-0190`. Только `src/` → по воздуху после мёржа. Нативного нет.

---

## 1. Как это выглядит

1. Ночь, человек пишет Mia. Под его сообщением — **карточка «не в сети»** (по центру треда, белая, как записки
   `NoteCard`, со значком `moon`):
   - **Mia · not online right now** (имя стоит отдельно — правило переводов про падежи и род);
   - `Back around 14:00.` — `backAt` в поясе устройства, 24 ч (`formatClockTime`). Не сегодня → `Back around
     Tue, 14:00.` (`weekdayLabel` short). `backAt: null` — строки нет;
   - `Your message is saved and will be answered first thing.` (без «she/they» — пол советника приложение не знает);
   - кнопка **Ask Aura's AI assistant** (teal, белый на `tealStrong`) и под ней мелкая строка согласия — остаток
     текста `assistant-v1.away_card`.
2. Нажал → `PATCH /v1/me/chat-settings` `{ assistantEnabled: true, assistantConsent: { version: 'assistant-v1',
   language: <язык на экране>, source: 'away_card' } }`. Пока идёт — кнопка занята. 200 → кнопки нет, вместо неё
   строка `Aura's AI assistant will reply in a moment.`
3. Ответ ассистента — **свой пузырь**: над пузырём подпись `Aura's AI assistant` (видна всегда), пузырь нейтральный
   (`paper2` + обводка `line2`, текст `ink`), вместо портрета персоны — круг 28 с `sparkle`. Перевод — как у советника
   (пометка «переведено», оригинал по нажатию). Первая фраза «I'm Aura's AI assistant, not an advisor.» — от сервера,
   клиент её не трогает.
4. Карточка брони от ассистента — та же карточка приглашения, но с подписью ассистента и его кругом вместо портрета;
   «Book» открывает быстрый лист брони, который предвыбирает первый свободный слот **не раньше `startsAt`** (и не
   «сейчас», пока `startsAt` в будущем).
5. Превью на Home («Continue your chat») и в Chats: `Aura's AI assistant: ‹текст›`. Превью карточки «не в сети»:
   `— Not online right now`.
6. Профиль: переключатель **Aura's AI assistant when advisors are away** + строка согласия `assistant-v1.profile`.
7. Пуш ответа ассистента (фон): заголовок `Aura's AI assistant`, текст `New message`, нажатие — тот же тред.

---

## 2. Модель сообщения (`features/chat`)

- `ChatMessage.assistant?: true` — из `dto.assistant === true`. `from` остаётся `'advisor'`: непрочитанное,
  перевод, прыжок к новому уже работают по нему (A1 сервера: тред, превью, непрочитанное — «включить»).
- `ChatMessage.away?: AdvisorAwayView` (`{ backAt: string | null; assistant: boolean }`) — только у маркера
  `advisor_away`; `from: 'system'`, **без `tone` и без `marker`**. `advisorAway` не прочитан (`.catch`) →
  `{ backAt: null, assistant: false }`: карточка без времени и без кнопки (так велит контракт).
- `markerOf`: `advisor_away` не сессионный маркер (`MARKER_BY_NAME` — без него).
- **Конец сессии — только по известному маркеру** (`use-chat-thread` `lastSessionEnd`): `finished` /
  `trialUnanswered`. Сейчас это «любая системная строка с тоном `muted`», и неизвестный будущий маркер стал бы концом
  сессии (отзыв и Луна под ним) — ровно то, что сделает с карточкой «не в сети» текущая сборка (§9). Строки без
  маркера сервер не пишет с v0.28.0; старые две строки распознаются по тексту и маркер получают.
- `previewOf` → `{ …, assistant?: true }` на сообщении ассистента; новый вид `{ kind: 'away' }`.

## 3. Тред (`screens/chat-thread`)

- `renderMessage`: `item.away` → `AdvisorAwayCard` (новый ряд, `React.memo`); ассистент — `MessageBubble` /
  `SessionInviteMessage` с подписью и кругом ассистента. `MessageRow` (memo) получает `assistant?: boolean` → круг
  `AssistantMark` вместо `Avatar`.
- Кнопка только на **последней** карточке `advisor_away` треда (`newestAwayId` в `use-chat-thread`) и только при
  `away.assistant && chat.assistant.available && !chat.assistant.enabled`.
- `AdvisorAwayCard` — только рендер; время и день — `lib/` (`awayBackLabel(backAt, now, language)` → `{ kind:
  'today' | 'day' | 'none' }`, правило «не сегодня по местному календарю → с днём недели»); кнопка с согласием —
  компонент фичи `chat-settings` (`AssistantOffer`).
- `MessageBubble`: вложенный тернарник меты (правило 6) — в функцию `BubbleMeta` с ранними `return`.
- Быстрая бронь: `quickBook.open(notBefore?: string)` — приглашение ассистента передаёт `sessionInvite.startsAt`,
  кнопка шапки — ничего. `useQuickBooking(advisorId, notBefore)`: `nextFreeSlot(availability, now, language,
  notBefore)` берёт первый свободный слот `> now` и `>= notBefore`; `instant` — только если `notBefore` нет или он уже
  прошёл. Нет такого слота → как сейчас без слота: полная сетка.

## 4. Согласие и переключатель (`features/chat-settings`)

- Версия — последняя из `ASSISTANT_CONSENT_VERSIONS` (контракты), язык — язык на экране.
- `useAssistantOffer(away, isNewest)` → `{ visible, giving, failed, replying, give }`:
  - `visible` — условия §3, `chat.assistant` есть;
  - `give` → PATCH (§1 п. 2); 200 — `replying` (строка «will reply in a moment»), профиль публикуется из ответа;
  - 400/404 (`unsupported` — сервер на старом пакете или отказал версии) → кнопка прячется до перезапуска, тост
    `Couldn’t turn on the assistant. Try again later.`;
  - прочее → строка `Couldn’t turn it on — try again.`, кнопка остаётся.
- `useAssistantSwitch()` → как `useTranslationSwitch`: `visible` = `chat.assistant` и (`available` или `enabled`);
  вкл → PATCH с `source: 'profile'`; выкл → `{ assistantEnabled: false, assistantConsent: { …, source: 'profile' } }`;
  неудача — назад и «Couldn’t change it — try again.»; `unsupported` → строка прячется до перезапуска.
- Один флаг «сервер ассистента не берёт» на запуск — общий для карточки и профиля (`lib`).
- Профиль: `PROFILE_MENU_ROWS` += `{ id: 'assistant', icon: 'sparkle', toggle: 'assistant' }` после «Translate my
  chat»; `use-profile` выбирает состояние переключателя по `toggle` (поиск в таблице, не тернарник).

## 5. Пуш (`features/push`)

- `messagePushOf(data)` → `{ advisorId, assistant: boolean } | null` (вместо `advisorIdFromPushData`, у которого
  один вызов, — заменить, а не держать два).
- `displayMessageNotification(advisorId, { assistant })`: заголовок `assistant` → `t('assistant.name', { ns:
  'chat' })` (одно место имени, как у пуша Луны слова `moon`), иначе персона / `fallbackTitle`. Каталог советников при
  `assistant` не грузится.

## 6. Строки и 24 языка

| Где | Ключи |
|---|---|
| `chat` | `assistant.name` «Aura's AI assistant» (@max 28), `assistant.preview` «Aura's AI assistant: {{text}}», `preview.away` «Not online right now» |
| `chat-thread` | `away.title` «{{name}} · not online right now», `away.back` «Back around {{time}}.», `away.backOn` «Back around {{day}}, {{time}}.», `away.saved` (круг ассистента декоративный — для чтеца подпись над пузырём) |
| `chat-settings` (`@sensitive legal`) | `assistant.consent['assistant-v1'].away_card.{button, line}`, `.profile.{title, line}`; `assistant.offer.{replying, failed, unsupported}`, `assistant.switch.failed` |

- Закрепление (`pinned.test.ts` в `chat-settings`): английский `button + ' ' + line` == `ASSISTANT_CONSENT_TEXTS`
  (то же для `profile`); отпечатки 24 языков по версии. Текст меняется только с новой версией.
- Переводы — по глоссарию (`scripts/i18n/glossary.json`), регистр языка, кнопка — форма кнопки языка; «AI» — как в
  глоссарии / как у веба. Веб `0301` ещё не начат — переводы приложения будут первыми; `translate.mjs scan` — для
  совпадающих строк веба.
- «Aura» и «AI» в имени: имя переводится как фраза («Asistente de IA de Aura»), «Aura» — нет.

## 7. Тесты (только чистые / рендер, без Metro и эмулятора)

- `map-message`: `assistant`, `advisor_away` с `advisorAway` / без / нечитаемым, нет `tone`/`marker`.
- `preview` + `MessagePreview`: превью ассистента и карточки.
- `use-chat-thread`: `lastSessionEnd` не берёт `advisor_away` и неизвестный маркер; `newestAwayId`.
- `awayBackLabel`: сегодня / другой день / `null`, пояс устройства.
- `AdvisorAwayCard` (рендер): без кнопки, с кнопкой, «replying», ошибка; `MessageBubble` ассистента: подпись, нет
  портрета; `SessionInviteMessage` ассистента.
- `useAssistantOffer`, `useAssistantSwitch`: условия видимости, тело PATCH (версия, язык, источник), 400/404 →
  прячется, 5xx → ошибка и назад.
- `nextFreeSlot` с `notBefore`; `useQuickBooking` — не instant при `notBefore` в будущем.
- Пуш: `messagePushOf`, заголовок ассистента.
- `pinned.test.ts`, переводы (`translations.test.ts`), белый на заливке — `white-on-fill.test.tsx` для кнопки,
  контраст подписи и текста пузыря (`contrast.test.ts` пары уже есть: `ink`/`paper2`, `ink2`/`paper`).
- Ворота: `npm run lint` (`--max-warnings 0`), `npm run typecheck`, `npm test`; ревью `review-slave` и `/code-review`
  по кругу до чистоты.

## 8. OTA и выкатка

Только `src/` → бандл по воздуху с `origin/develop` после мёржа. Пин контрактов v0.52.0 и `npm ci` — утром по слову
владельца, после тега. Порядок: BFF первым (сервер на старом пакете ответит 400 → кнопка прячется). Без включённого
на сервере режима `night` у `ChatSettings` нет `assistant` — ничего нового на экране.

`useOtaBusy` не нужен: новых потоков, которые ломает перезапуск, нет (нажатие кнопки — один PATCH).

## 9. Найдено — сборки, которые уже у людей (для манора и BFF `0300`)

Текущая сборка (до этой задачи; на iOS — до сборки стора) видит `advisor_away` как незнакомую системную строку с
тоном конца сессии: рисует английский `content` разделителем **и вешает под ним карточку отзыва, строку Луны и «проба
снова ваша»** — если у человека был платный сеанс с этим советником. Android догонит бандлом; iOS — нет.

**Рекомендую** (BFF `0300`): не отправлять `advisor_away` клиентам, которые его не знают — по платформе и версии
клиента (заголовок платформы `AURAT-0242` / версия сборки), то есть пока iOS — никогда; веб — всегда (обновляется
сам). Альтернатива — терпеть на iOS до `AURAT-0190`.

## 10. Решения — рекомендую

1. **Пузырь ассистента — нейтральный `paper2` с обводкой, круг со `sparkle` вместо портрета.** Не teal: teal — цвет
   живого общения и «онлайн», а ассистент не советник. **Рекомендую.**
2. **Строка «will reply in a moment» — только сразу после нажатия** в этом треде. После перезахода у карточки нет ни
   кнопки, ни строки: обещать ответ, когда ассистент мог упереться в лимит, нельзя. **Рекомендую.**
3. **Строка согласия в профиле видна всегда под переключателем**, не только при включении: это и описание, и
   согласие в момент нажатия; переключатель без текста согласия — не согласие. **Рекомендую.**
4. **Конец сессии — только по известному маркеру** (§2) — защита от следующего маркера. **Рекомендую.**
5. **Неудача 400/404 на кнопке → тост и кнопка прячется до перезапуска** (как галочка согласия на чат). **Рекомендую.**

## Не входит

iOS (`AURAT-0190`); локальное уведомление на переднем плане (сейчас его нет ни для кого); пин контрактов, `npm ci`,
мёрж, OTA — утром по слову владельца.

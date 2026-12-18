# AURAT-0301-007 — Исполнение

Дата: 2026-12-18 (ночь). Слот `slave-2`, ветка `feature/AURAT-0301-web-assistant-messages`. Всё в индексе
(`git add -A`), **не закоммичено** — коммит после «чисто» манора, merge только по слову владельца.

Контракты: в `node_modules/@aura/contracts` лежит сборка A7 (`3fe74b3` + JSDoc-коммит `7939ca2`, версия 0.52.0),
скопированная из клона. Пин в `package.json` старый, `node_modules` не в git. Тег, пин и `npm ci` — утром по слову
владельца.

## Гейт

- `npm run lint` (eslint + steiger) — чисто;
- `npm run typecheck` — чисто;
- `npx prettier --check` — чисто;
- `npm test` — 207 файлов, 3352 теста, все зелёные;
- `npm run build` — собрано (предупреждение Vite о чанке > 500 kB было и раньше).

## Что сделано

### entities/user — настройки чата
- `updateChatSettings`: PATCH `/v1/me/chat-settings`, тело — `ChatSettingsPatchRequest.parse`, ответ —
  `ProfileResponse.parse`, кладётся в кэш `getMe`.
- `chatSettingsFailureOf` (порт из приложения): 400/404 → `unsupported`, 409 `chat_consent_required` →
  `consentRequired`, остальное → `retry`. `consentIsCurrent`.
- `useChatSettings`, `useSaveChatSettings`, `useRefreshProfile`.

### entities/message — сообщения ассистента и «не в сети»
- `ChatMessage.assistant`, `Thread.away: AdvisorAway | null`.
- A7: `away` берётся из каждой страницы истории (`threadFromPage`, `applyCatchUpPage`, `prependOlderPage`), из
  списка разговоров при `syncConversations` и из WS `advisor.away` — для открытого треда и для кэша списка
  (`withAdvisorAway`). `withLastMessage` больше не теряет поля записи списка (`advisorAway`).
- Пузырь ассистента: подпись `AssistantSigned` над ним (всегда видна), свой фон `--paper-2`, без портрета
  советника. Экранный чтец не повторяет имя дважды: подпись читается перед пузырём, скрытого префикса нет.
- Превью в списке: `Aura's AI assistant: {{text}}`.
- `AwayCard`: «{{name}} · not online right now», «Back around …», «Your message is saved…», внизу треда.
- `awayBackOf` — порт из приложения: сегодня — только время, иначе день недели и время.
- Английское имя — ровно `ASSISTANT_DISPLAY_NAME` из контракта (прямой апостроф), закреплено тестом.

### features/chat/settings — согласие, переключатели, кнопка ассистента
- Галочка согласия на чат v1 над полем ввода: тексты приложения на 24 языках, тест закрепляет их по версиям.
  Пока галочки нет, отправка и «Resend» выключены. 400/404 — галочка уходит до перезагрузки, чат не держится.
- Кнопка «Ask Aura's AI assistant» и строка согласия под ней (`away_card`). Видна при
  `away.assistant && !chat.assistant.enabled` и пока сервер не отказал (по сообщению манора 3, без `available`).
  После нажатия — «Aura's AI assistant will reply in a moment.» до следующего сообщения ассистента.
- Переключатель ассистента в профиле (`profile`, в обе стороны с согласием) и «Translate my chat».
- Тест закрепляет тексты `assistant-v1` на 24 языках; английский склеивается в тексты контракта
  (`button + '. ' + line`, `title + ' ' + line`).

### widgets/chat-thread
- Внизу треда — `AwayCard` с `AssistantOffer`, пока у треда есть `away`.
- Над полем ввода — `ChatConsentCard`; поле включено только при `ready && !consent.required`.
- Приглашение ассистента подписано его именем; «Book» открывает шторку на первом свободном слоте не раньше
  `sessionInvite.startsAt`.
- Правило 10: вложенный тернарник в шапке (Extend / календарь) вынесен в `HeaderAction`.

### features/book-session
- `notBefore` в `BookSheetParams`, `ChoiceSeed`, `useBookSession`. `initialChoice` ставит его после слота из
  ссылки и перед черновиком: первый свободный слот ≥ `notBefore`, никогда не «Now». Если такого нет — обычный
  «самый ранний» чата.

### Service worker
- Пуш сообщения ассистента (`assistant: 'true'`) озаглавлен его именем, не именем советника. `assistantTitle` в
  24 языках, тот же текст, что и подпись.

### pages/me — раздел Chat
- `chat` в `ME_SECTIONS` между Notifications и Language, иконка `chat`, подпись на 24 языках.
- В меню только когда есть хоть одна строка. `?section=chat` без строк показывает Account.

### Переводы
- Общие строки ассистента переведены здесь на 23 языка, по решению манора: один переводчик, пины совпадают байт в
  байт. Сюда входят тексты согласия, имя, карточка «не в сети», строки кнопки и превью.
  - «AI» — латиницей; de — «KI»; fr, es, it, pt, ro — «IA».
  - Регистр — по глоссарию приложения; fr — U+00A0 перед «:»; ro — ș/ț; pt — европейский; NFC.
- Пути для слота приложения 0302 (`translate.mjs scan --web` или копия):
  - `src/features/chat/settings/config/locales/<lang>.ts`, ключ `assistant`;
  - `src/entities/message/config/locales/<lang>.ts`, ключи `assistant`, `away`.
- Заметка в `en.ts` «The word "AI" stays in every language» заменена на новое правило.

## Отклонения от спеки 005

1. Слайс — `features/chat/settings` (namespace `chat-settings`), а не `features/ai-assistant`. Он повторяет
   слайс приложения: согласие, переключатели и кнопка ассистента вместе. Группа `features/chat/` появилась
   потому, что с новым слайсом steiger насчитал 21 негруппированный слайс при пороге 20. Это сделано по
   прецеденту `features/notifications/web-push`: исключение `'!@/features/chat/settings'` добавлено в
   `no-restricted-imports` в `eslint.config.js`.
2. Время возвращения — правило приложения (сегодня → время, иначе день + время), а не правило 18 часов из спеки.
3. «Конец сессии» на вебе решается по данным сессий (`trialAfterFor`, `useTrialContinue`), а не по системным
   строкам. Незнакомая системная строка не вызовет отзыв или Луну, поэтому менять ничего не пришлось.
4. Английский копирайт ассистента использует прямой апостроф, как `ASSISTANT_DISPLAY_NAME` и тексты согласия в
   контракте.

## Тесты (§10)

- `thread`: `away` из страниц, сообщение ассистента;
- `chat-sync`: WS `advisor.away` для треда и списка, `withLastMessage` сохраняет `advisorAway`, список задаёт
  `away` для открытого треда без лишнего чтения;
- `preview`, `away-back`, `assistant-name`;
- `choice`: `notBefore`;
- `notification`: заголовок пуша ассистента;
- `chat-settings-failure`;
- хуки: `useChatConsent`, `useAssistantOffer`, `useAssistantSwitch`, `useTranslationSwitch`;
- пины согласия на чат v1 и `assistant-v1`;
- интеграция `chats.test.tsx`: подпись ассистента, карточка «не в сети» с кнопкой и PATCH, галочка перед первым
  сообщением, приглашение ассистента;
- интеграция `profile.test.tsx`: раздел Chat скрыт без настроек; переключатель ассистента шлёт согласие
  `profile`.

## Открыто

- Перевод чата на вебе — `AURAT-0306` (бэклог).
- Тег, пин и `npm ci` контрактов — утром по слову владельца.
- Ревью манора (review-slave и code-review), затем коммит.

## Ревью манора, круг 1 — исправлено

1. Выключение ассистента в профиле шлёт `{ assistantEnabled: false }` без `assistantConsent`, чтобы отзыв не
   записывался как новое согласие. JSDoc поправлен, тест проверяет тело PATCH.
2. `initialChoice` при `notBefore` берёт первый свободный слот не раньше этого времени. Если такого нет — «Now»,
   но только когда сервер говорит, что начать можно сейчас (перерыв кончился). Иначе — день без выбранного
   времени. Черновик и soonest в этом случае не участвуют. Поправка манора: `startsAt` = `backAt`, начало
   ближайшей смены. Тесты на оба случая.
3. Заголовки «Ported from aura-app …» снова указывают путь приложения `src/features/chat-settings/…`.
4. `profileStatus` в `/me` теперь берётся из таблицы `PROFILE_STATUS`, вложенного тернарника больше нет.
5. JSDoc `MessageBubble` перенесён к компоненту.
6. `AwayCard`: `aria-labelledby` на заголовок (`useId`) вместо повторяющего его `aria-label`.
7. `mapMessage` ставит `assistant` только при `direction === 'advisor'`, как приложение; есть тест.

Гейт: lint и steiger, typecheck, prettier — чисто; 207 файлов, 3355 тестов, все зелёные; build собран.

## Ревью манора, круг 2 — исправлено (коммит `bf697b0`)

1. **Гонка `away` между HTTP и сокетом.** Модуль `entities/message/model/away-events.ts`:
   - каждое `advisor.away` из сокета нумеруется (`awayHeard`);
   - чтение берёт метку перед отправкой (`awayMark`);
   - если по этому советнику после метки было событие (`awayIsNewer`, `awayAfter`), прочитанный `away` не
     применяется; сообщения мёржатся по id как обычно.
   Покрыто: `syncConversations`, `syncThread`, `refreshThread`, `loadOlderMessages`, первое чтение треда и
   чтение списка (`onQueryStarted` в `message-api`). При выходе события забываются. Имена `awayMark` /
   `awayIsNewer` — общие с приложением (0302, `createAwayEvents()` в ChatProvider). Тесты:
   - список в пути → событие `null` → старый список: карточки нет ни в треде, ни в списке;
   - то же для страницы треда;
   - чтение, ушедшее после события, — это текущее состояние.
2. `AwayCard` без `memo`: `children` и `now` новые на каждом рендере, `memo` не срабатывал.
3. `.assistant` накладывается поверх `.them` и меняет только рамку и фон — третьей копии радиуса больше нет.
4. Одна `FailedLine` в слайсе (`ui/failed-line.tsx`) вместо двух копий `.failed`.
5. `role="status"` кнопки ассистента существует с самого начала: пустой, пока видна кнопка, и с текстом после
   нажатия. Пустой он не убирается из дерева и отдаёт отступ отрицательным `margin-top`.
6. Заметка переводчику в `entities/message` `en.ts` — по правилу «AI» / «KI» / «IA».
7. JSDoc `use-composer`: `enabled` ложно и пока не дано согласие на чат.
8. Тест: открыт `?section=chat`, сервер отказал ассистенту (400), последняя строка ушла — страница показывает
   Account, в меню нет Chat.

Гейт: lint и steiger, typecheck, prettier — чисто; 207 файлов, 3360 тестов, все зелёные; build собран.

## Ревью манора, круг 3 — исправлено

`assistant-offer.module.css`: отступ берётся из одного источника — `--offer-gap` в `.root`; пустая live-область гасит его через `calc(-1 * var(--offer-gap))`.

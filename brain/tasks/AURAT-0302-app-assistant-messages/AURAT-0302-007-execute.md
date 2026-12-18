# AURAT-0302-007 — Исполнение: код, переводы-черновики, тесты, гейт

Дата: 2026-12-18 (ночь). Слот `slave-2`, ветка `feature/AURAT-0302-app-assistant-messages` от develop `935b06a`.
Не закоммичено — ждёт ревью манора. Контракты: черновик `3fe74b3` (v0.52.0) подставлен только в `node_modules`,
пин в `package.json` — по-прежнему `v0.51.0` (тег, пин и `npm ci` утром, по слову владельца).

## Что сделано

**Модель чата (`features/chat`)**
- `ChatMessage.assistant?: true` — из `Message.assistant` только при `direction: 'advisor'` (`map-message`).
- «Не в сети» — состояние разговора (A7): `advisorAway: AdvisorAwayMap` в `ChatProvider`, из каждой синхронизации
  истории (`page.advisorAway`; поля нет — не в сети никто) и из WS `advisor.away`; сброс при смене пользователя;
  не меняет объект, если ничего не изменилось.
- Превью Home / Chats: «Aura’s AI assistant: …» (`chat:assistant.preview`) перед словами любого вида превью.

**Согласие и переключатели (`features/chat-settings`)**
- `useAssistantOffer(away, newestAssistantId)` — кнопка карточки: PATCH `{assistantEnabled: true,
  assistantConsent: {version, language, source: 'away_card'}}`; «replying» — от нажатия до следующего сообщения
  ассистента или ухода состояния «не в сети»; 400/404 → флаг «сервер ассистента не держит» на запуск + тост;
  прочее → строка ошибки, нажать снова.
- `useAssistantSwitch()` — строка профиля: видна при `assistant.available || assistant.enabled`; PATCH с
  `source: 'profile'` и при включении, и при выключении; ошибка → откат + `switch.failed`.
- `AssistantOffer` — teal-кнопка (`shared/ui/button` — новый вариант `teal`, белое на `tealStrong`, тест
  white-on-fill) + строка согласия `FinePrint`.
- `ASSISTANT_CONSENT_VERSION` — последняя из `ASSISTANT_CONSENT_VERSIONS`; тексты в
  `assistant.consent['assistant-v1'].{away_card.{button,line}, profile.{title,line}}`; склейка
  `${первое}. ${строка}` в en совпадает с `ASSISTANT_CONSENT_TEXTS` (тест).

**Тред (`screens/chat-thread`)**
- `AdvisorAwayCard` — шапка инвертированного списка (над полем ввода): «{{name}} · not online right now», время
  возвращения (24 ч; другой день — с днём недели), «сообщение сохранено», под ними `AssistantOffer`.
- Пузырь ассистента: подпись `AssistantSigned`, тон `paper2` + обводка, `AssistantMark` вместо портрета.
  Вложенный тернарник меты пузыря вынесен в `BubbleMeta` (правило 6).
- Приглашение ассистента подписано; бронь из него — не раньше `SessionInvite.startsAt` (`nextFreeSlot(…,
  notBefore)`, `useQuickBooking(advisorId, notBefore)`: пока время впереди — не «сейчас»).
- `lib/thread-anchors.ts`: `lastSessionEndOf` (вынесено из хука, семантика прежняя — тихая системная строка;
  сужение до «известного маркера» снято: оно было против `advisor_away`, которого после A7 нет, и ломало
  задуманный откат «переформулированная строка теряет цвет, не разделитель») и `newestAssistantIdOf`.

**Профиль** — строка-переключатель `assistant` (иконка sparkle) рядом с переводом; строки меню через таблицу
`switches[row.toggle]`.

**Пуш** — `messagePushOf(data) → {advisorId, assistant}`; при `data.assistant === 'true'` заголовок
«Aura’s AI assistant» (`chat:assistant.name`) вместо имени советника.

**Глоссарий** — термин `ai` (Latin «AI»; de «KI»; fr es it pt ro «IA» — решение манора), `version` 6.
Заметки в обоих `en.ts` — по этому правилу (EU AI Act art. 50).

## Переводы

Общие строки взяты дословно у веб-слота 0301 (`aura-web-manor/project/slave-2/master`: `features/chat-settings` →
`assistant.consent` / `offer.{replying,failed}`; `entities/message` → `assistant.{name,preview}`,
`away.{title,back,backDay→backOn,saved}`), en — тоже по вебу (ASCII-апостроф в имени, превью и replying; заголовок
профиля с точкой). Сверка скриптом: 288 строк (24 языка × 12 ключей) — 0 расхождений. Только приложенческие
(`assistant.offer.unsupported`; `switch.failed` переиспользован) — свои. Склейка с контрактом в `pinned.test.ts`:
первая часть как предложение (точка добавляется, если её нет) + пробел + строка. Пины пересняты с этих строк.
translations.test и glossary.test прошли — веб может считать свои строки проверенными этими тестами.

## Тесты (новые / дополненные)

`pinned.test.ts` (контракт = en; отпечатки 24 языков), `use-assistant-offer`, `use-assistant-switch`,
`ChatProvider.away`, `AdvisorAwayCard`, `MessageBubble.assistant`, `SessionInviteMessage`, `MessagePreview`,
`ProfileAssistantSwitch`, `thread-anchors`, `away-back`; дополнены `map-message`, `preview`, `slots`,
`use-quick-booking`, `parse-push-data`, `message-notification`, `white-on-fill`.

## Гейт (2026-12-18)

- `npm run lint` (`--max-warnings 0`) — чисто.
- `tsc --noEmit` — 0 ошибок (скрипта `typecheck` в проекте нет).
- `jest` — 338 наборов, 4255 тестов, всё зелёное (и после подстановки переводов веба).
- prettier — только по тронутым файлам, чистым на HEAD (4 файла были грязными на HEAD — не переформатированы).

## Ревью манора, круг 1 — правки

1. Пуш больше не читает namespace `chat`: свой ключ `push:message.assistantTitle` (`@max 30`) на 24 языках, слова —
   `chat:assistant.name` от 0301 байт в байт (сверено скриптом). `displayMessageNotification(ping: MessagePing)` —
   тип разобранного пинга вместо флага-аргумента.
2. Выключение ассистента в профиле шлёт только `{ assistantEnabled: false }` — согласие описывает включение; тест на
   тело PATCH.
3. Флаг «сервер отказал ассистенту» — store (`assistantSupport`: `refuse` / `subscribe` / `reset`) +
   `useAssistantRefused` через `useSyncExternalStore`: отказ на карточке сразу прячет переключатель в смонтированном
   профиле (тест) и наоборот. Тесты сбрасывают его в `afterEach`, порядок не важен. `use-chat-consent` не тронут.
4. Live region: снят с View карточки «не в сети», стоит на заголовке; replying / failed — свои, как были.
5. `deliveryMeta` считается только для своих пузырей.
6. `notBefore` в полную сетку не передаётся — осознанно: `SessionInvite.startsAt` по контракту — подсказка
   предвыбора листа (0300-005 §87, §362); сетка — собственный выбор человека; `startsAt` = `backAt` = начало ближайшей
   смены пула по графикам (`AURAT-0220`), а слоты советника — его смены, так что во время перерыва раньше нет.
   Комментарий в `openFrom`.

Гейт после правок: lint 0, tsc 0, jest 338 наборов / 4256 тестов.

## Ревью манора, круг 2 (по `17936b8`) — правки, коммит `3a4561d`

1. **Лист брони решал по прошлому открытию.** `openFrom` смотрел на `quick.unavailable` прошлого рендера, а
   `notBefore` вступает в следующем: после приглашения без слота «Book now» в шапке уходил в сетку, в обратном
   порядке лист мигал. Теперь `useQuickBooking` отдаёт `unavailableFrom(earliest)` — та же формула для
   запрошенного времени (`holdFromOf` вынесен в `booking/lib/slots.ts`), `openFrom` решает по нему. Тесты: оба
   порядка в `use-quick-book.test` (на старом коде падают) и `unavailableFrom` в `use-quick-booking.test`.
2. **Устаревшая страница истории перезаписывала сокет.** `model/away-events.ts`: `createAwayEvents()` с `note`,
   `awayMark()`, `awayIsNewer(advisorId, mark)` — имена согласованы с 0301 (у веба модуль, у приложения фабрика в
   ref провайдера, новая при смене пользователя). Синхронизация берёт метку до `fetchHistory` и не применяет
   `advisorAway`, если после неё было событие по этому советнику. Тесты: страница в пути + `null` из сокета
   (на старом коде падает), страница после события, событие по другому советнику.
3. ro `assistant.offer.unsupported` — «Asistentul IA …».
4. JSDoc `messagePushOf` — над функцией, лишний над `MessagePing` убран.
5. `useAssistantOffer`: конец перерыва сбрасывает и `failed`; тест.

Гейт: lint 0, tsc 0, jest 338 наборов / 4263 теста.

## Ревью манора, круг 3 — коммит `cb73a35`

`unavailable` = `unavailableFrom(notBefore)` — одно правило для листа и сетки; `awayEvents` в `ChatProvider` над JSDoc
`noteAdvisorAway`, не между ним и объявлением; одна строка по prettier. Гейт: lint 0, tsc 0, jest 338 / 4263.

## Открыто

1. Ревью манора (`review-slave`, `/code-review`) → правки → коммит по «чисто».
2. Утром по слову владельца: тег контрактов, пин, `npm ci`; мёрж и OTA — только с одобрения владельца.

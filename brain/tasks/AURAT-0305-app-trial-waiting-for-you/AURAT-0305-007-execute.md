# AURAT-0305-007 — Код (slave-1, не закоммичен, застейджен)

Дата: 2026-12-18. Ветка `feature/AURAT-0305-app-trial-waiting-for-you` от develop `d6a8252`.

## Что сделано

1. **Контракты `v0.51.0`** — `package.json` / `package-lock.json` (`de06861`). Сломал тип только `MESSAGE_MARKERS`
   (`trial_unanswered`) — §6.
2. **`entities/session`**: `lib/trial.ts` — `trialWaitOf` (`advisor` | `you` | null; нет поля / `null` / незнакомое →
   `advisor`), `trialClockRuns`. `sessionState` += **`waiting`** (ACTIVE, лимит не прошёл, отсчёт не пошёл).
   `withLaterEnd` — у пробы этап важнее конца: старт отсчёта новее ожидания, смена ожидания `you` ↔ `advisor` —
   новость; иначе прежнее правило (`AURAT-0271`).
3. **Тред**: `usePaidSession.waiting`; при ожидании `live = false` → нет баннера-отсчёта, «Extend», цены продления,
   `useOtaBusy`, таймера в шторке и сигнала «2 минуты». `pushedSessionOf` берёт ожидающую пробу. Новая
   `features/paid-session/ui/TrialWaitBanner` (вариант C веба: «FREE TRIAL» через `upperLabel`, строка
   переносится без обрезки, «Joining…» только у `advisor`, цвет `onPlumTeal`; иконка `gift`); выбор плашки —
   `screens/chat-thread/ui/SessionStrip` (ранние return, правило 6).
4. **Чаты**: строка «N min left» не появляется (там только `active`). **Уведомления**: сверка
   (`session-reconcile-plan`) снимает таймер / сигнал ожидающей пробы — она не `active`.
5. **Sessions**: карточка — «FREE TRIAL», время — только начало. **Экран сессии**: строка состояния «FREE TRIAL» +
   слова плашки, без «→ конец», строка «Время» — только начало, кнопка «Open chat». Вложенный тернарник
   надписи героя — в `eyebrowOf` (правило 6, код задачи).
6. **Продление пробы**: `baseChipsOf` / `offerSourceOf` называют `first_session` строкой
   `session:discount.welcomeOffer`; поле `campaignTitle` → `discountTitle` (теперь не только кампания).
7. **Исходы**: маркер `trial_unanswered` → вид `trialUnanswered`; в разделителе и превью — слова конца
   («Your session has finished», `MARKER_WORDS`) — фраза-извинение в однострочный разделитель (`@max 34`) не
   помещается; извинение — в заметке под ним. Заметка `TrialAgainNote` под последним маркером конца
   (`useTrialAgain`): `unanswered` — по маркеру, `away` — по `fetchSessions` (последняя сессия с советником —
   проба `FINISHED` с `away`); только при `wallet.trial.active` (`walletStore.trialActive`, хук
   `useFreeTrialActive`), кошелёк перечитывается, когда пришёл конец пробы. Без кнопки.
8. **Строки** (`session` namespace, en + 23): `trial.eyebrow`, `waiting_*`, `joining` — переводы веба;
   `you_*`, `label` (веб), `labelYou`, `again.title` (веб `after.again.title`), `again.away`, `again.unanswered` —
   написаны здесь, имя без согласования по роду.

## Проверки

lint (`--max-warnings 0`) ✓, tsc ✓, Jest 327 наборов / 4195 тестов ✓ (новые: `trial.test.ts`, `later-end`,
`pushed-session`, `use-paid-session`, `TrialWaitBanner`, `use-trial-again`, `session-reconcile`, `map-message`,
`SessionMarker`, экран сессии, Sessions, тред — ожидание `you` / `advisor` и заметка `away`; кошелёк).
Отпечаток Android (`hot-updater fingerprint hash -p android`) = закоммиченному `62166d4c…` — OTA.

## Открыто — сверка через манор

- `you_*`, `labelYou` — сверить с переводами веба `0304` (`banner.trial.you_*`, `banner.trial.labelYou`), когда
  слот веба их напишет; `again.away` — с вебовским текстом `away` без «book them again».
- `again.unanswered` («Sorry — {{name}} couldn’t reply in time. Your free minutes weren’t used.») — формулировка
  слота: извинение маркера веба + вторая фраза `away`. В спеке было «маркер своими словами, как веб»; вебовский
  маркер («…book it whenever you like») в приложении неверен (пробу не забронировать) и в разделитель не влезает.
- Живая проверка — манор на dev номерами №6–№10 после BFF `0303`.

## Ревью манора, раунд 1 (2026-12-18) — правки

- **Баг «чужая причина»** (`use-trial-again`): при новом конце причина сбрасывается до чтения; упавшее чтение
  ничего не оставляет. Тесты: `unanswered` → платный конец — извинения нет; упавшее чтение — пусто.
- **Лишний `GET /v1/sessions`**: читается только при `wallet.trial.active`; кошелёк перечитывается лишь на конец,
  пришедший при открытом треде (не на каждый вход). Чтение исхода — `endedAwayWith` в
  `entities/session/lib/trial.ts` (+ юнит-тесты).
- **Правило 3**: `paid-session/ui/PlumStrip` — общий каркас обоих баннеров (проп `label`, не
  `accessibilityLabel`: иначе тест находил бы каркас, а не кнопку); `chat-thread/ui/NoteCard` + `NoteText` —
  у заметки луны и заметки пробы.
- Мелочи: комментарий `map-message`; в `heroStateOf` нет недостижимой ветки; у `MARKER_WORDS` — почему
  извинение только при `trial.active`.
- **Переводы** сверены с текущими строками веба 0304 (скрипт: веб `banner.trial.*`, `after.again.title`,
  `away` = вебовский `after.away.text` без хвоста про бронь, `unanswered` = своё извинение + первая фраза
  вебовского `after.again.text` + тот же хвост). Отступления от веба: mt `unanswered` — нейтральное
  «it-tweġiba ta’ {{name}} ma waslitx» (у веба «{{name}} ma setax» — мужской род); el — «Λυπούμαστε.»
  перед «{{name}} ·»; pl — «Cię» с заглавной.
- Пересверено с **итоговыми** строками веба 0304 (2026-12-18): bg «с {{name}}», fr U+00A0 перед «:»,
  el «{{name}} · …» без «συμβούλου», pl/lt/lv/el `label`/`labelYou` «… · {{name}}:». Своё поверх веба:
  pl `away` / `unanswered` — «{{name}} · odpowiedź …» (у веба осталось «Odpowiedź od {{name}}» — падеж после
  «od»), mt `unanswered` — без «ma setax» (мужской род); оба — сообщены манору для веба.

Проверки: lint ✓, tsc ✓, Jest 327 / 4205 ✓.

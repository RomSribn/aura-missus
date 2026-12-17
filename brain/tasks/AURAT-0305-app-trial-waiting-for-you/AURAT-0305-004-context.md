# AURAT-0305-004 — Контекст

## Контракты v0.43.0 → v0.51.0 (README и diff каждой версии)

Все восемь — добавления. Что касается приложения:
- `v0.44.0` гостевая карта дня; `v0.46.0` квиз (`BookSessionRequest.quiz`, модуль `zodiac`); `v0.48.0` согласие на
  письма (`ProfilePatchRequest.marketingConsent`, `timeZone`); `v0.49.0` `DevicePlatform` += `web` (`AppPlatform`
  не меняется); `v0.50.0` причина отмены карточной попытки — приложение не использует ничего из этого.
- `v0.45.0` проба: `Session.trial`, `wallet.trial`, `SESSION_DISCOUNT_KINDS` += `trial`, **`MESSAGE_MARKERS` +=
  `trial_unanswered`** — `map-message.ts` держит `Record<MessageMarker, …>`, тип упадёт → маркеру нужна своя строка.
- `v0.47.0` `SessionTrial.extendableUntil` (окно продления пробы после конца) — приложению не нужно (без продления
  после конца, полной пробы нет).
- `v0.51.0` `SessionTrial.waitingFor` (`advisor` | `you`, строка; нет поля — `advisor`), исход `away`.

## Что приложение делает с пробой сейчас (код develop `d6a8252`)

Ожидающая проба — `ACTIVE`, `trial.clockStartedAt = null`, `endsAt` = потолок ожидания.
- **Тред** (`usePaidSession`, `SessionBanner`): `live = true` → баннер «LIVE · 3 min booked», отсчёт до потолка
  (сейчас 10–15 мин, после 0303 — 24 ч, `formatCountdown` пишет «23:59:59»); `useOtaBusy(true)`; шапка просит цену
  продления → 409 `trial_not_started` → «Extend» не показывается (остаётся «Book now»).
- **Уведомления** (`useSessionNotification`, `AURAT-0264/0269`): таймер в шторке Android на всё ожидание и локальный
  сигнал «осталось 2 минуты» за 2 мин до потолка — ложный.
- **Чаты** (`useActiveSessions`): строка «1440 min left».
- **Вкладка Sessions** (`UpcomingSessionCard`): «In progress · 3 min chat», время «14:01 – 14:01» (конец через сутки).
- **Экран сессии** (`heroStateOf`): «In progress · 1440 min left», «→ 14:01», кнопка «Open live chat · 1440 min left».
- **Старт отсчёта не доходит до треда**: `withLaterEnd` (`AURAT-0271`) отбрасывает копию сессии с более ранним
  `endsAt` как «старое слово», а старт отсчёта ставит `endsAt = now + 3 мин` — раньше потолка. Пуш `session.updated`
  со стартом отбрасывается, тред до следующего чтения показывает ожидание (уже сейчас, с потолком 15 мин; после
  0303 — тем более: `you` → `advisor` тоже сдвигает конец назад).
- **Исходы**: маркер `trial_unanswered` приложение не знает → рисует английский текст сервера («Sorry — your
  advisor couldn't reply in time. Your free trial is still yours.»). `away`, `no_show`, `used` — сервер пишет
  обычный `session_finished` («Your session has finished»), приложение рисует его. Карточек «после пробы» нет
  (на вебе — `TrialAfterCard`: `again` при `unanswered`, «50% off ждёт» при остальных).
- **Продление после старта отсчёта** (проверка `0273-002` §6): цена продления №1 с `first_session` — шторка и
  баннер считают её верно (зачёркнутая цена, ставка), но оффер не назван: `baseChipsOf` / `offerSourceOf` знают
  только Луну и кампанию. Строка `session:discount.welcomeOffer` («Welcome offer · 50% off», 24 языка) уже есть.
- Пуш «Your N free minutes start when you reply» (BFF §5, тип B с `advisorId`) приложение уже показывает.
- Приложение пробу не бронирует (`?trial=1` не шлёт) — кнопки «Start free reading» у него быть не может.

## Веб (ориентир по словам)

`aura-web` develop, `entities/session/config/locales/en.ts`: `banner.trial.eyebrow` «Free trial»,
`waiting_one/_other` «Your {{count}} free minute(s) start(s) with {{name}}’s first reply», `joining` «Joining…»,
`label` «Free trial with {{name}}: waiting for the first reply. Open the session.»; `after.again.title` «Your free
trial is yours again». Маркер — `message:marker.trialUnanswered`. Слот веба `AURAT-0304` — на `001`, своих слов для
`you` / `away` ещё нет — сверка через манор.

## BFF 0303 (слот BFF slave-2, в работе)

`away` → в чат идёт обычный `session_finished` (`markerOfAnnounce`), исход виден только в `Session.trial.outcome`
(чтение сессий и `session.updated`).

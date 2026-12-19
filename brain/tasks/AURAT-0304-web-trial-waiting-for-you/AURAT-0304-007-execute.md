# AURAT-0304-007 — Сделано (код в слоте, не закоммичен)

Дата: 2026-12-18. Ветка `feature/AURAT-0304-web-trial-waiting-for-you`, от develop `1a13d95`. Всё staged.

## Контракты

`@aura/contracts` `v0.50.0` → `v0.51.0` (`package.json`, лок → `de06861`). При коммите — отдельным коммитом (правило 6).

## Код

- `entities/session/lib/trial.ts` — `trialWaitingFor(session)`: `you` только по слову сервера; `advisor` / `null` /
  нет поля / незнакомое → `advisor`; отсчёт пошёл или не проба → `null`. `TrialAfter += 'away'`: `unanswered` →
  `again`, `away` → `away`, прочее → `ended` (функция с ранними `return`).
- `entities/session/lib/live-session.ts` — `LiveSession.trial.waitingFor` вместо `waiting`; `liveMinutesLeft` —
  в ожидании минуты пробы, иначе от `endsAt`; её берут пилюля чатов, карточка списка `/sessions` и детали сессии.
- `entities/session/config/trial-wait.ts` — `TRIAL_WAIT_WORDS` по ожиданию: строка, `aria-label`, статус
  («Joining…» / нет).
- `SessionBanner` — ожидание отдельным компонентом `TrialWaitBanner` (ранний `return`): строка переносится
  (`.wrap`, в обоих ожиданиях), в `you` справа пусто. Живой баннер с таймером не тронут.
- `session-banner.module.css` — «Joining…» на plum: `--on-plum-3` (было `--ink-2`, ≈ 2,6:1); `--ink-2` — только
  на светлой карточке `.soon`.
- `config/trial-after.ts` — вариант `away`: надзаголовок, заголовок и кнопка как у `again`, свой текст.
- `use-chat-thread` — в любом ожидании ничего не продаётся (`!live.trial?.waitingFor`).
- `widgets/session-detail` — строка состояния `HeroStatus`: в ожидании — слова плашки; кнопка `OpenChatLabel`: в
  ожидании «Open session chat» без минут. Вложенный тернарник убран (правило 10).
- `entities/session/ui/session-card.tsx` (список `/sessions`) — **сверх одобренного**: в ожидании та же строка плашки
  вместо «In progress · N min left» (иначе в `you` — «1440 min left»; по логике решения 3 владельца).
- Home `NextSessionCard` — `next.timed` из модели: в ожидании «3 min private chat» без диапазона.
- `minsLeft` убран из public API `entities/session` (потребителей вне слайса не осталось).

## Строки (24 языка)

`session`: `banner.trial.you_*` (формы числа как у `waiting_*`), `banner.trial.labelYou`, `after.away.text`;
`session-detail`: `openSession` («Open session chat»). `{{name}}` без согласования по роду (как в `after.again.text`):
в cs / sk / hr / sl / pl / bg / mt / el — «ответ от ‹name› пришёл»; fr — U+00A0 перед «:» в `labelYou`.

## Тесты

- `trial.test.ts` — `trialWaitingFor` (you / advisor / null / нет поля / незнакомое / отсчёт пошёл / не проба),
  `away` → `away`.
- `live-session.test.ts` — `you`: без `nearEnd`, `elapsed` 0, минуты пробы, не часы; `liveMinutesLeft`.
- `trial-after-card.test.tsx` — `away`: текст, кнопка, нет «couldn’t reply».
- `trial-extension.test.tsx` — плашка `advisor` (перенос, «Joining…», label); `you` (текст, label, нет «Joining…»,
  таймера, полосы, Extend, стартов сессии карты); `/sessions?id=` в `you`; карточка `away` в чате.
- `home.test.tsx` — «Now» в `you` без диапазона; обычная идущая — с диапазоном.
- `contrast.test.ts` — на плашке `--ink*` только в `.soon` (на старом CSS падает на `.starting`).

`npm run lint` ✓, `typecheck` ✓, `vitest run` 201 файл / 3236 ✓, `build` ✓. Живую проверку — манор на dev (№6–№10).

## Открыто

- Сверх одобренного — карточка списка `/sessions` (см. выше); если владелец против — вернуть «In progress · 3 min left».

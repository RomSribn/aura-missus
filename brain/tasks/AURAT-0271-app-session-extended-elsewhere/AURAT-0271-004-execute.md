# AURAT-0271-004 — Код

Date: 2026-12-14. Слот slave-2, ветка `feature/AURAT-0271-app-session-extended-elsewhere` (от develop `6dc4671`).
Изменения в индексе, **не закоммичены** — коммит по слову владельца.

## Что сделано

**`entities/session`**
- `model/session-reads.ts` — третий вид `SessionRead`: `{ scope: 'session'; session; requestedAt }` (событие
  сокета; `requestedAt` — момент приёма).
- `lib/later-end.ts` — `withLaterEnd(known, incoming)`: из двух `ACTIVE`-копий одной сессии берётся та, что
  кончается позже (правка манора §2: конец не идёт назад).
- `index.ts` — наружу `publishSessionRead`, `withLaterEnd`.

**`features/chat`** — `ChatProvider`: `session.updated` → `publishSessionRead({ scope: 'session', … })`. Своего
состояния сессии у чата нет.

**`features/paid-session`**
- `lib/pushed-session.ts` — `pushedSessionOf(held, pushed, advisorId, now)`: `running` (с флагом `moved`) /
  `ended` / `ignore`. Чужой консультант, более ранний конец той же сессии (даже уже прошедший), `SCHEDULED`,
  конец чужой сессии — `ignore`.
- `model/use-paid-session.ts`:
  - подписка на `scope: 'session'`:
    - `running` → новая сессия и отсчёт; если конец сдвинулся: лист закрыт — цена перечитывается сразу,
      лист открыт — после его закрытия;
    - `ended` → «Book now» сразу, а при открытом листе — когда он закроется;
  - `refreshActive` кладёт ответ через `withLaterEnd` (поздний ответ не возвращает старый конец);
  - на нуле тикера — один `refreshActive` на `id@endsAt` (страховка без сокета, без петли).
- `lib/running-sessions.ts` + `model/use-active-sessions.ts` — список чатов: событие кладётся / убирается по `id`,
  чтение списка не возвращает старый конец.

**`features/push`** — `lib/session-reconcile-plan.ts`: `covers()` — `scope: 'session'` судит только свою
сессию (`held.sessionId === session.id`), дальше то же правило `requestedAt > drawnAt`.

## Отступление от спеки 002 (по правке манора §1)

Спека говорила: при открытом листе продление в другом месте → `loadPricing()` сразу. Сделано иначе.

- **Пока лист открыт, цену и лист событие не трогает.** Лист может платить через стор или ждать ответа своего
  продления, а эхо сокета приходит раньше ответа. Цена перечитывается после закрытия листа — ответом на своё
  продление или рукой.
- **Если цена сменилась под открытым листом из-за продления в другом месте**, «Оплатить» получит 409
  `session_price_changed`. Лист перечитает цену — этот путь уже есть.
- **Завершение в другом месте при открытом листе** тоже ждёт закрытия листа. Под рукой лист не убирается:
  может идти оплата в сторе. Оплата в это время — 409 `ended` → деньги на балансе, тост. Путь уже есть.

## Проверки (слот)

- `tsc` — чисто. `eslint` (весь проект, `--max-warnings 0`) — чисто.
- Jest весь: 321 набор, 4121 тест — зелёные (до финального рефакторинга ветвления; после него —
  `paid-session`, `push`, `chat`, `entities/session`: 49 наборов, 531 тест).
- Новые тесты:
  - `later-end`, `pushed-session`, `running-sessions`;
  - `use-active-sessions` — новый файл;
  - `use-paid-session` — блок `AURAT-0271`, в нём «сокет раньше ответа → одна перечитка цены» и «поздний ответ
    не двигает конец назад»;
  - `session-reconcile` — блок «a session pushed over the socket»;
  - `ChatProvider` — событие передаётся дальше.
- `use-paid-session.test`: деревья теперь размонтируются после каждого теста. Иначе живые подписки прошлых тестов
  слышат события следующих.
- prettier — по своим файлам. `ChatProvider.test.tsx` был не по prettier на develop: свои строки добавлены, чужие
  не переформатированы.

## Известное, не трогал

- Предупреждение `act(...)` в старом тесте «offers to extend once the block is nearly over» (чтение цены в
  последние минуты) — было и до задачи.
- `node_modules` слота переустановлен (`npm ci`): стоял `@aura/contracts` 0.41.0 при пине 0.43.0.

## Дальше

Ревью манора → коммит по слову владельца → мёрж манором → проверка §8 спеки.

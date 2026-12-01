# AURAT-0226-009 — execute

Date: 2026-12-01. Ветка `feature/AURAT-0226-web-guest-funnel` (от develop `7f983b9`), не закоммичено
— ждёт ревью владельца в IDE.

## Код (aura-web)

- **Вход снят с воронки:**
  - `pages/home/model/use-home-page.ts` — Ask: вопрос во вкладку → `navigate(/match)`, без гейта.
  - `pages/match/model/use-match-page.ts` — Book открывает шторку сразу; возврат `?book=<id>`
    больше не ждёт «вошёл».
  - `pages/advisor/model/use-advisor-page.ts` — Book / All dates открывают шторку сразу; ссылка
    `?book=1` открывает её и гостю (`enabled` = советник известен).
  - `widgets/advisor-card/model/use-advisor-card-link.ts` — Book — обычная ссылка; гейт только у
    Chat free.
  - Удалены `features/require-auth/model/use-gate-on-arrival.ts` (без потребителей) и причина
    `ask` (`shared/model/dialog.ts` `AUTH_REASONS`) со строками `title.ask`, `sub.ask`,
    `name.continue.ask` в 24 языках `auth-by-phone`.
- **Гейт на оплате** — `widgets/book-sheet/model/use-book-sheet.ts`: `useGate`; пока `blocked`
  (гость или без имени) в `usePay` уходит `signIn`: сохранить увиденную цену и
  `gate({ reason: 'book', to })`; `to` — собственный URL шторки над профилем, `/match?book=<id>`
  над `/match`, иначе текущий. Здесь же потом встанут события Meta.
- **`features/pay`:** `usePay({ signIn, repriced })` — при `signIn` кнопка вызывает его, карта не
  стартует, галочки нет; `identifying` (Firebase не ответил) — кнопка неактивна, запрос не
  уходит; `repriced` → один раз `error = 'priceChanged'`. `PayActions` у гостя — одна кнопка
  «Confirm & pay $X» / «Pay $X & start now», без строки баланса. Логика 0216 не тронута.
- **Увиденная цена** (`features/book-session`): `lib/quote.ts` (`parseQuote`, `isRepriced`),
  `draft-store.ts` (`saveQuote` / `loadQuote` / `forgetQuote`, `forgetDraft` стирает и её);
  `useBookSession` читает запись при открытии и стирает её (одноразовая), сравнивает с первой
  ценой только того же советника и блока; `keepQuote()` — для гейта.
- **Найденный баг возврата (исправлен):** `useBookSheetOnArrival` не открывал шторку после входа.
  1) Адрес возврата совпадает с адресом шторки — эффект не видел новой записи: в зависимостях
  теперь `location.key`. 2) После сброса кэша при входе эффект срабатывал на записи самого
  диалога, стирал её пометку и залипал: приход по ссылке теперь действует только на обычной
  записи (`isDialogEntry(state)` → ждать хоста).
- **Сохранённый вход:** `pending-sign-in.ts` — `reason` с `.catch(null)`: запись с `ask` после
  выката восстанавливает вход без причины.

## Отклонение от спеки (поведение, не код)

× в окне входа: над профилем гость возвращается **в шторку** с тем же выбором (хост диалогов
переносит адрес шторки на запись профиля, и она открывается по ссылке); над `/match` — остаётся
на списке, Book снова открывает шторку с тем же выбором (черновик). В спеке было «остаётся на
странице» для обоих. Оставил как есть — возврат в шторку лучше для воронки; закреплено тестами.

## Тесты

- Новый `app/__tests__/guest-funnel.test.tsx` (10): шторка гостя без баланса и галочки; кнопка →
  вход `book`, брони нет, цена записана; после входа — та же шторка, баланс, пустая галочка, бронь;
  вернувшийся — `priceChanged` и $20; слот занят — `gone`; ссылка `?book=1&slot=` без входа;
  `/match` туда и обратно; без имени → шаг имени; × над профилем и над `/match`.
- `lib/__tests__/quote.test.ts`; `pending-sign-in.test.ts` (+ `ask` → `null`); обновлены
  `home.test.tsx`, `auth-dialog.test.tsx`, `use-gate.test.tsx`.
- lint (eslint + steiger) ✓, typecheck ✓, vitest 133 файла / 2310 ✓, build ✓.

## Документы

- `NAVIGATION.md` (общий, вне git; с «да» владельца): строки Get started, Ask, Tile · Book, Next
  slot / All dates, §2.3 строка гостя, заголовки по причине, guards, схемы воронок §3.1 / §3.2.
  Копия до правки — в scratchpad сессии.
- `AURAF-0020` — строка 004 и заметка UI 004 (`AURAT-0226`).
- Build rules — без изменений (правило 8 верно).

## Открыто

- `pay-actions.tsx` — тот же файл, что у web slave-1 (`AURAT-0216`); при правках там до мёржа —
  согласовать через манор.
- AURAI-0015 §3 и ID в строке 7 — правит манор при закрытии.

# AURAT-0226-010 — coordinator code review

Date: 2026-12-01. Ревью кода 009 — manor-1d (clean code, FSD, React); владелец: «да, передай».

Проверено манором: eslint + steiger, tsc, prettier, 27 файлов / 192 теста ✓; FSD чистый (гейт —
из виджета, `features/pay` получает колбэк); React по правилам.

Правки до коммита:
1. Карточка: Book — обычная ссылка без `onClick`; хук карточки — только Chat free, без `action`.
2. `PayActions`: гость — ранний return одним блоком; кнопка в `aria-live="polite"`.
3. `isRepriced(quote, priced)` — две цены одной формы; советник фильтруется в одном месте.
4. `forgetDraft` не стирает цену (одно действие на имя).
5. Цена гостя — отдельный хук `useGuestQuote(advisorId, block)` → `{ repriced, keepQuote }`,
   состояния — союзом строк.
6. `back` → `returnTo`, расчёт — чистой функцией в `widgets/book-sheet/lib/` с тестом; `signIn`
   — именованная константа над `usePay`.

Не трогать: две защёлки на `repriced`; `key` / `state` в зависимостях `useBookSheetOnArrival`.
В сообщении коммита — правка `pages/booked/config/locales/el.ts` (prettier на develop с
`AURAT-0121`, 8de93f5).

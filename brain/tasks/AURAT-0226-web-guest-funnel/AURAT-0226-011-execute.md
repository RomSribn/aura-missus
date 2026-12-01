# AURAT-0226-011 — execute (правки ревью кода манора)

Date: 2026-12-01. Шесть правок из 010, не закоммичено.

1. Карточка: `widgets/advisor-card/model/use-advisor-card-link.ts` → `use-advisor-chat-link.ts`
   (`useAdvisorChatLink`, `AdvisorChatLink = (event, advisorId)`); у Book в `advisor-card.tsx`
   нет `onClick`; проп `onLink` → `onChatLink`, в страницах `onCardLink` → `onCardChatLink`.
2. `PayActions`: гость — ранний return после хуков (ошибка, кнопка в `aria-live="polite"`,
   «You save»); у остальных вариантов проверок `signInFirst` больше нет.
3. `lib/quote.ts`: `isRepriced(quote, priced)` — блок и сумма; советник — только в `loadQuote`.
   Тест под новую сигнатуру.
4. `forgetDraft` снова стирает только черновик.
5. `model/use-guest-quote.ts`: `useGuestQuote(advisorId, block)` → `{ repriced, keepQuote }`,
   состояния `'pending' | 'same' | 'changed'`; `useBookSession` только отдаёт поля.
6. `widgets/book-sheet/lib/return-to.ts` — `returnToAfterSignIn` (+ 3 теста); в
   `use-book-sheet.ts` — именованная константа `signIn` над `usePay`.

Проверка: prettier ✓, lint (eslint + steiger) ✓, typecheck ✓, vitest 134 файла / 2313 ✓, build ✓.

В коммите упомянуть: `pages/booked/config/locales/el.ts` — только prettier (на develop файл не
проходил `prettier --check` с `AURAT-0121`, 8de93f5).

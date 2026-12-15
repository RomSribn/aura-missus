# AURAT-0279-008 — Правки по ревью манора

Date: 2026-12-15. Ревью манора (`review-slave`): блокеров нет, ожидание закрепления не виснет. Две мелочи по слову
владельца «Сначала мелочи, потом влить (Recommended)». Коммит веба `7198d28`, после `6acc793`.

1. **Тест на несколько потребителей закрепления сразу**, `use-daily-card.test.tsx`. Вместе смонтированы
   `useClaimGuestCard` (как `app/session`) и два `useDailyCard`, гостевая карта во вкладке. Проверено:
   - ровно один POST закрепления;
   - обе карты дня — из его ответа;
   - GET `/daily` нет;
   - `claiming` сессии гаснет.
   Без `takeGuestCard` (обычный `loadGuestCard`) тест падает — проверено.
2. `use-guest-card.ts`: условие ожидания разложено, `const claimAhead = isUninitialized && loadGuestCard() !== null;`
   → `return isLoading || claimAhead;`.

Прогоны:
- lint (eslint + steiger), typecheck, prettier — чисто;
- tarot / квиз / `/daily` / Home / app — 48 файлов, 1709 тестов зелёные.
- `src/app/__tests__/profile.test.tsx` → «Notifications: the offers switch…» иногда падает по тайм-ауту `findByRole('alert')`
  (1 из 4 прогонов). К задаче не относится: тест не трогает карту дня. На develop `3efd061` он падал так же
  (6 из 6 под той же нагрузкой машины).

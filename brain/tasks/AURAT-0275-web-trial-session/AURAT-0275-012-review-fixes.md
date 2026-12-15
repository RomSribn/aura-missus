# AURAT-0275-012 — Ревью манора по 011: имя признака, табличный тест, подсказка старта

Дата: 2026-12-15. Слот `slave-1`, ветка `feature/AURAT-0238-web-quiz-funnel`.

## Слово владельца (передал манор `manor-1d`, дословно)

«передай». Это замечания ревью манора (`review-slave`) к коммиту `0e2b6c4`.

## Правки

1. **Имя признака** (обязательно). Функция `onFreeTrial` переименована в `isFreeTrial`. Приставка `on…` в React
   читается как обработчик, а здесь вопрос; у сущности такие вопросы называются `isUpcoming`, `isPast`,
   `canReschedule`. Имя заменено везде:
   - `entities/session/lib/live-session.ts`;
   - `entities/session/index.ts`;
   - `session-banner.tsx`;
   - `use-chat-thread.ts`, включая комментарий;
   - тест.
2. **Табличный тест** (обязательно). В `live-session.test.ts` пять проверок `isFreeTrial` разнесены по строкам
   `test.each` с именами: ожидание ответа, отсчёт, продлённая, платная, запланированная. Каждая строка выводится как
   отдельный тест: `isFreeTrial: 'extended' → false`.
3. **Флаги `AgreementHint`** (по желанию, сделано). Правка не вышла за два файла:
   - `terms-agreement.tsx` вернулся к виду до `0e2b6c4` — без `starts` и `hintKeyOf`, только оплата;
   - `trial-actions.tsx` под кнопкой старта рисует `LockHint` из `@/shared` с `terms.hintStart`, пока
     `lock.locked`.

Отложено по слову манора: тест на «Online · free trial». Тесты приложения пока не умеют подставлять присутствие
советника.

## Проверки

- `npm run lint` (eslint + steiger): чисто.
- `tsc -b`: чисто.
- `prettier --check`: чисто.
- Vitest затронутого: 33 файла, 283 теста, все прошли. В прогоне:
  - `live-session.test.ts`;
  - `trial-extension`;
  - `quiz-funnel`;
  - `booking`;
  - `live-session.test.tsx`;
  - `features/pay`;
  - `entities/session`.

## Дальше

Коммит на ветке, SHA уходит манору. В develop вливают только после перепроверки манора и слова владельца.

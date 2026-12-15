# AURAT-0281-007 — Код (веб)

Date: 2026-12-15 · slave-1, ветка `feature/AURAT-0281-web-quiz-step-page-views` (от develop `646c134`). Не закоммичено,
всё застейджено — ждёт ревью манора.

## Файлы (только `app/`)

- `src/app/router/route-handle.ts`:
  - у `RouteHandle` новое поле `adSubPage?: (search) => string | null`;
  - `isAdPageView` заменён на `adPageOf(matches, location)`, который возвращает путь, путь + `?step=N` или `null`.
- `src/app/router/router.tsx`: `quizStep` на `/start`. Шаг читается через `parseStartSearch` из контракта `shared`.
  Ключ — `step=N` только для числа, intro и `?step=abc` дают `null`.
- `src/app/ad-measurement/use-ad-page-views.ts`: PageView уходит при смене ключа страницы, а не пути.
  `trackPixel('PageView')` по-прежнему без параметров.
- `src/app/__tests__/ad-measurement.test.tsx`: `describe('PageView — the quiz’s steps (AURAT-0281)')`, 4 теста:
  - intro → 1 → 2 → 4 → назад на 2 даёт 5 PageView;
  - `topic=`, `?step=abc` и intro после intro — та же страница;
  - `/start/result` — новый PageView, `?book=` на нём — нет. Вопрос кладётся через `saveQuestion`, иначе результат
    уводит на `/start`;
  - без «да» в Европе — ни одного PageView.

  Каждый вызов в тестах — ровно `['PageView']`.

## Проверки

- `npm run lint` (eslint + steiger) — чисто.
- `npm run typecheck` — чисто.
- `npm test` — 181 файл, 2955 тестов, всё зелёное.
- `npm run build` — собран. Предупреждение о чанке > 500 kB было и до задачи.
- Мутация: с ключом «только путь» два новых теста падают — тесты ловят старое поведение.
- Prettier — только на 4 изменённых файла.

## Открытое

- Нет. Проверка в рантайме (headless Chrome, очередь `fbq`, URL `?step=N`) — у манора после мёржа. Конверсии в Events
  Manager — у манора, по слову владельца.

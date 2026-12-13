# AURAT-0258-009 — Ревью манора, правки тестов, коммит

Дата: 2026-12-13. Ревью манора (скилл review-slave): код в порядке; манор сам прогнал lint +
steiger, typecheck и затронутые тесты (1043/1043). Два замечания к тестам.

Ответ владельца на вопрос манора «Передать слоту?», дословно: «Да, передать (Recommended)»
(в опции: «Слот правит тесты и коммитит, я перепроверяю. Мёрж спрошу отдельно»).

Правки:
1. `shared/i18n/__tests__/intl-plural-rules.test.ts` — убран «keep the code itself pt»: он
   проверял бандл, добавленный в самом тесте. Что берётся бандл pt, доказывает 1e6 → many
   (в en нет `n_many`).
2. `app/__tests__/app-shell.test.tsx` — новый случай: после `changeLanguage('pt')`
   `document.documentElement.lang` = `pt-PT`. Проверка на мутацию: без `intlLocale` в
   `init-i18n.ts` тест падает, с ним — проходит.

Проверки: `npm test` 156 файлов / 2665 тестов ✓, lint (eslint + steiger) ✓, typecheck ✓,
prettier ✓.

Коммит (по слову владельца выше) — в `feature/AURAT-0258-web-intl-locale`: master — код,
missus — шаги 001–009. Без push. Мёрж — после отдельного «да» владельца.

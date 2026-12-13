# AURAT-0259-007 — Код

Дата: 2026-12-13. Ветка `feature/AURAT-0259-app-pt-pt-plurals`, изменения в индексе слота, не закоммичены.

## Файлы

- `scripts/i18n/generate-plural-rules.mjs` — `CLDR_LOCALE = { pt: 'pt_PT' }`, `cldrOf(language)` для правила и
  категорий; ключ в выходе — `pt`. Комментарий: почему европейское. В шапку генерируемого файла — строка о pt_PT.
- `src/shared/lib/i18n/plural-rules.generated.ts` — перегенерирован: тело `pt` (`n == 1 && v0 ? 'one'`) и шапка.
  Повторный запуск генератора файл не меняет.
- `src/shared/lib/i18n/plural-rules.ts` — JSDoc `AuraPluralRules`: португальский — pt_PT при любом теге.
- `src/shared/lib/i18n/__tests__/plural-rules.test.ts` — сверка с ICU по `ICU_LOCALE[language]`
  (`formats.generated`, pt → pt-PT) вместо кода; `describe('Portuguese is European, pt_PT')`:
  0 / 1 / 2 / 0.5 / 1.5 / 1e6 → other / one / other / other / other / many; то же для тегов `pt`, `pt-PT`, `pt_PT`,
  `pt-BR` через `Intl.PluralRules`; свидетель от веба — ICU `pt` даёт 0 → one, наше — other; категории
  [one, many, other]; контроль en (0 / 1 / 2 / 1.5 → other / one / other / other).
- `src/shared/lib/__tests__/dates.test.ts` — строка через i18next: `relativeDayLabel` inDays на pt — «Daqui a 0 dias»,
  «Daqui a 1 dia», «Daqui a 2 dias»; en — «In 0 days», «In 1 day».

## Отступление от спеки

Проверка строки через i18next — в `dates.test.ts`, а не в `plural-rules.test.ts`: оттуда загрузка
`shared`-локалей — относительный путь на три уровня, его запрещает `no-restricted-imports`; в `dates.test.ts`
та же загрузка уже есть (польский).

## Проверка

- `npm run lint` — чисто; `tsc --noEmit` — чисто.
- Jest целиком: 306 наборов, 3903 теста — все прошли (в т. ч. `translations` — формы pt прежние).
- Контрольная: со старым `plural-rules.generated.ts` падают 5 тестов (сверка pt с ICU, три теста pt, строка в датах).

Только JS → обновление по воздуху. Дальше: ревью манора, коммит по слову владельца.

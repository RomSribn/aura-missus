# AURAT-0259-005 — Спека

Тип: задача (без фичи). Только JS → обновление по воздуху (`src/` + скрипт генерации; фингерпринт не задет).
Status: draft — ждёт ревью манора.

## Что меняем

1. `scripts/i18n/generate-plural-rules.mjs` — правило языка берётся по тегу CLDR, а не по коду:
   `const CLDR_LOCALE = { pt: 'pt_PT' }` (комментарий: Португальский — европейский, как `ICU_LOCALE` в
   `generate-formats.mjs`); `plurals[CLDR_LOCALE[language] ?? language]`, то же для `categories`.
   Ключ в выходе — по-прежнему `pt`. В шапке генерируемого файла — строка «pt — CLDR pt_PT».
2. `plural-rules.generated.ts` — перегенерировать (меняется только тело `pt` и шапка).
3. `plural-rules.ts` — в JSDoc `AuraPluralRules` одна фраза: португальский — европейский (pt_PT).
4. `__tests__/plural-rules.test.ts`:
   - сверка с ICU по тегу из `ICU_LOCALE` (`formats.generated.ts`: `pt` → `pt-PT`) вместо кода языка — один
     источник европейского тега для дат и плюралов; разойдутся — тест упадёт;
   - явный тест «Portuguese is European»: 0 → other, 1 → one, 2 → other, 1.5 → other, 0.5 → other,
     1 000 000 → many; и через i18next-путь `new Intl.PluralRules('pt')` / `'pt-PT'` / `'pt-BR'` — все европейские;
   - контроль en: 0 → other, 1 → one, 1.5 → other — без изменений.
5. Строка целиком через i18next (там же): `shared:day.inDays` на pt — 0 → «Daqui a 0 dias», 1 → «Daqui a 1 dia»,
   2 → «Daqui a 2 dias»; en — «In 0 days» / «In 1 day». Проверяет, что i18next доходит до нового правила.

## Не меняем

Код языка 'pt' (хранилище, i18next, нативный тег), строки переводов (все `_other` читаются с 0 и дробным),
`pluralCategoriesOf('pt')` (те же one / many / other), ordinal.

## Проверка

`npm run lint`, `npm run typecheck`, Jest: `plural-rules`, `translations`, `language`, i18n-тесты. Повторный
запуск генератора не меняет файл. Сверка правила и случаев с вебом `AURAT-0258` — до кода.

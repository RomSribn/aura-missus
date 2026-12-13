# AURAT-0258-008 — Execute

Дата: 2026-12-13. Ветка `feature/AURAT-0258-web-intl-locale` (master), не закоммичено —
ждёт ревью манора и слова владельца. Спека — `005` + ред. 2 `007`.

## Файлы (master)
- `shared/config/languages.ts` — `INTL_LOCALE_OVERRIDES = { pt: 'pt-PT' }`, `intlLocale()`;
  экспорт через `shared/config/index.ts` → `@/shared`.
- Через `intlLocale`: `shared/lib/dates.ts` (10 `DateTimeFormat`), `shared/lib/format.ts`,
  `entities/advisor/lib/rating.ts`, `entities/message/lib/when.ts`,
  `entities/message/lib/attachment.ts`, `features/auth-by-phone/lib/countries.ts`
  (`DisplayNames` — строкой вместо `[language]`, `Collator`),
  `features/send-message/model/use-composer.ts`, `shared/i18n/language-choice.ts`
  (`DisplayNames`, `toLocaleUpperCase`).
- `shared/lib/format.ts` — `currencyDisplay: 'narrowSymbol'` в `formatUsdMinor` /
  `formatUsdWhole`; комментарии про «US$» / «$US» переписаны.
- `shared/i18n/intl-plural-rules.ts` (новый) — `3rdParty`-модуль i18next, оборачивает
  `services.pluralResolver.getRule` → `getRule(intlLocale(code))`; подключён в `initI18n`
  (`.use(intlPluralRules)`), там же `<html lang>` = `intlLocale(code)`.
- `eslint.config.js` — в `baseSyntax`: первый аргумент `new Intl.*` / `Intl.*()` /
  `.toLocale*()` (второй у `localeCompare`) — литерал или `intlLocale(…)`; без аргументов —
  можно. Проба на временном файле: оба нарушения пойманы.
- `app/config/__tests__/i18n.test.ts` — правило поймало: проверка полноты плюралов спрашивает
  категории через `intlLocale(language)`, как теперь i18next (для pt набор тот же).

## Тесты
- `shared/config/__tests__/languages.test.ts` — `intlLocale`: pt → pt-PT; de, en, ga как есть;
  `pt-BR`, `xx` — как есть.
- `shared/lib/__tests__/dates.test.ts` — pt: «5/01», «terça, 5/01», «terça»,
  «terça-feira, 5 de janeiro», «18:30»; контроль de: «5. Jan.», «Di», «18:30».
- `shared/lib/__tests__/format.test.ts` — en «$1,234.50», pt «1234,50 $», fr «1 234,50 $»
  (NNBSP-группа), nl «$ 1.234,50», hu «1234,50 $», pt «12 345,67 $»; целые pt/fr «25 $»,
  nl «$ 25», en «$25».
- `shared/i18n/__tests__/intl-plural-rules.test.ts` — свидетель `Intl.PluralRules('pt')(0)` =
  one; pt через i18next: 0 → other, 1 → one, 2 → other, 0.5 / 1.5 → other, 1 000 000 → many;
  код остаётся `pt`; контроль en: 0 → other, 1 → one, 2 → other.
- `features/auth-by-phone/lib/__tests__/countries.test.ts` — «Irão», «Chéquia».

## Проверки
`npm test` — 156 файлов, 2665 тестов ✓; `npm run lint` (eslint + steiger) ✓; `typecheck` ✓;
`build` ✓; prettier по изменённым ✓.

## Сверка денег с приложением
Скрипт: таблицы `NUMBER_FORMATS` приложения против `Intl` `narrowSymbol` + `intlLocale` на
1234,50 / 1,99 / 12 345,67 и целых 25 — 24 языка, 0 расхождений.

## Открыто
- Отрицательные суммы: в приложении у долга свой знак (`AURAT-0166`); веб их в `formatUsd*` не
  передаёт — не трогал.
- Приложение по плюралам pt — `AURAT-0259` (сверка правила с её слотом — в переписке).

## Где правка плюралов видна (pt)
- Отзыв, счётчик символов (`write-review` `text.left`): на пределе «Resta 0 carácter» →
  «Restam 0 caracteres».
- Шторка фильтров (`advisor-filters` `sheet.show`): пустой результат «Mostrar 0 consultor» →
  «Mostrar 0 consultores».
Дробных count нет. Сверка правила со слотом приложения `AURAT-0259` (сессия «AURAT-0259
Португальские плюралы pt-PT»): у них make-plural `pt_PT`, те же случаи — совпадает.

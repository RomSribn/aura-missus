# AURAT-0258-007 — Spec, ред. 2

Status: approved (006) + расширение владельца. Ред. 1 (`005`) в силе; ниже что изменилось.

## Пп. 1–4 ред. 1 — без изменений
`intlLocale` в `shared/config/languages.ts` (`{ pt: 'pt-PT' }`), все вызовы `Intl` с языком
интерфейса — через него, `<html lang>` = `intlLocale(code)` (включено), защёлка ESLint.

## 5. Доллар — узкий «$» во всех языках (владелец, 006 п. 2; `AURAT-0174-014` приложения)
`formatUsdMinor` и `formatUsdWhole` (`shared/lib/format.ts`) — `currencyDisplay:
'narrowSymbol'`. Других мест с валютой в вебе нет (`currency: 'USD'` — только format.ts и
пиксель Meta, это не текст).

Сверка с таблицами приложения (`formats.generated.ts`, `NUMBER_FORMATS`: `usdPrefix` +
число с `group`/`minGroup`/`decimal` + `usdSuffix`) на 1234,50, 1,99, 12 345,67 и целых 25:
**24 языка из 24 совпадают, 0 расхождений** (Node 22.23, ICU 78).

Тесты: pt «1234,50 $», fr «1 234,50 $» (NNBSP-группа), nl «$ 1.234,50», hu «1234,50 $»,
целые pt «25 $»; контроль en «$1,234.50» / «$25».

Вне задачи (для сведения): отрицательные суммы — в приложении свой знак у долга (U+2212,
`AURAT-0166`); веб отрицательные суммы в `formatUsd*` не передаёт.

## 6. Плюралы pt по правилу pt-PT (владелец, 006 п. 3)
i18next спрашивает `new Intl.PluralRules(code)` с кодом как есть (`PluralResolver.getRule`),
а `pt` в CLDR — бразильский: 0 → `one`. `i18n.language` остаётся `'pt'`.

Как: модуль i18next типа `3rdParty` в `shared/i18n` (`intl-plural-rules.ts`), подключён в
`initI18n` через `.use(...)`. i18next зовёт `init(i18n)` у внешних модулей синхронно внутри
`init`, сразу после создания `services.pluralResolver` и до первого перевода; модуль
оборачивает `getRule`: `getRule(intlLocale(code), options)`. Кэш правил resolver'а ключуется
уже по `pt-PT`. Набор категорий у pt и pt-PT один (`one`, `many`, `other`) — ключи
переводов не меняются. Почему так, а не иначе:
- `lng: 'pt-PT'` — сломало бы `?lang`, хранилище, `isLanguage`, загрузку файлов;
- подмена глобального `Intl.PluralRules` — задела бы всё, а не i18next;
- `services.pluralResolver` в типах i18next — `any`, публичной опции для правила нет;
  `3rdParty` — штатная точка расширения, правка — одна функция.

Тест (`shared/i18n/__tests__/intl-plural-rules.test.ts`, на i18next из `vitest.setup`):
бандл с `n_one` / `n_many` / `n_other` для pt и `n_one` / `n_other` для en;
pt: 0 → other, 1 → one, 2 → other; en (контроль): 0 → other, 1 → one. И «свидетель»:
`new Intl.PluralRules('pt').select(0)` = `one` — без модуля было бы `_one`.

## Тесты ред. 1 — в силе
`intlLocale`; даты pt («5/01», «terça, 5/01», «terça», «18:30», «terça-feira, 5 de janeiro»)
и контроль de; `regionName('IR', 'pt')` = «Irão».

## Расхождения с приложением после задачи
- Плюралы: веб — pt-PT, приложение — до `AURAT-0259` бразильское (0 → `_one`).
- Английский en-US / en-GB — для сведения, не трогаем.

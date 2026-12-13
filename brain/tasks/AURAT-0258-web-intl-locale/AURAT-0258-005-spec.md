# AURAT-0258-005 — Spec: язык интерфейса → тег Intl (pt → pt-PT)

Тип: задача (без фичи). Status: draft — на ревью манора.
Основа: `AURAT-0258-004-context.md` (места, сверка с приложением).

## Что делаем

1. **Одно место — `shared/config/languages.ts`** (рядом с `LANGUAGES` и `isLanguage`):
   ```ts
   /** Where a language's CLDR default is not the one we speak: bare `pt` is Brazilian. */
   const INTL_LOCALE_OVERRIDES: Partial<Record<Language, string>> = { pt: 'pt-PT' };

   /** The tag `Intl` is given for a language on screen — `pt` → `pt-PT`, the rest as is. */
   export const intlLocale = (language: string): string =>
     (isLanguage(language) ? INTL_LOCALE_OVERRIDES[language] : undefined) ?? language;
   ```
   Принимает `string` — вызывающие передают `i18n.language`; незнакомый код проходит как есть.
   Экспорт через `@/shared`. Таблица переопределений, а не 24 строки тождеств: новый язык
   ничего не требует, если его CLDR-умолчание наше.

2. **Все вызовы `Intl` с языком интерфейса берут тег из `intlLocale`** — внутри форматтеров,
   ~50 мест в `ui/` / `model/` не трогаем:
   - `shared/lib/dates.ts` — 11 форматтеров;
   - `shared/lib/format.ts` — `formatUsdMinor`, `formatUsdWhole`;
   - `entities/advisor/lib/rating.ts`, `entities/message/lib/when.ts`,
     `entities/message/lib/attachment.ts`;
   - `features/auth-by-phone/lib/countries.ts` — `DisplayNames` и `Collator`;
   - `features/send-message/model/use-composer.ts` — `NumberFormat`;
   - `shared/i18n/language-choice.ts` — `DisplayNames` и `toLocaleUpperCase`.
   Не трогаем (не язык интерфейса): `Intl.DateTimeFormat().resolvedOptions().timeZone`,
   `en-US` в `entities/tarot/lib/local-date.ts`, `combobox-search.ts`.

3. **`<html lang>`** — `document.documentElement.lang = intlLocale(code)` в `init-i18n.ts`:
   браузер и экранный диктор читают страницу как `pt-PT` (голос, переносы, нативные поля).
   Вывод формы не меняется; **рекомендую, но это не Intl** — ревью может вычеркнуть.

4. **Защёлка в ESLint** (`baseSyntax`, `no-restricted-syntax`): ошибка, если первый аргумент
   `new Intl.*(…)` / `Intl.*(…)` / `.toLocale*(…)` / `.localeCompare(…, …)` — не литерал и не
   `intlLocale(…)`. Вызов без аргументов (часовой пояс) разрешён. Проверено на `Linter`:
   селектор ловит `new Intl.NumberFormat(language)` и `[language]`, пропускает
   `intlLocale(language)`, `'en-US'`, `()`. Сообщение: «Give Intl `intlLocale(language)` —
   bare `pt` is Brazilian (AURAT-0258)».

## Тесты (Vitest)

- `shared/config/__tests__/languages.test.ts`: `intlLocale('pt')` = `pt-PT`; `de`, `en` —
  как есть; незнакомый код — как есть.
- `shared/lib/__tests__/dates.test.ts`, pt (5 янв. 2027, 18:30 местного):
  `formatDayMonth` → «5/01», `formatShortDate` → «terça, 5/01», `formatWeekday` → «terça»,
  `formatTime` → «18:30», `formatLongDate` → «terça-feira, 5 de janeiro».
  Контроль `de`: `formatDayMonth` → «5. Jan.», `formatTime` → «18:30».
- `shared/lib/__tests__/format.test.ts`, pt: `formatUsdMinor(123450)` → «1234,50 US$»
  (NBSP), `formatUsdWhole(25)` → «25 US$». Контроль `de`: «1.234,50 $».
- `countries` / `languageName`: одна pt-проверка (`regionName('IR','pt')` → «Irão»).

Ожидания — значения ICU Node 22 (как у таблиц приложения); если jsdom/Node в CI даст другое,
тест пишется через `Intl` с `pt-PT` и сравнением «≠ pt», а не литерал. Проверки: `npm run
lint`, `typecheck`, `test`, `build`.

## Сверка с приложением — что разойдётся и после правки

После правки совпадают: «5/01», «terça», время, длинная дата, дата рождения, «jan.»,
числа (без группы в 4 знаках, NBSP), «4,9». Остаётся:

1. **Символ доллара.** Веб `currencyDisplay: 'symbol'` → pt «1234,50 US$» (и nl «US$ 1,99»,
   fr «1,99 $US»…). Приложение берёт `narrowSymbol` во всех языках → «1234,50 $». Не только
   pt, решение по деньгам — **предлагаю отдельной задачей** (веб на `narrowSymbol`, как
   приложение, или оставить). В этой задаче не меняю.
2. **Плюралы pt.** И веб (i18next → `Intl.PluralRules('pt')`), и приложение (make-plural `pt`)
   считают по-бразильски: 0 → `_one` («0 minuto»), в pt-PT — `_other`. Друг с другом
   совпадают, с «pt = европейский» — нет. Правка — на обе стороны (правило «фикс — в обе»),
   **отдельной задачей**; здесь i18next остаётся на `pt`.
3. **Английский.** Приложение пишет en-US или en-GB по региону телефона (`AURAT-0157-008`),
   веб — всегда `en` (US: «Jan 5»). К pt не относится — для сведения.
4. Только у веба, сверять не с чем: короткая дата с днём недели («terça, 5/01»), имя пояса
   («WET» вместо «GMT+0»), страны и языки в своём языке («Irão», «estónio»).

## Не трогаем
BFF `?lang=pt` (код контракта); Stripe `locale: 'pt'` (у Stripe это Португалия);
Firebase `auth.languageCode = 'pt'` (язык SMS — не Intl; если нужно — отдельный вопрос).
Строк не добавляем — переводы не меняются.

## Вопросы на ревью
- П. 3 (`<html lang="pt-PT">`) — включать?
- Расхождения 1 и 2 — завести задачами (ID выдаёт aura-app-manor) или оставить?

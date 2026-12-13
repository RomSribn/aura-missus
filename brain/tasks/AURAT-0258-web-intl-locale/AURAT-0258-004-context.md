# AURAT-0258-004 — Context

Дата: 2026-12-13. Веб: develop `7e0c144`. Приложение: develop `7cd4793`. Node 22.23 (ICU 78).

## Где язык уходит в Intl (веб, без тестов)

| Место | Что |
|---|---|
| `shared/lib/dates.ts` | 11 форматтеров `Intl.DateTimeFormat(language, …)` — время, день недели, день, длинная дата, дата рождения, интервал, имя пояса, месяц, «день месяц», короткая дата |
| `shared/lib/format.ts` | `formatUsdMinor`, `formatUsdWhole` — `Intl.NumberFormat` currency USD |
| `entities/advisor/lib/rating.ts` | `formatRating` — NumberFormat |
| `entities/message/lib/when.ts` | дата в списке переписок — DateTimeFormat |
| `entities/message/lib/attachment.ts` | `formatFileSize` — NumberFormat unit |
| `features/auth-by-phone/lib/countries.ts` | `Intl.DisplayNames` (страны) + `Intl.Collator` (сортировка) |
| `features/send-message/model/use-composer.ts` | `Intl.NumberFormat(i18n.language)` — счётчик символов |
| `shared/i18n/language-choice.ts` | `languageName`: `Intl.DisplayNames` + `toLocaleUpperCase(inLanguage)` |
| `shared/i18n/init-i18n.ts` | `document.documentElement.lang = code` — не Intl, но тот же тег для браузера и экранного диктора |

Не язык интерфейса (не трогаем): `Intl.DateTimeFormat().resolvedOptions().timeZone`
(`time/time-zone.ts`, `use-phone-step.ts`), `entities/tarot/lib/local-date.ts` (фиксированный
`en-US` для разбора частей), `combobox-search.ts` (`toLocaleLowerCase()` без языка).
Плюралы — i18next сам зовёт `Intl.PluralRules(lng)` с `lng = 'pt'`.

~50 мест в `ui/` и `model/` передают `i18n.language` / `useCurrentLanguage()` в эти
форматтеры — они не меняются, если преобразование живёт внутри форматтеров.

## pt против pt-PT на одних значениях (5 янв. 2027 18:30, 1234,50 $ …)

| Что | `pt` сейчас | `pt-PT` | Приложение (`formats.generated.ts`, `ICU_LOCALE.pt = 'pt-PT'`) |
|---|---|---|---|
| день + короткий месяц | 5 de jan. | 5/01 | 5/01 (`shortDate`) ✓ |
| день недели коротко | ter. | terça | terça (`weekdaysShort`) ✓ |
| короткая дата с днём недели | ter., 5 de jan. | terça, 5/01 | — (только веб) |
| время | 18:30 | 18:30 | {h}:{n} ✓ |
| длинная дата | terça-feira, 5 de janeiro | = | {w}, {d} de {m} ✓ |
| дата рождения | 21 de maio de 1994 | = | {d} de {m} de {y} ✓ |
| месяц коротко | jan. | jan. | jan. ✓ |
| деньги | US$ 1.234,50 | 1234,50 US$ | 1234,50 $ ✗ (символ) |
| целые деньги | US$ 25 | 25 US$ | 25 $ ✗ (символ) |
| число 1234 / 12345 | 1.234 / 12.345 | 1234 / 12 345 (NBSP) | minGroup 2, группа NBSP ✓ |
| рейтинг | 4,9 | 4,9 | ✓ |
| имя пояса | GMT+0 | WET | — (только веб) |
| страны | Irã, Tchéquia, Armênia… | Irão, Chéquia, Arménia… (68 стран отличаются) | приложение — английская таблица |
| имена языков | estoniano | estónio | — |
| PluralRules(0) | one | other | приложение: make-plural `pt` = one (бразильское правило) |

Контроль `de`: «5. Jan.», «1.234,50 $», «18:30» — не меняется.

## Прочее
- Stripe: `stripeLocale('pt')` = `'pt'` — у Stripe `pt` это Португалия (`pt-BR` отдельно). Не трогаем.
- Firebase `auth.languageCode = language` (язык SMS) — не Intl; отдельный вопрос.
- BFF `?lang=pt` — код контракта, не тег Intl. Не трогаем.
- ESLint: `no-restricted-syntax` уже есть (`baseSyntax`) — туда можно добавить запрет.

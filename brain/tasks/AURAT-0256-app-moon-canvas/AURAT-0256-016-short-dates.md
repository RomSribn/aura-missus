# AURAT-0256-016 — Короткие даты Луны, как на вебе и холсте

2026-12-13. Решение владельца (через манор): «давай сначала Jan 5». Даты Луны в приложении теперь короткие, как на
вебе и на холсте.

## Что сделано

`shortDateLabel` (`shared/lib/dates.ts`, en «Jan 5») вместо `dayMonthLabel` в трёх местах:
- `MoonCard`: «Your moon holds until Jan 5»;
- `MoonCard`, текст убывания: «On Dec 15 it becomes Young Moon, −3%.»;
- пуш об убывании (`features/push/model/moon-reminders.ts`): «On Jan 7 your discount drops from 5% to 3%.».

`dayMonthLabel` не тронут: им пишет eyebrow на Home. В комментариях `en.ts` (moon и push) пример даты для
переводчика теперь «Jan 6» / «Jan 7». Строки переводов не менялись.

## Сверка с вебом

Веб пишет эти даты через `formatDayMonth` = `Intl.DateTimeFormat(lang, { day: 'numeric', month: 'short' })`.
Сравнил с `shortDateLabel` на 24 языках, даты 5 января и 15 декабря (веб — ICU Node 22, ICU 78.2):
- **23 языка совпадают**, в том числе запрошенные: de «5. Jan.», fr «5 janv.», cs «5. 1.». Тексты «holds until»
  в de / fr / cs у приложения и веба дословно одинаковые.
- **pt расходится.** Приложение пишет «5/01» (европейский португальский, CLDR pt-PT, как велят правила сборки).
  Веб передаёт в `Intl` тег `pt` и получает бразильский формат «5 de jan.». Это общая особенность веба, а не Луны.
  Код я не подгонял, вопрос передан манору.

## Тесты

- `MoonCard.test.tsx`: «Your moon holds until Jan 9», «On Jan 10 it becomes Young Moon, −3%.». Новый тест на de,
  где день стоит перед месяцем: «Dein Mond bleibt bis 9. Jan.», «Am 10. Jan. wird dein Mond zu».
- `moon-reminders.test.ts`: «On Jan 10 your discount…»; в немецком тесте «Am 10. Jan. sinkt dein Rabatt».

## Проверки

- `npx tsc --noEmit`: чисто.
- `npm run lint` (`--max-warnings 0`): чисто.
- Prettier на изменённых файлах: чисто.
- Jest (moon, push, shared, app/i18n, home): 99 наборов, 2124 теста, всё зелёное.

## Дальше

Ревью манора пройдено. Владелец: «комит и релиз обоих». Про pt: формат приложения правильный (pt-PT), веб
правится отдельной задачей. Только JS, обновление по воздуху.

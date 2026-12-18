# AURAT-0308-005 — Спека: несостоявшаяся проба на `/sessions`

Тип: задача (исправление), фича — AURAF-0020. Status: approved (006).

## Правило

Проба не состоялась: `status === 'FINISHED'`, есть `trial`, `trial.clockStartedAt === null` — бесплатные минуты так и
не пошли. Одна функция `trialNeverRan(session)` в `entities/session/lib/trial.ts`, то же правило и имя, что в
приложении (AURAT-0307). Это факт сервера, а не список исходов: верно для `away`, `unanswered`, `no_show`, для исхода,
который добавят позже, и для пробы, которую человек закрыл сам до первого ответа (BFF пишет ей `used`, `ENDED_EARLY`).
`trial.outcome` выбирает только строку причины (таблица в `config/`).

## Что меняется

| Место | Сейчас | Станет |
|---|---|---|
| Past, строка | «18 Dec · 68 min» | «18 Dec · Didn’t take place» |
| Past, действия | «Leave a review» / «Reviewed», «Book again» | только «Book again» |
| Экран, надпись над именем | «Completed» | «Didn’t take place» |
| Экран, дата | «Friday, 18 December · 3 min» | «Friday, 18 December» |
| Экран, «Paid from balance» | ~~$7.80~~ $0.00 | $0.00 |
| Экран, «You saved $7.80» | есть | нет |
| Экран, причина | нет | одна строка под суммой (ниже) |
| Экран, действия | Open chat, отзыв, Book again | Open chat, Book again |

Причина (без «забронируйте снова» — см. 004):

- `away` — «{{name}} replied while you were away. Your free minutes weren’t used.»
- `unanswered` — «Sorry — {{name}} couldn’t reply in time. Your free minutes weren’t used.»
- `no_show` и остальные — строки нет: причина клиенту неизвестна.

Не меняется: проба, чьи минуты пошли, платные сессии, тред чата.

## Решение для манора

**Р1. Какие исходы.** Владелец говорил об `away`. `unanswered` и `no_show` сломаны тем же местом и так же.
- A (рекомендую) — все три: та же функция, +1 строка причины. Иначе человек, которому советник не ответил, по-прежнему
  видит «Completed · You saved $7.80», а второй away (`no_show`) — снова старый экран.
- B — только `away`, остальное отдельной задачей (тогда к правилу добавится условие на исход).

Если A выходит за слова владельца — спросить у него. Близнец рекомендует то же.

## Тексты

Новые ключи: `session:past.notHeld`, `session-detail:hero.notHeld`, `session-detail:notHeld.away`,
`session-detail:notHeld.unanswered`. Причины — дословно строки приложения `trial.again.away` и
`trial.again.unanswered` (уже переведены на 24 языка), чтобы клиенты говорили одно. Новая только фраза «не состоялась»,
её переводит веб, приложение берёт отсюда:

| | hero | | hero | | hero |
|---|---|---|---|---|---|
| en | Didn’t take place | fr | N’a pas eu lieu | nl | Niet doorgegaan |
| bg | Не се състоя | ga | Níor reáchtáladh | pl | Nie odbyła się |
| cs | Neuskutečnilo se | hr | Nije održana | pt | Não se realizou |
| da | Ikke gennemført | hu | Elmaradt | ro | Nu a avut loc |
| de | Hat nicht stattgefunden | it | Non si è svolta | sk | Neuskutočnilo sa |
| el | Δεν πραγματοποιήθηκε | lt | Neįvyko | sl | Ni bila izvedena |
| es | No se realizó | lv | Nenotika | sv | Genomfördes inte |
| et | Ei toimunud | mt | Ma saritx | fi | Ei toteutunut |

В списке — та же фраза, с прописной, после «{{date}} · » (целой строкой, не склейкой).

## Тесты

- `trial.test.ts`: `trialNeverRan` — три исхода, незнакомый и закрытая человеком до ответа — да; минуты шли, ещё
  ждёт (`ACTIVE`), не проба — нет.
- `sessions.test.tsx`: away в Past и на экране (нет минут, «Completed», «You saved», зачёркнутой цены, отзыва; есть
  фраза, причина, Book again); `unanswered` и `no_show`; контроль — `used` как сейчас.
- `i18n.test.ts` и typecheck держат полноту 24 языков.

Гейт: lint + steiger, prettier и `no-nested-ternary` на изменённых файлах, typecheck, тесты, build. Живая проверка —
манор на web-dev.

# AURAT-0330-007 — Сделано

2026-12-30, ветка `feature/AURAT-0330-web-no-answer-refund`. Не закоммичено, застейджено для ревью. Мёржа не было.

## Код

| Что | Где |
|---|---|
| Условие `refundedUnanswered` и `neverTookPlace` (оно же или несостоявшаяся пробная) | `entities/session/lib/refunded.ts` (новый) |
| Строка в прошедших | `isPast` в `session-state.ts`, `past-session-row.tsx`, `sessions-page.tsx` |
| Кошелёк, цены и слоты после события и ответа `/finish` | `session-cache.ts`, `movedBy` |
| Цены в догоне | `refreshPricing`, `use-live-socket.ts` |
| Страница сессии | `widgets/session-detail`: сумма, причина, «Book again», без отзыва |
| Окно завершения | `features/finish-session`: «Your money is back» с суммой; и если правило сработало при открытом окне |
| Нет «What stopped you?» после возврата | `use-extend-sheet.ts`; `useCardTopUp` теперь отдаёт `goesOn` |
| Пять строк на 24 языках | `session-detail`, `finish-session` |

Правки манора внесены: первое предложение причины взято из `notHeld.unanswered` каждого языка дословно; комментарий у
`isUpcoming` и описание `full` в `catch-up.ts` обновлены.

`isPast` пришёл из приложения, теперь он у веба свой: в приложении таких сессий в списке нет. Это записано в комментарии.

## Проверено

- lint со Steiger, typecheck, prettier, `no-nested-ternary` на изменённых файлах, build — чисто. Тесты: 215 файлов, 3524, все
  зелёные.
- Вопрос «What stopped you?»: без правки тест видит окно вопроса после возврата, с правкой его нет. Так только с ценой
  продления от сервера (`extension-pricing`); без неё вопроса не было и раньше.

## Не проверено

- Вживую ничего: правила 2 на bff-dev ещё нет. Список живых проверок — в конце `005`.
- Переводы сделаны по словам, которые уже есть на сайте; носители языка их не читали.

## Манору

Если нужно, в правила сборки (Payments, «One question after a payment left unpaid») добавить: не после возврата за молчание.

Дальше: ревью координатора, затем мёрж по слову владельца.

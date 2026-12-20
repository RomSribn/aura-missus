# AURAT-0311-008 — Исполнение

Дата: 2026-12-20. Не закоммичено, всё в индексе `master` и `missus`. Дальше — ревью манора.

## Сделано

- `features/pay/config/pay-reason.ts` — шесть ответов, пауза 7 дней, ключ `aura.pay-reason-asked-at`, 2 с на «спасибо».
- `features/pay/lib/pay-reason.ts` — можно ли спросить, порядок ответов, строка про пробу, параметры диалога.
- `features/pay/model/left-payment.ts` — слайс `leftPayment`: оставленная попытка (`paymentId`, `context`, `page`), только в памяти.
- `model/use-card-session.ts` — `shown` у сессии: способы оплаты были на экране. Размонтирование с `shown` и без
  `confirming` → `onLeft`. Логика `/cancel` и причины не менялись.
- `model/use-card-checkout.ts` — `context`, `leftWithPage`, `goesOn()`; то же протянуто через `use-card-top-up`,
  `use-top-up-sheet`, `use-pay`, `use-extend-sheet`, `use-extend-bar`.
- `widgets/book-sheet` — «Choose advisor» и «Your question» зовут `goesOn()`: человек идёт дальше, не спрашиваем.
- `model/use-pay-reason-prompt.ts` (в `app-layout`) — ждёт, пока шторка и её запись истории уйдут, ставит отметку,
  открывает `pay-reason` и один раз шлёт `answer: null`. Отметка не записалась — не спрашивает.
- `model/use-pay-reason.ts`, `ui/pay-reason-sheet.tsx` — вопрос, касание → второй запрос, «Thanks», закрытие через 2 с.
- `api/card-top-up-api.ts` — `answerLeftPayment`, `POST …/leave-answer` → 204.
- `entities/session` — `useHadTrial` (проба, чьи минуты шли).
- Строки: `pay.reason`, 9 ключей × 24 языка, без согласования с родом.

## Найдено при самопроверке и исправлено

- Список сессий мог прийти, когда вопрос уже на экране: строка про пробу вставала в середину и сдвигала ответы под
  пальцем. Теперь поздняя строка встаёт последней; для `trial_extension` она есть сразу.
- После ответа нажатая кнопка исчезала, и фокус уходил из диалога. Теперь он на «Thanks».

## Проверки

lint + steiger, prettier, typecheck, 3407 тестов, build — зелёные. Новые тесты: `app/__tests__/pay-reason.test.tsx`,
`features/pay/lib/__tests__/pay-reason.test.ts`, `hadTrial` в `trial.test.ts`. В пяти старых файлах тестов оплаты
браузер помечен как «уже спрошен» (`askedLately`): они проверяют другое.
Вживую не проверено — это делает манор на web-dev.

## Открыто

- **Контракты.** `package.json` всё ещё на `v0.52.0`; проверки шли на черновике `v0.53.0` из клона, скопированном в
  `node_modules`. Без тега `v0.53.0` чистый `npm ci` + typecheck упадёт. Тег → пин отдельным коммитом.
- **Privacy (`007`), п. 1.** Текст: закрыли без ответа — «we keep only that we asked». По описанию сервера первый запрос
  пишет ещё время и место ухода. Нужно поправить до публикации.
- **Privacy, п. 1.** Место — «a booking, a top-up or an extension»; сервер отличает и продление бесплатной пробы.
- Порядок выкладки: Privacy → контракты и BFF на проде → веб.

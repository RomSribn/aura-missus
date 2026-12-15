# AURAT-0275-011 — Текст пробы: шапка треда и подсказка под кнопкой старта

Дата: 2026-12-15. Слот `slave-1`, ветка `feature/AURAT-0238-web-quiz-funnel`.

## Слово владельца (передал манор `manor-1d`, дословно)

«Поправить 1 и 2 (Recommended)». Это две находки живого прогона на web-dev (`AURAT-0275-010`). Третью находку
владелец решил оставить как есть: вторая галочка в шторке после «Other ways to pay».

## Правки

1. **Шапка треда во время пробы.** Раньше под именем советника стояло «Paid session» или «Online · paid session».
   Теперь, пока идут минуты самой пробы, там «Free trial» или «Online · free trial». Это касается и ожидания первого
   ответа. После платного продления шапка снова говорит «Paid session», одновременно с баннером.
   - Источник правды один: `onFreeTrial(live)` в `entities/session/lib/live-session.ts`. По нему баннер решает
     «FREE TRIAL» / «PAID SESSION LIVE», по нему же шапка (`modeOf` в `use-chat-thread`) и полоса продления
     (`trialBarId`). Прежние две копии `bookedMinutes <= trial.minutes` убраны.
   - Вложенный тернарник шапки убран (правило 10). Вместо него таблица `HEADER_STATUS` в
     `widgets/chat-thread/config/thread.ts`: режим `free` / `paid` / `trial` × `online` / `offline`. Вид отдаёт
     `mode`.
   - Новые ключи `chat-thread`: `onlineTrial`, `trial`. Слова те же, что у баннера (`banner.trial.eyebrow`) в
     каждом языке.
2. **Подсказка под запертой кнопкой «Start free N minutes».** Было «Tick the box above to pay.», стало «Tick the
   box above to start.».
   - Новый ключ `pay` → `terms.hintStart` с пометкой `@sensitive legal`.
   - `AgreementHint` получил `starts`. Ключ выбирает `hintKeyOf` с ранними return, тернарник убран. `TrialActions`
     передаёт `starts`.
   - Платные места не изменились, там по-прежнему «…to pay»: шторка и полоса продления, обычная запись.

Все строки переведены на 23 языка.

## Тесты

- `trial-extension.test.tsx`:
  - шапка «Free trial» в ожидании первого ответа;
  - шапка «Free trial» во время отсчёта, а после оплаты продления «Paid session»;
  - продлённая проба при открытии треда показывает «Paid session» и «Paid session live».
- `live-session.test.tsx`: у обычной платной сессии шапка «Paid session», без «Free trial».
- `live-session.test.ts`: `onFreeTrial` на пяти случаях — ожидание, отсчёт, продлённая проба, платная сессия,
  запланированная проба.
- `quiz-funnel.test.tsx`: под кнопкой старта пробы «Tick the box above to start.», а не «…to pay». После галочки
  подсказка уходит.
- `booking.test.tsx`: у платной записи «…to pay», без «…to start».

## Проверки

- `npm run lint` (eslint + steiger): чисто.
- `npm run typecheck`: чисто.
- `npx vitest run`: 177 файлов, 2856 тестов зелёные.
- `prettier --check`: чисто.

## Дальше

Коммит на ветке, SHA уходит манору. В develop вливают только после ревью манора и слова владельца.

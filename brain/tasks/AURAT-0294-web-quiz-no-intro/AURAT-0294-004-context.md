# AURAT-0294-004 — Контекст

Date: 2026-12-17. Код — `master` на develop `727e0dc`.

## Квиз (`pages/start`)

- `config/start.ts`: `STEPS = ['intro', 'name', 'birth', 'sign', 'area', 'situation', 'question', 'card']`. Номер
  `?step=` — индекс в `STEPS`; `STEP_EVENTS` 1–7 → `QuizStep1…7`, у intro события нет.
- `lib/steps.ts`: `resolveStep(null)` → `intro`; `progressOf(intro)` = 0, полоса прогресса на intro скрыта.
- `model/use-quiz-route.ts`: `?step=` вне пути / не готовый → `replace` на первый недостающий шаг; `/start` без
  `?step=` URL не трогает (utm и `fbclid` остаются в адресе). `backHome` — только на intro.
- `ui/intro-steps.tsx` `IntroStep`: eyebrow «Free · about a minute», заголовок и текст (варианты `card` / `plain`),
  билет — `CouponTicket` «First N minutes free» (если BFF даёт пробные минуты, `AURAT-0273`) или `SeasonTicket`
  с процентом, кнопка «Start», «No sign-up needed to see your match.». `NameStep` — заголовок, текст, поле с
  `autoFocus`, Continue, Skip.
- Билет `CouponTicket`: высота 84 px.

## Высота первого вопроса на 390 × 664 (токены телефона)

Nav 58 + отступ 21 + строка Home/прогресс 44 + 24 + eyebrow ~16 + 18 + билет 84 + 18 + заголовок и текст ~86 + 18 +
поле ~80 + 16 + Continue 52 ≈ **553 px** до низа Continue, Skip ≈ 615. Влезает без сжатия билета — если не открыта
клавиатура.

## Баннер cookies (`features/cookie-consent`)

- Показ — только где спрашиваем первыми (`AURAT-0280`): `Europe/*`, `Atlantic/*`, `Etc/*`, `UTC`, заморские
  территории ЕС, пустой пояс. **Телефон в США (пояс `America/…`) баннера не видит**, пиксель у него идёт с первого
  визита (пока нет «нет» и GPC).
- Значит, в брифе «события Meta — только у принявших cookies» для этой кампании не так: у трафика США события не
  зависят от баннера. Разрыв 138 открытий (BFF) → 15 `QuizStep1` (Meta) объясняется заставкой, а также другим окном
  (BFF — с утра, события — с 13:14 UTC 16.12), блокировками в браузере, GPC.
- Баннер — `position: fixed` внизу, ~230–250 px на телефоне. В Европе на 664 px он закрыл бы поле и Continue.

## Счёт открытий без согласия

- Гостевой квиз при первом показе в вкладке просит карту дня: `GET /v1/tarot/daily/guest` (BFF `AURAT-0272`,
  pino-http пишет каждый запрос). Это и есть «138 гостевых открытий». Карта хранится во вкладке, повторно не просится.
- Запрос уходит при любом шаге, в том числе на заставке, — значит, после задачи он по-прежнему = «открыл квиз».
  Шагов между открытием и результатом BFF не видит.

## Тесты, которые трогает задача

`pages/start/lib/__tests__/steps.test.ts`, `app/__tests__/ad-measurement.test.tsx` (PageView `AURAT-0281`, события
`AURAT-0282`), `app/__tests__/quiz-funnel.test.tsx` (нажимают «Start»).

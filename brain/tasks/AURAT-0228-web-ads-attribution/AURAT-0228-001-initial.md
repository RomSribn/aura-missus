# AURAT-0228-001 — initial

Date: 2026-12-07
Context: aura-web-manor, slave-2, branch `feature/AURAT-0228-web-ads-attribution`
(master + missus), база develop `c1a5d23`, missus `96eec47`. ID выдан в aura-app-manor
(manor-1d), здесь не минтится.

## Слова владельца (координатору, дословно)

«запускай отрибучию для рекламы»

## Что передал манор aura-app-manor (manor-1d)

- Источник — `investigations/AURAI-0015-web2app-funnel`, §3–4 и §8–10. Решения владельца
  2026-11-30: D1 = W1 (баннер согласия для всех стран); D2 — вход на шаге оплаты (сделано в
  AURAT-0226); D4 — только Meta. Эта задача — п. 4 списка «Задачи после решений».
- Пара в BFF: AURAT-0227 (aura-bff-manor, slave-2) — контракты (источник, согласие) и
  Conversions API. Новые поля веб берёт оттуда.

### Скоуп (aura-web)

1. Баннер согласия при первом визите — для всех. «Accept» и «Reject» одинаково заметны, плюс
   «Settings». В подвале «Cookie settings» — передумать. Строки на 24 языках.
2. Пиксель Meta грузится только после «Accept»; ID датасета — из env. События: PageView по
   маршрутам, InitiateCheckout, CompleteRegistration (вход на шаге оплаты), Purchase (успешное
   пополнение). `event_id` = paymentId, тот же, что у CAPI в BFF (дедупликация).
3. UTM и fbclid: до согласия на устройстве не сохраняются; после «Accept» — первое касание;
   первое касание и флаг согласия уходят в BFF со входом и стартом оплаты (поля из контрактов
   AURAT-0227).
4. `?topic=<тема>` у `/#ask` — тема вопроса ссылкой под креатив (сейчас `parseMatchSearch`
   знает только `book`).
5. CSP (`deploy/web/headers.conf`) — домены пикселя.
6. Всё за флагом сборки, по умолчанию выключено.

### Ограничения

- Privacy §12 сейчас обещает «no analytics or advertising cookies … we will ask for your
  consent first». На прод пиксель выходит только вместе с новой Privacy §12 (тексты —
  координатор).
- Реклама ведёт на `/#ask`, не на `/promo/:code`.
- Проверить во встроенном браузере Instagram / Facebook.
- До живой проверки на web-dev от владельца: датасет (пиксель) в Meta и домен в Meta Business.

### Порядок

Спека → ревью координатора (manor-1d) → «да» владельца → код. Мёрж — только с «да» владельца.

## Дальше

002-check.

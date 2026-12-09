# AURAT-0227-001 — initial

Date: 2026-12-07
Context: aura-bff-manor, slave-2, branch `feature/AURAT-0227-ad-attribution`
(master + missus), база develop `ffa420f`, missus `96eec47`. ID выдан в aura-app-manor
(manor-1d), здесь не минтится.

## Слова владельца (координатору, дословно)

«запускай отрибучию для рекламы»

## Что передал координатор aura-app-manor (manor-1d)

- Источник: `investigations/AURAI-0015-web2app-funnel`, §4 и §8–10. Решения владельца
  2026-11-30: D1 = W1 (баннер согласия всем), D2 — вход на шаге оплаты (сделано в
  AURAT-0226), D4 — только Meta. Эта задача — п. 3 списка «Задачи после решений».
- Параллельно веб: AURAT-0228 (aura-web-manor, slave-2) — новые поля контрактов берёт отсюда.

Скоуп (aura-contracts + aura-bff):

1. Источник пользователя: UTM (source, medium, campaign, content, term), fbclid → fbc, fbp,
   первая страница, время первого визита. Веб присылает вместе со входом и со стартом
   оплаты. Пишется один раз — первое касание. Только для давших согласие.
2. Согласие на рекламные cookie и измерение: Accept / Reject, версия текста, время.
   Хранится у пользователя. Посмотреть таблицу consents (AURAT-0216, append-only) —
   возможно, ещё один вид согласия в ней.
3. Meta Conversions API — только для согласившихся. События: CompleteRegistration (первый
   вход, теперь на шаге оплаты), InitiateCheckout (старт пополнения картой), Purchase
   (зачисление по вебхуку Stripe, value/currency в USD). event_id общий с пикселем веба;
   для Purchase — paymentId (client_reference_id). user_data: SHA-256 от E.164,
   external_id (хэш uid), fbc, fbp, IP, UA. action_source = website.
4. Всё за флагом, по умолчанию выключено. env: ID датасета, токен (секрет), test event
   code для dev. Ошибка Meta не ломает ни вход, ни оплату. Номеров и токена в логах нет.
5. Контракты — новая версия @aura/contracts (её ждёт веб). Выпуск — с «да» владельца.

Не в скоупе: баннер и пиксель (веб); тексты Privacy §12 (координатор; на прод — только
вместе с ними); Android (SDK Meta, AURAT-0088).

Перед живой проверкой на bff-dev от владельца: датасет (пиксель) в Meta Events Manager,
токен CAPI (сразу в Coolify bff-dev), test event code.

Порядок: спека → ревью координатора (manor-1d) → «да» владельца → код. Мёрж и выпуск
контрактов — только с «да» владельца; без Co-Authored-By и упоминаний ИИ.

# AURAT-0227-017 — approved

Date: 2026-12-09. Владелец закрыл задачу после живой проверки на dev — «Да, закрыть оба» (0227 и
0228). Status: **done**.

Итог: атрибуция рекламы в BFF — выбор в баннере (consents `AD_MEASUREMENT`), первое касание и
контекст браузера в `ad_attributions`, `POST /v1/me/ad-attribution`, `adAttribution` в старте оплаты
картой; Meta Conversions API через очередь: CompleteRegistration, InitiateCheckout и Purchase с
`event_id` = `paymentId`. На проде флаги выключены.

- develop `fda09f2` (код `22b9966`, правки по ревью `e039d22`).

Живая проверка с флагами — bff-dev, 2026-12-09, датасет Aura Web `2099884447397606`:
- серверный InitiateCheckout манора и платежи владельца тестовой картой (десктоп и встроенный
  браузер Instagram на iPhone): InitiateCheckout на каждую попытку, Purchase один раз после
  зачисления; все ответы Meta — `events_received` 1;
- `event_id` = `paymentId`, тот же, что `eventID` пикселя: сверено по логу bff-dev и коду веба;
- первое касание не перезаписывается; повторный Accept строки согласия не добавляет; `_fbc`, который
  Instagram ставит сам (без `fbclid` в адресе), дошёл до контекста;
- Events Manager → Overview: InitiateCheckout и Purchase с интеграцией Multiple, EMQ 6.9 и 5.7.
  Test events не показал ничего, а события с `test_event_code` вошли в общую статистику;
- Event deduplication — «Not available» (мало событий); окончательно — на проде.

Не проверено вживую: CompleteRegistration — нужен аккаунт моложе часа, новый тестовый номер владелец
не заводил.

Хвосты у манора:
- комментарий к `META_TEST_EVENT_CODE` в `env.schema.ts` («are not counted») неверен — события с
  тест-кодом идут в статистику; поправить;
- отдельный dev-датасет Meta: сейчас bff-dev пишет в боевой Aura Web;
- прод: флаги только вместе с Privacy §12;
- клинап с ревью: `@RequestClient`, `errorName()`, один источник для openapi.

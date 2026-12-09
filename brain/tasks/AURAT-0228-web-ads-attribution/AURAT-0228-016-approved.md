# AURAT-0228-016 — approved

Date: 2026-12-09. Владелец закрыл задачу после живой проверки на dev — «Да, закрыть оба» (0227 и
0228). Status: **done**.

Итог: измерение рекламы на вебе только с согласия — баннер и настройки cookie, пиксель Meta после
Accept, первое касание на 90 дней, атрибуция в BFF при входе и в старте оплаты картой; события
пикселя InitiateCheckout и Purchase с `eventID` = `paymentId`. Без флага сборки
`VITE_META_PIXEL_ENABLED` в бандле и CSP Meta нет.

- develop `e9bcfe0` (контракты `93f6498`, код `dab58b7`).

Живая проверка с флагом — web-dev, 2026-12-09, датасет Aura Web `2099884447397606`:
- в сборке пиксель с ID датасета, CSP пускает `connect.facebook.net` и `www.facebook.com`, баннер
  есть; до Accept к Meta ни одного запроса (сетевой лог headless Chrome);
- платежи владельца тестовой картой на десктопе: Events Manager → Overview — PageView (пиксель),
  InitiateCheckout и Purchase (Multiple — пиксель и сервер);
- встроенный браузер Instagram (iPhone): страница, баннер, вход, оплата $10 прошли; `_fbp` и `_fbc`
  (Instagram ставит его сам, `fbclid` в адресе не было) дошли до BFF;
- смена суммы в оплате — новая попытка и ещё один InitiateCheckout, как в §4 спеки; Purchase один;
- Event deduplication в Events Manager — «Not available» (мало событий); ID у пикселя и сервера
  совпадают.

Не проверено: встроенный браузер Facebook / Messenger.

Хвосты у манора:
- отдельный dev-датасет Meta: сейчас web-dev пишет в боевой Aura Web;
- прод: пиксель только вместе с Privacy §12;
- текст баннера `ads-v1` — черновик, правится до прода;
- клинап: хелпер localStorage для season-document / use-catalog-view.

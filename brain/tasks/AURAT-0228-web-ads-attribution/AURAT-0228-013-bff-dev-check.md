# AURAT-0228-013 — проверка тел веба на bff-dev

Дата: 2026-12-08 · slave-2 · `feature/AURAT-0228-web-ads-attribution`

BFF AURAT-0227 смёржена в `develop` (`fda09f2`) и выкачена на bff-dev (сообщение manor-1d).
Владелец: «проверь сам, креды ты знаешь». Проверка — curl к `https://bff-dev.aura-app.cc`
с ID-токеном тестового номера Firebase (номер читается из конфига Identity Toolkit через gcloud,
`+34611111111`); веб не запускался (слот), тела — те же, что строит `adAttribution()`.

## `POST /v1/me/ad-attribution`

| Тело | Ответ |
|---|---|
| accepted + firstTouch (utm, fbc) + fbc + fbp | 200 `{"completeRegistrationEventId":null}` |
| accepted ещё раз, только consent | 200, `null` |
| rejected, только consent | 200, `null` |
| rejected + fbp | 400 «fbp is sent only with an accepted consent» |
| версия `ads-v0` | 400 (enum `ads-v1`) |
| без токена | 401 |

`null` — ожидаемо: аккаунт тестового номера не новый, CAPI на bff-dev выключен.
Ответ разбирается `AdAttributionResponse` (uuid | null).

## `POST /v1/wallet/top-ups/card` с `adAttribution` (Origin web-dev, `ui: elements`, $5, `terms-v1`)

accepted / rejected / нечитаемое поле (`ads-v0`) / без поля — все 200 `embedded`;
каждая попытка сразу закрыта (`/cancel` → 200). Нечитаемое поле оплату не ломает — как в контракте.

## Дальше

Без изменений: ревью владельца в IDE → два коммита (бамп контракта отдельно) → мёрж только по «да»
владельца → manor-1d проверяет web-dev вместе с bff-dev (флаг выкл.; потом Test events и дедуп,
когда будут датасет и test event code).

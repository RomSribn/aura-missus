# AURAT-0244-013 — Merge в develop

Date: 2026-12-11. Владелец: ключ `ERASED_PHONE_HMAC_KEY` (+ `_VERSION=1`) положен в Coolify bff-dev; на мёрж
(AskUserQuestion) — «Да, мёрж».

- `wts-finish slave-3`: ветка `feature/AURAT-0244-bff-offer-reuse-after-deletion` (`de1ea36` + мёрж develop
  `99e04df`) → develop **`a6f26f0`**, push `49f6975..a6f26f0` — успешно. Coolify выкатывает bff-dev сам;
  миграция `20261211130000_erased_phones` применяется при старте.
- Idle-слоты slave-4, slave-5 обновлены. Missus — «no commits to merge» (брейн не закоммичен, по правилу).
- Слот остаётся на ветке до approval и `wts-release`.

## Проверка на bff-dev (манор)

1. Бэк-офис → «Удалённые аккаунты»: «Защита от повторной скидки: включена · ключ v1»; в логе старта нет
   `erased-phone protection is off`.
2. Тестовый аккаунт с использованной скидкой первой сессии (и, по возможности, погашенным кодом публичной пачки)
   → удалить → в `erased_phones` одна строка (keyVersion 1, offerUsed true, пачка в списке), у надгробия
   `phoneE164` NULL.
3. Войти тем же номером → `GET /v1/wallet` `firstSessionOffer.active=false`, цена без скидки, бронь по полной
   цене; код той же пачки → 409 `promo_code_campaign_used`; бэк-офис: «вернулись тем же номером — 1».
4. Другой номер → скидка как раньше.

Прод — отдельное «да» владельца; до него: ключ на проде (другой) и опубликованные Privacy и `/delete-account/` (`009`).

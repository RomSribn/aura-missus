# AURAT-0224-001 — Initial: первый выкат прод-веба на web.aura-app.cc

Date: 2026-11-29
ID выдан в `aura-app-manor` (манор manor-8e, счётчик поднят там). Исполняется в `aura-web-manor`
slave-2, ветка `feature/AURAT-0224-web-prod-rollout` (wts-start, обе репы).

## Слова владельца

«да, начинай, мб это лучше делать в слейве через наш wts-task или wts-run, для отслеживания»

## Бриф манора aura-app-manor

- Первый выкат прод-веба на `https://web.aura-app.cc` по `AURAD-0020`: веб на своём поддомене,
  ресурсы Coolify на нашей ВМ `37.27.199.90`, прод = ветка `main`, сборка на прод-хосте при
  деплое, как у BFF. `web-dev` = `develop` на `web-dev.aura-app.cc` уже работает — образец.
- Состояние на 29.11: DNS-записи `web` нет; `main` веба — только начальный коммит `7296499`,
  `develop` `5fde55d` (AURAT-0217 шрифты, AURAT-0218, веб-часть AURAT-0216).
- Оплата картой на проде выключена: `VITE_PSP_ENABLED=false` (и `CARD_TOP_UP_ENABLED=false` в
  прод-BFF) до ворот live `AURAD-0023`. Проверить: прод-BFF пускает origin
  `https://web.aura-app.cc` (`WEB_ALLOWED_ORIGINS`), Firebase Auth authorized domains, app-config
  прода.
- Ворота 1 публикации `AURAT-0209` (`AURAT-0209-015` п. 5, `AURAT-0209-020`). Порядок: прод-веб →
  0217 на проде → 0216 на проде → публикация 0209 → анкета Stripe.
- Веб-часть `AURAT-0216` (slave-1) ещё ждёт «принято» владельца на web-dev — учесть, что попадёт
  в первый `main`.
- В спеке расписать, что делает владелец руками (DNS у регистратора, ключи), а что исполнитель по
  ssh / Coolify. Прод только читать, пока владелец не одобрит шаги. Секреты не печатать.
- Merge gate: wts-finish / merge / push в `develop` или `main` — только с явного «да» владельца.

## Следующее

002 — проверка брейна: AURAD-0020, AURAT-0209, деплой web-dev.

# AURAT-0285-002 — Что есть: код, решения, юртексты

Дата: 2026-12-16. Только чтение: BFF `develop` `a441959` (main `e7ce1fc`), веб `develop` `89b674e`, живые
`aura-app.cc/privacy/` и `/terms/` (снимок 16.12).

## Отправки почты и SMS в BFF нет

- В зависимостях BFF нет почтового или SMS-клиента (`package.json`: только `firebase-admin`, `stripe`, `bullmq`…).
- SMS уходит только из Firebase Auth — код входа. Свой текст через Firebase не отправить.
- **Resend уже выбран** как почтовый провайдер (`AURAD-0021`, отправитель на `send.aura-app.cc`) и уже работает на
  письма Chatwoot команде (Privacy §05: «Resend — delivery of the emails our customer-conversation tool sends to
  our team»; в §06 он в списке передач вне ЕЭЗ). Почтовый модуль BFF ждут ещё две задачи: `AURAT-0131` (вход
  почтой, не начата) и `AURAT-0219` (письма-подтверждения договора, «после запуска»). Модуля пока нет ни у кого.
- Цена Resend (из `AURAD-0021`): бесплатно 100 писем в сутки — **общие с Chatwoot**; Pro — $20/мес.
- Пуши: FCM только в приложении (`device_tokens`, `operator_pushes`; оффер-пуши — законный интерес, с
  возражением `offer_push_objections`). На вебе service worker и web push нет — отсюда 0 токенов у 51.

## Согласие на рассылку сейчас

- `users.marketingOptIn` — булево, по умолчанию `false` (`AURAT-0062` D3). Ни времени, ни версии текста, ни
  языка не хранится — доказать согласие (ст. 7(1) GDPR) нечем, кроме истории кода.
- Таблица `consents` (`ConsentKind`: `BOOKING`, `NOW`, `EXTENSION`, `CARD_TERMS`, `AD_MEASUREMENT`) пишет версию
  текста, язык, канал и время сервера — вида для рассылки нет. `REJECTED` разрешён CHECK-ом только для
  `AD_MEASUREMENT`.
- Веб спрашивает в двух местах (оба — выключено по умолчанию):
  - шаг «Tell us who you are» после входа (`features/auth-by-phone`): «Yes, I'd like email updates about special
    offers, exclusive promotions and personalised recommendations from Aura.» Email там необязателен;
  - профиль `/me`: «Email updates about offers» — «Special offers, exclusive promotions and personalised
    recommendations from Aura, by email.»
- Приложение — тот же переключатель в Create Account / Edit Profile.
- Часового пояса человека BFF не хранит (`timeZone` есть только у расписания чаттеров). Язык: `chatLanguage` и
  `language` в записях согласий (у пробы — коробка Terms в шторке).

## Что уже обещает Privacy (живая страница)

- §03, таблица: «Marketing emails — Your consent, which you can withdraw at any time». Оффер-пуши — законный
  интерес с возражением.
- §10 «Notifications and marketing»: «Marketing emails about offers and recommendations are sent only if you switch
  on email updates — the switch is off unless you turn it on — and you can switch it off again under Edit Profile.
  Every marketing email will carry a way to unsubscribe.» Push сообщает об ответе советника и о начале и конце
  платной сессии.
- §05: советник email человека не видит. Resend — только письма Chatwoot команде.
- Про SMS и web push не сказано ничего.

Вывод: письмо с −50% тем, кто переключатель не включал, нарушит наше же обещание в §10, каким бы ни был закон
страны получателя. Менять это обещание можно только на будущее и с новым уведомлением.

## Решения владельца, которые это задевает

- **`AURAI-0015` D3 (владелец, 2026-11-30): «та все вместе бы, но смс не слал бы».** Напоминания на вебе —
  письмо и web push, **без SMS**; задача 6 там — «напоминания: письмо (с `AURAT-0219`) и web push + манифест PWA».
  Ответ владельца 16.12 («email или SMS») снова открывает SMS — спека даёт цену SMS и спрашивает.
- `AURAT-0273` В2: оффер −50% после пробы сохраняется без срока; Terms §06: «If you do not extend, your
  first-session discount stays for your next booking.»
- `AURAT-0273-011`: первая проба на проде пришла из **встроенного браузера Facebook**, уже залогиненной. Web push
  во встроенных браузерах Facebook / Instagram не работает; на iPhone он есть только у сайта, добавленного «На экран
  Домой».
- `AURAT-0219`: письма-подтверждения договора (ст. 8(7) Директивы 2011/83/EU) — тот же модуль Resend и тот же вопрос
  «у кого нет email».

## Что это значит для охвата (порядок, а не прогноз)

- Из 11 с пробой email есть у 5. Сколько из них включили рассылку — неизвестно (спрошу манора): на вебе в целом
  7 из 51, то есть ~14 %. Значит, по нынешним согласиям письмо с −50% дойдёт до **0–2 человек из 11**.
- Телефон есть у всех, но согласия на SMS нет ни у кого — писать на номера из входа нельзя (TCPA, §2 спеки).
- Отсюда главный рычаг — не сам канал, а **сбор email и согласия в момент пробы**.

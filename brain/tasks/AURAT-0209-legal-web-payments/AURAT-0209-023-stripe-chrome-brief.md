# AURAT-0209-023 — Задача для Claude в Chrome: настройки Stripe

Дата: 2026-12-02. Подготовил манор (`manor-1d`). Владелец: «подготовь подробное описание шагов для
claude плагина в хроме. я дам ему задачу на страйп». Значения — таблица Stripe из `011`, описание
бизнеса и выбор при активации — `AURAI-0013` (решение 1).

Копировать в Claude в Chrome всё, что внутри блока.

```text
Задача: настроить аккаунт Stripe для продукта Aura компании Silvermind OÜ. Работай в моём браузере, в Stripe Dashboard (https://dashboard.stripe.com), под моим входом. Я рядом и отвечаю на вопросы.

КОНТЕКСТ
- Компания: Silvermind OÜ, Эстония, регистрационный код 17345387, адрес Lõõtsa tn 5, 11415 Tallinn, Estonia.
- Продукт: Aura — чат-приложение для платных текстовых консультаций (таро, астрология, экстрасенсы), только для взрослых (18+), «for entertainment purposes only». Клиенты покупают предоплаченные кредиты в USD и тратят их на сессии в чате. Оплата картой будет на сайте web.aura-app.cc.
- Правила уже опубликованы: https://aura-app.cc/terms/ и https://aura-app.cc/privacy/.

ЖЁСТКИЕ ПРАВИЛА
1. Меняй только поля, перечисленные ниже. Ничего другого не трогай: API keys, webhooks, payment methods, payouts, bank accounts, team, branding, tax, Radar, Connect, products, prices, billing.
2. Не открывай страницу API keys и не копируй никакие ключи, секреты и коды.
3. Не вводи и не подтверждай: личные данные представителя компании, документы, банковский счёт или IBAN, данные владельцев и директоров. Не ставь галочки согласия с договорами и не нажимай финальные кнопки вроде «Submit», «Agree and submit», «Activate». На таких местах остановись и позови меня.
4. Не создавай платежи, возвраты, клиентов, товары, цены и ссылки на оплату.
5. Работай в live-режиме аккаунта Silvermind OÜ (Aura), не в sandbox «Silvermind OU sandbox». Слева вверху должно быть название этого аккаунта, тестовый режим (Test mode / Sandbox) выключен. Если аккаунтов несколько или ты видишь sandbox — спроси меня.
6. Если в поле уже стоит другое значение, замени его на нужное и запиши старое значение в отчёт.
7. Если поля нет там, где описано (интерфейс Stripe меняется), найди его по названию через поиск в Settings. Если не уверен, что это то самое поле, — спроси меня, не угадывай.
8. Тексты описания бизнеса не смягчай и не переписывай — вставляй дословно.
9. Если Stripe просит подтверждение входа (2FA, код из письма) — позови меня.

ШАГ 0 — ПРОВЕРКА
Открой https://dashboard.stripe.com. Убедись, что открыт аккаунт Silvermind OÜ / Aura, это не sandbox и тестовый режим выключен. Скажи мне, что видишь, прежде чем менять что-либо.

ШАГ 1 — PUBLIC DETAILS
Settings → Business → Public details (адрес: https://dashboard.stripe.com/settings/public). Заполни:
- Public business name: Aura (если там уже «Aura» — не трогай; если что-то другое — спроси меня)
- Business website: https://aura-app.cc
- Support website: https://aura-app.cc/terms/#s15
- Support email: support@aura-app.cc
- Support phone: +34 699 001 112
- Support address: Lõõtsa tn 5, 11415 Tallinn, Estonia
- Privacy policy: https://aura-app.cc/privacy/
- Terms of service: https://aura-app.cc/terms/
- Statement descriptor: AURA-APP.CC
- Shortened descriptor: не заполняй, если поле необязательное. Если обязательное — AURA, и скажи мне.
Сохрани. Перезагрузи страницу и проверь, что все значения сохранились.

ШАГ 2 — ПОЛИТИКИ В CHECKOUT
Settings → Payments → Checkout and Payment Links (адрес: https://dashboard.stripe.com/settings/checkout), раздел про политики (Policies):
- Refund / return policy: https://aura-app.cc/terms/#s07
- Terms of service: https://aura-app.cc/terms/ (если есть такое поле)
- Privacy policy: https://aura-app.cc/privacy/ (если есть такое поле)
Не включай переключатели обязательного согласия с условиями (например, «Require customers to accept your terms of service»): согласие с Terms собирает наш сайт своей галочкой. Если такой переключатель уже включён — не выключай сам, просто скажи мне.
Сохрани. Перезагрузи страницу и проверь.

ШАГ 3 — ПИСЬМА КЛИЕНТАМ
Settings → Business → Customer emails (адрес: https://dashboard.stripe.com/settings/emails). Включи письма:
- Successful payments
- Refunds
Остальные настройки писем не меняй. Сохрани и проверь.

ШАГ 4 — ОТЧЁТ МНЕ
По каждому шагу: поле → новое значение → что было раньше (если менял) → сохранилось ли после перезагрузки. Что не получилось и почему (поля нет, заблокировано до активации аккаунта и т. п.). Скриншот каждого сохранённого раздела.

ШАГ 5 — АНКЕТА АКТИВАЦИИ (только если я напишу «давай анкету»)
Открой на главной Dashboard «Activate payments» (или «Complete account setup»). Заполнять можно только сведения о бизнесе:
- Country: Estonia (если спрашивают).
- Business type: Company (private limited company, OÜ).
- Legal business name: Silvermind OÜ. Registry code / Company number: 17345387.
- Registered address: Lõõtsa tn 5, 11415 Tallinn, Estonia.
- Business website: https://aura-app.cc. Public business name: Aura. Statement descriptor: AURA-APP.CC. Support phone и email — как в шаге 1.
- Industry: сам НЕ выбирай. Покажи мне варианты, которые ближе всего к «psychic readings / fortune telling / astrology», и жди моего выбора. Никогда не выбирай категорию, которая прячет нишу (software, digital products и т. п.).
- VAT number: оставь пустым, если я не дам номер.
- На вопрос «What does your business do?» (короткое описание) вставь дословно:
  Aura is a chat app for live tarot, astrology and psychic readings for adults (18+), for entertainment only. Customers buy prepaid credits on our website as one-off top-ups and spend them on chat sessions they book in advance.
- Если просят подробное описание продукта или услуг — вставь дословно:
  Aura is a chat app for live text readings — tarot, astrology and psychic readings — for adults (18+), offered for entertainment purposes only (Terms §03). Advisors are personas presented by us; readings are written by members of our advisor team (Terms §05). Customers buy prepaid credits in USD (one-off top-ups) and spend them on chat sessions they book in advance; unused credits are refundable on request (Terms §07). Website: aura-app.cc; card top-ups will run in our web app at web.aura-app.cc. Android app on Google Play. Operated by Silvermind OÜ, Estonia.
- Если Stripe предлагает выбрать продукты Stripe: оставь «Accept online payments», сними «Send invoices» и «Collect tax».
Остановись и позови меня перед: данными представителя (имя, дата рождения, личный код, адрес), документами, банковским счётом, владельцами и директорами, финальной отправкой с согласием. Это я делаю сам.
```

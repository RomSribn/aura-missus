# AURAT-0209-024 — Stripe live: анкета, активация и настройки по брифу `023`

Дата: 2026-12-07. Манор `manor-1d`. Анкету активации владелец заполнил и отправил сам, экран за экраном
вместе с манором. Шаги 1–3 брифа `023` в live сделал агент Claude в Chrome. На его вопросы ответил манор,
владелец передал ответы агенту. Личные данные представителя в брейн не пишем.

## Анкета (отправлена 2026-12-07)

- Silvermind OÜ, регкод `17345387`, Lõõtsa tn 5, 11415 Tallinn; сайт `https://aura-app.cc`.
- Категория — «Fortune tellers»: нишу не прятали (`AURAI-0013`, решение 1). Описание продукта — дословно
  из `023`.
- Телефон поддержки `+34 699 001 112`, строка в выписке `AURA-APP.CC`, короткой строки нет.
- Выплаты — на счёт Wise в EUR. USD-счёта пока нет (`AURAI-0013`, решение 2; ниже, п. 3 «Дальше»).
- Radar — Lite, входит в тариф. Stripe Tax выключен до ответа по НДС. Climate выключен. 2FA включена.
- Данные представителя и документы владелец ввёл сам. Перед отправкой у представителя стояло «Invalid» с
  кнопкой Verify. После активации задач нет (раздел «Активация»).
- Из sandbox скопирован один продукт — «Aura balance top-up». В live у него новый `prod_…`, он пойдёт в
  `STRIPE_TOP_UP_PRODUCT_ID` в день запуска.

## Активация

- 2026-12-07 Stripe прислал письмо на `billing@silvermind.cc`: «You can now start processing live
  payments». Аккаунт `acct_1UacWDLNLgt7kfQO` (Silvermind OU).
- Account status (Settings → Business → Account status, `dashboard.stripe.com/account/status`):
  - задач нет («No active tasks to complete»);
  - Payments и Payouts — active; активны и методы оплаты аккаунта: Bancontact, BLIK, EPS, Klarna, Link,
    Revolut Pay, Pix и другие;
  - на паузе только Cartes Bancaires payments, причину Stripe не пишет. На запуск это не влияет: больше 95%
    карт CB совмещены с Visa или Mastercard и проходят по этим сетям (документация Stripe, Cartes
    Bancaires).
- Отдельной отметки о проверке представителя нет. Документов не запрашивают. Плашек «Action required» и
  о приостановленных выплатах нет.
- Setup guide — 50%. Не отмечены:
  - «Create a non-recurring product» — второй продукт не создавать, нужный уже скопирован;
  - «Build your Checkout» — отметится после первого live-платежа;
  - «Review your profile» — необязательный пункт.

## Шаги 1–3 брифа `023` (live)

Адрес `/settings/public` теперь ведёт в Settings → Business → Business details.

| Поле | Значение | Было |
|---|---|---|
| Public business name (Trading name) | Aura | Aura |
| Business website | https://aura-app.cc | то же |
| Customer support URL | https://aura-app.cc/terms/#s15 | пусто |
| Support email | support@aura-app.cc | пусто |
| Support phone | +34 699 001 112 | то же |
| Support address | Lõõtsa tn 5, 11415 Tallinn, Harju maakond, EE | то же |
| Privacy policy | https://aura-app.cc/privacy/ | пусто |
| Terms of service | https://aura-app.cc/terms/ | пусто |
| Statement descriptor | AURA-APP.CC | то же |
| Shortened descriptor | пусто (необязательное) | пусто |

«Show phone number on receipts and invoices» уже был включён.

Checkout:
- **Store policies.** «Display your refund and return policy» включён: без него нет поля для ссылки.
  Ссылка — `https://aura-app.cc/terms/#s07`. Галочки «Returns / Exchanges / Refunds are offered» и
  своё сообщение не заполнены: правила возврата описаны в §07, куда ведёт ссылка.
- **Legal policies.** «Display links to your terms of service and privacy policies» включён: так
  ответил манор, владелец передал ответ агенту. Ссылки Stripe берёт из Business details.
  «Display agreement to legal terms» выключена: согласие собирает наша галочка
  (`STRIPE_TERMS_CONSENT=client`, `AURAT-0216` / `0218`). Переключателя «Require customers to accept
  your terms of service» на странице нет.
- На нашу шторку оплаты (Elements, `AURAD-0023`) эти настройки не действуют: там ссылки показывает веб.

Customer emails: Successful payments и Refunds включены, до этого были выключены. Чеки Stripe работают,
пока не готовы письма `AURAT-0219`.

После перезагрузки всё на месте; скриншоты — у владельца в чате агента.

## Способы оплаты и домен (live)

Сверх брифа владелец разрешил агенту две настройки, текст разрешения написал манор.

- **Payment methods.** BFF не задаёт `payment_method_types`, это проверяет `stripe-card-payments.spec.ts`.
  Поэтому Checkout берёт методы из конфигурации по умолчанию. Конфигурация одна —
  `pmc_1UacWjLNLgt7kfQOROJ8IBZw`.
  - Включённых методов было 14, стало 4.
  - Cards, Apple Pay и Link остались включёнными. Google Pay был выключен, теперь включён: так же было в
    sandbox (`AURAD-0023`).
  - Выключены Bancontact, BLIK, EPS, Klarna, Pix, Kakao Pay, MB WAY, Naver Pay, PAYCO, Samsung Pay и
    Satispay.
  - Остальные 18 методов были выключены и раньше. Wero (превью) не включали.
  - После перезагрузки: Enabled 4, Disabled 29, Requires action 0.
  - iDEAL, Bancontact и BLIK — после проверки в `AURAT-0214` (рекомендация манора). Без Adaptive Pricing
    их всё равно не показать: они работают только в EUR и PLN, а цена у нас в USD.
- **Payment method domains.** Домен `web.aura-app.cc` — `pmd_1Uk5ZSLNLgt7kfQOmK0H1s4g`, создан
  2026-12-07 в 18:19, статус Enabled.
  - Apple Pay — enabled: с фильтром «Apple Pay enabled» домен остаётся в списке.
  - Отдельных статусов Google Pay и Link интерфейс не показывает. В sandbox все три кошелька стали active
    сразу после регистрации домена. Проверка — кнопки кошельков в шторке в день запуска.
  - Файл на домене не нужен: проверку для Apple Pay Stripe делает сам. `web-dev.aura-app.cc` в sandbox
    работает так же, хотя по пути `/.well-known/apple-developer-merchantid-domain-association` там
    отдаётся обычная страница приложения.

## Что изменилось

- Ворота `AURAD-0023` «Stripe активировал аккаунт» — ✓ 2026-12-07.
- На нашем проде оплата картой по-прежнему выключена: `CARD_TOP_UP_ENABLED=false`, `VITE_PSP_ENABLED=false`.

## Дальше — live Dashboard до дня запуска (владелец)

Способы оплаты и домен сделаны (раздел выше).

1. **USD-зачисление, затем Adaptive Pricing** (`AURAI-0013`, решение 2). По документации Stripe Adaptive
   Pricing с Elements работает, только если валюта цены входит в валюты зачисления. Пока зачисление
   только в EUR, выбор валюты пустой и платёж идёт в долларах. Запуск это не держит: для US доллар —
   своя валюта. Британец платит в USD через свой банк, а мы теряем около 2% на конвертации в EUR; при
   USD-зачислении — около 1%.
2. **Ключи и вебхук — ближе к дню запуска.**
   - Ключи: `rk_live_…` с правами из `deploy/env/bff.env.example` aura-bff, `pk_live_…` и ID
     live-продукта.
   - Вебхук: `https://bff.aura-app.cc/webhooks/stripe`, 11 событий из того же файла, API
     `2026-09-30.endive`. Включить вместе с `CARD_TOP_UP_ENABLED`.
   - Секреты — сразу в Coolify, не в чат.

## Остальные ворота `AURAD-0023`

- **НДС** (`AURAI-0013`, шаг 4). Бухгалтера у OÜ нет: Companio стоит около €140 в месяц, для владельца
  это дорого. Номера плательщика НДС (KMKR) у OÜ нет, оборот далеко ниже порога регистрации €40 000.
  Оценка манора, не консультация:
  - Если живое чтение — не «электронная услуга», местом поставки считается Эстония, и без регистрации
    начислять нечего. Основание — Регламент 282/2011, ст. 7: чтения пишут люди, а консультации по почте
    прямо исключены из электронных услуг.
  - Если всё же электронная: продажи в другие страны ЕС до €10 000 в год идут по эстонским правилам.
    Единственный риск — Великобритания: иностранный продавец таких услуг встаёт там на учёт с первой
    продажи.
  - В US налог с продаж в штатах возникает примерно с оборота $100 000 на штат. Stripe Tax не нужен
    ни в одном случае.
  - 2026-12-07 владелец отправил в EMTA запрос (request for explanation) по черновику манора. Четыре
    вопроса: электронная ли это услуга; место поставки в ЕС и вне ЕС; есть ли обязанности ниже €40 000
    и как считать выручку Google Play; когда возникает НДС у кредитов. Ответ — в течение 15 календарных
    дней, срок могут продлить до двух месяцев.
  - Рекомендация манора: оплату запускать, не дожидаясь ответа. Первую рекламу — только на US,
    Великобританию добавить после ответа EMTA.
- Приёмка своей галочки Terms на dev (`AURAT-0216` / `0218`) — ждёт владельца.
- Затем день запуска: переменные окружения прод-BFF и веба, пробное пополнение на $5 с возвратом,
  проверка манора.

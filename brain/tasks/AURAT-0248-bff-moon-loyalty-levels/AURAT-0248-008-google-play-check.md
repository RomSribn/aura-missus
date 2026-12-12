# AURAT-0248-008 — Правило Google Play о программах лояльности

Date: 2026-12-12 · Status: **проверено по живым страницам** (2026-12-11 и повторно 2026-12-12; у страниц нет даты
редакции, только «©2026 Google»).

## Вывод

**Лунные уровни Google Play не запрещает.** Уровень нельзя купить: его даёт сумма оплат, и он меняет цену сессии
в кошельке, а не цену пакета в Play. Отдельного правила о программах лояльности в Payments policy нет. В FAQ прямо
сказано, что «заработанные» баллы можно выдавать мимо Play Billing. Продавать нельзя.

**Ограничение одно — запрет уводить к оплате мимо Play (§4).** Отсюда правило для слотов приложения и веба:

- в приложении ни в одном тексте программы нет веба и карты: ни в профиле, ни в цене, ни в поздравлении, ни в
  напоминании об убывании;
- «ещё $N до следующей фазы» не говорит, где платить, и не ссылается на страницу с другим способом оплаты;
- пополнения на вебе в сумму входят — это не призыв, пока приложение о них молчит;
- Terms и Privacy — страницы сайта, не экран приложения. Там «the credits you bought» без указания канала.

**§6 (цена в приложении = цена в Play) не задет:** уровень меняет цену сессии, которую списывает кошелёк. Цены
пакетов в Play остаются прежними.

## Цитаты

### Payments policy — https://support.google.com/googleplay/android-developer/answer/9858738

- **Лояльность:** на странице нет ни слова о loyalty, points или rewards.
- **§2 — что требует Play Billing:** «Play-distributed apps requiring or accepting payment for access to in-app
  features or services […] must use Google Play's billing system for those transactions unless Section 3, 8, or 9
  applies.» В списке: «Items (such as virtual currencies, extra lives, additional playtime, add-on items,
  characters, and avatars)».
  Пополнение кошелька и так идёт через Play Billing (`AURAD-0010`); уровень — не покупка.
- **§4 — запрет уводить к другой оплате:** «apps may not lead users to a payment method other than Google Play's
  billing system». Далее: «This prohibition includes, but is not limited to, leading users to other payment
  methods via:». Перечислены:
  - «An app's listing in Google Play;»
  - «In-app promotions related to purchasable content;»
  - «In-app webviews, buttons, links, messaging, advertisements, or other calls to action; and»
  - «In-app user interface flows, including account creation or sign-up flows […]».
- **§6 — цена:** «Developers must clearly and accurately inform users about the terms and pricing of their app
  […]». Также: «In-app pricing must match the pricing displayed in the user-facing Play billing interface.»

### Understanding Google Play's Payments policy — https://support.google.com/googleplay/android-developer/answer/10281818

- **FAQ «Can I issue loyalty or reward points in my app without using Google Play's billing system?»:**
  - «Yes. Earned or awarded points can be issued in-app without using Google Play's billing system.»
  - «Users can also exchange those earned or rewarded points in-app for digital goods and services […] without
    Google Play's billing system.»
  - «However, keep in mind that if these points (or other types of virtual currency) are sold in-app, […] Google
    Play's billing system must be used.»
- **FAQ «Can I communicate with my users about alternative ways to pay?»:**
  - «Within an app, developers may not lead users to a payment method other than Google Play's billing system
    […] unless Section 3, 8, or 9 of Payments policy applies.»
  - «This includes directly linking to a webpage that could lead to an alternate payment method or using
    language that encourages a user to purchase the digital item outside of the app.»
- **FAQ «Can I have different app features, prices, and experiences depending on the platform?»:** «Yes. We do
  not require parity across platforms.»

Цитаты, помеченные «[…]», сокращены инструментом чтения (лимит длины цитаты). Полный текст — по ссылкам.

## Не проверено

- **Notifications и Deceptive Behavior.** Напоминание об убывании — локальное уведомление о скидке самого
  человека. Его можно выключить в настройках устройства и возражением (Privacy §03, §10). Этих политик не
  касается, но живой текст не сверялся.
- **Apple.** Отдельного правила нет: Review Notes — практика, не требование (`AURAF-0025`). Напоминаний на iOS
  нет (App Store 4.5.4, `AURAT-0243`).

## Для слотов клиентов (`AURAT-0250` app, `AURAT-0251` web, `AURAT-0252` / `AURAT-0253` лестница)

- **App:** тексты программы не называют веб, карту и Stripe. «Пополнить» ведёт на тот же экран Top Up (Play).
- **Web:** ограничения Play на веб не распространяются. Но тексты программы общие: на вебе можно сказать
  «пополнить» и вести на свою форму, однако не «дешевле, чем в приложении».

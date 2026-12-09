# AURAT-0209-026 — Privacy: измерение рекламы на вебе (§02, §03, §05, §07, §08, §12) и текст баннера

Дата: 2026-12-09. Манор `manor-1d`. Владелец: «готовь §12 с баннером». Задача 2 из плана `AURAT-0227` /
`0228`: пиксель на проде — только вместе с новой Privacy (`AURAT-0228-005` §11).

## Когда публиковать

В день включения пикселя на проде, после релиза BFF с `AURAT-0227`. Раньше нельзя: страница опишет
баннер и пиксель, которых на проде ещё нет. Позже тоже нельзя: пиксель без этих разделов не включаем.

**Как отправлять** — как `021`: один промпт в Claude Design, копировать только текст внутри блока. После
публикации манор снимет страницу и сверит её с промптом по абзацам.

**Дата.** В промпте `Last updated` — дата публикации; пример в промпте — 12 December 2026.

## Сверено с кодом (develop `fda09f2` BFF, `e9bcfe0` веб)

- Выбор в баннере — `localStorage`, 365 дней (`AD_CONSENT_MAX_AGE_MS`), спросить снова — новая версия
  текста или прошло 12 месяцев.
- Первое касание в браузере (UTM, `fbclid` как `fbc`, первая страница, время) — только после Accept,
  90 дней (`FIRST_TOUCH_MAX_AGE_MS`). Уходит в BFF при входе и в старте оплаты картой.
- Cookie Meta: `_fbp` ставит пиксель, `_fbc` — пиксель или веб из клика визита (90 дней), на хосте и на
  `.aura-app.cc`; при отзыве удаляются оба, с обоих доменов.
- BFF: первое касание пишется один раз и хранится с аккаунтом до отказа или удаления аккаунта; контекст
  (IP, user agent, `fbc`, `fbp`) — 7 дней (`AD_RETENTION_MS`, почасовая чистка), событие старше 7 дней в
  Meta не уходит. Отказ стирает первое касание и контекст; метка регистрации остаётся (чтобы
  CompleteRegistration не ушёл дважды).
- Согласия баннера — `consents` (`AD_MEASUREMENT`: версия, решение, язык, канал, время), append-only, новая
  строка только при смене ответа. При удалении аккаунта `ad_attributions` удаляется, согласия остаются
  при обезличенном пользователе — как все согласия (`prisma-account-erasure.repository.ts`).
- В Meta (CAPI): CompleteRegistration, InitiateCheckout, Purchase; `event_id` = `paymentId` (у регистрации —
  свой UUID), страница, сумма в USD; `user_data` — SHA-256 телефона и Firebase uid, `fbc`, `fbp`, IP, user
  agent. Пиксель: PageView, CompleteRegistration, InitiateCheckout, Purchase с тем же `eventID`.
- **Условие текста:** в датасете Aura Web выключено автоматическое расширенное сопоставление (Automatic
  advanced matching). Включённое, оно само забирает из формы входа имя и телефон, и фраза «we never send
  Meta your name» станет неправдой. Владелец выключал по брифу манора; перед включением пикселя на проде —
  проверить в настройках датасета.

## Текст баннера `ads-v1` — рекомендация: утвердить как есть

Слова баннера и шторки закреплены в контрактах как `ads-v1` и переведены на 24 языка; любое изменение
слов — новая версия `ads-v2` (контракты, веб, 24 языка, отдельная задача). Текст точен и достаточен как
первый слой: назван Meta, цель, что уходит (визит, регистрация, оплата; в шторке — IP, браузер, хэш
телефона), Accept и Reject равны, ссылка на `#s12`, «передумать в Cookie settings». Хэш ID аккаунта в
шторке не назван — это раскрывает второй слой, §12. Переводы — юридический текст: носитель языка до
рекламы в стране (первая реклама — только US, английский).

## Открыто (не держит публикацию)

- Срок хранения записей о выборе после удаления аккаунта не задан: `consents` append-only, триггер
  запрещает удаление. В тексте — «хранится как доказательство согласия». Если владелец захочет срок
  (например, 3 года), нужна задача BFF.

## Опубликовано 2026-12-09 — раньше пикселя

Владелец отправил промпт в Claude Design и опубликовал страницу в тот же день («сделал лендинг») — до
релиза BFF и включения пикселя. Манор снял https://aura-app.cc/privacy/ (headless Chrome) и сверил её с
промптом и со снимком до публикации:

- `Last updated` — 9 December 2026.
- Все восемь правок — слово в слово, 20 фрагментов: §02 — предложение, заголовок, предложение про Android,
  абзац про веб; §03 — две строки; §05; §07; §08; §12 — абзац, подзаголовок, вступление, четыре пункта,
  два абзаца. Старых формулировок на странице нет.
- Места верные: абзац про веб в §02 — между абзацем про Android и «We do not sell…»; строки §03 — сразу
  после строки Android; запись §07 — после «Purchases, balance and sessions»; абзац §08 — последний в
  разделе; «Ad measurement (Meta)» — h3 внутри §12, перед §13. Якоря `#s01`…`#s13` на месте.
- Ссылки: оба `web.aura-app.cc/#cookie-settings` ведут на `https://web.aura-app.cc/#cookie-settings`, оба
  «Meta's privacy policy» — на `https://www.facebook.com/privacy/policy/`; «see 12», «see 05», «07» — на
  якоря. Сверх промпта «Section 12» в §02 стал ссылкой на `#s12` — безвредно, оставлено.
- Больше на странице ничего не изменилось: diff со снимком до публикации — только эти места. На лендинге
  по-прежнему ни cookie, ни трекеров, так что первый абзац §12 верен.

**Пока пиксель не включён, страница опережает прод.** Прод-веб `bc47bb6` собран без
`VITE_META_PIXEL_ENABLED`: баннера нет, строки Cookie settings на главной и в Me нет, `/#cookie-settings`
открывает главную без шторки (диалог есть только при `AD_MEASUREMENT_ON`). Прод-BFF `5b0b46b` — без
`0227`. С веба в Meta ничего не уходит, и расхождение в безопасную сторону: на странице описано больше,
чем делается. Страницу не откатываем, а сокращаем окно — релиз BFF и включение пикселя.

**Включение пикселя на проде:**

1. Релиз BFF: develop `fda09f2` → main, PR по «да» владельца. В нём `AURAT-0221` B и `AURAT-0227` (флаги
   выключены) и две миграции, которые только добавляют: `20261207120000_ad_consent_kind`,
   `20261207120100_ad_attribution`.
2. Датасет Aura Web: Automatic advanced matching выключен — проверяет владелец. До рекламы — отдельный
   датасет для dev, иначе тестовые события dev попадают в статистику прода.
3. Прод-BFF, владелец в Coolify: `AD_ATTRIBUTION_ENABLED=true`, `META_CAPI_ENABLED=true`,
   `META_DATASET_ID`, `META_CAPI_ACCESS_TOKEN`; `META_TEST_EVENT_CODE` не задавать; редеплой.
4. Прод-веб: `VITE_META_PIXEL_ENABLED=true`, `VITE_META_DATASET_ID`, пересборка.
5. Проверка манора: баннер и Cookie settings, Accept и Reject, PageView, вход, оплата, отзыв согласия;
   события браузера и сервера — в Overview.

## Пиксель на проде включён — 2026-12-09

- Релиз BFF — PR #14 по «да» владельца, main `57b374a`. Прод разворачивается из main сам. Обе миграции
  применены, в логе ни предупреждений, ни ошибок.
- Владелец поставил env и сделал редеплой. Прод-BFF: `AD_ATTRIBUTION_ENABLED` и `META_CAPI_ENABLED` —
  `true`, датасет `2099884447397606`, `META_TEST_EVENT_CODE` не задан. Токен — тот же, что на bff-dev:
  сверено по отпечатку SHA-256, сам токен не выводился. При старте `MetaModule` поднялся, ошибок нет.
  Прод-веб пересобран на `bc47bb6` с пикселем: CSP пускает `connect.facebook.net` и `www.facebook.com`,
  в бандле пиксель, датасет и баннер.
- Живая проверка манора — гостем, в headless Chrome через CDP. Все запросы к `*.facebook.com` манор
  перехватывал и отвечал на них сам, в Meta из проверки ничего не ушло.
  - Первый визит: баннер есть; ничего не сохранено; ни cookie Meta, ни скрипта, ни событий.
  - Accept: выбор `ads-v1` / accepted сохранён; сохранено и первое касание (UTM и `fbclid` из ссылки).
    Cookie `_fbp` и `_fbc` стоят на `.aura-app.cc`, пиксель загрузился, ушёл PageView. После перезагрузки
    баннера нет, PageView уходит снова.
  - Отзыв в `/#cookie-settings` (переключатель → Save choices): выбор rejected, первое касание и обе
    cookie удалены. После перезагрузки нет ни пикселя, ни событий.
  - Reject в баннере: ничего не загружается и не ставится, и после перезагрузки тоже.
- **Пиксель Meta сам отбрасывает события с user agent `HeadlessChrome`** — это его защита от ботов.
  Пиксель загружается и инициализируется, но не шлёт ничего. В проверке через headless-браузер нужен
  обычный user agent, иначе событий не видно и это выглядит как поломка.
- Сервер — вход владельца с телефона, 2026-12-09, около 17:31 UTC. Манор смотрел только сводки БД и
  лог без ID:
  - Accept под входом: `POST /v1/me/ad-attribution` — 200. В `consents` одно согласие
    `AD_MEASUREMENT`: ACCEPTED, WEB, `ads-v1`, en, время браузера есть. В `ad_attributions` одна строка:
    первое касание (страница входа, без UTM и клика — сайт открыт напрямую) и контекст (`fbp`, IP,
    браузер; `fbc` нет — клика не было).
  - Старт пополнения картой ($25, не оплачено): `POST /v1/wallet/top-ups/card` — 200, затем
    `ad conversion sent`, kind `checkout`, `eventsReceived: 1`. Meta приняла InitiateCheckout с
    сервера. Парное событие браузера с тем же `eventID` владелец видит в Overview.
  - CompleteRegistration не ушёл — аккаунт не новый, так задумано. Purchase не проверен — оплаты не
    было; проверить при следующей настоящей оплате.
- Попутно, к пикселю не относится. В 17:30 BFF ответил 429 на 27 запросов Android-приложения владельца:
  переписки с 8 персонами — в том числе повторы — кошелёк и расписание. Лимит `@fastify/rate-limit` — 120
  запросов в минуту на IP (`app.setup.ts`). IP определяется верно: `trustProxy: 1`, перед BFF только
  Traefik. Но приложение на экране переписки опрашивает `/messages` и `/sessions/active` до ~100 раз в
  минуту, а веб на главной — ~35. BFF доступен только по IPv4, поэтому пользователи за общим NAT
  оператора делят один лимит. Ошибки 429 пишутся в лог как error. Отдельная задача — до роста трафика от
  рекламы: ключ лимита по пользователю для запросов со входом, реже опрос или push по WebSocket, 429 —
  уровнем warn.

## Промпт

```text
Update the Privacy Policy page (https://aura-app.cc/privacy/).

Change ONLY what is listed below, using the new text word for word. Do not reword, reorder, shorten or restyle anything else: keep the layout, the headings and their numbers, the anchors (#s01 … #s13), the table in section 03 and every existing link.

1. Header: set "Last updated" to the date you publish this change, in the site's format (for example "12 December 2026").

2. Section 02 "What we collect", subsection "Technical data": replace the sentence "On Android, Aura includes Meta's software development kit to measure our advertising, as described under Advertising measurement below." with:

On Android, Aura includes Meta's software development kit to measure our advertising, and in the web app Meta's pixel runs only if you accept ad measurement — both are described under Advertising measurement below.

3. Section 02, subsection "Advertising measurement (Android)":
a) Rename the subsection heading to "Advertising measurement".
b) In its first paragraph, replace "We do not send Meta your name, phone number, email address, messages, files or account ID." with "From the Android app we do not send Meta your name, phone number, email address, messages, files or account ID."
c) After that first paragraph, and before "We do not sell personal data, and we do not run advertising networks inside Aura.", add this paragraph:

In the web app, measurement runs only if you accept it in the cookie banner. Then Meta's pixel in your browser, and our server through Meta's Conversions API, tell Meta when you view a page, sign up, start a card payment and complete a payment, with the amount in US dollars. These events carry Meta's browser and ad-click identifiers, your IP address and browser details, and — from our server — a hashed (SHA-256) copy of your phone number and of your Aura account ID, which Meta uses to match an event to a Facebook or Instagram account. We never send Meta your name, email address, messages, files or anything about your readings. Section 12 explains the cookies, what is stored and how to change your choice.

4. Section 03, the table: right after the row "Measuring which of our ads lead to installs, sign-ups and purchases (Android)", add two rows:

Purpose: Measuring which of our ads lead to visits, sign-ups and payments in the web app, with Meta's pixel and our server
Legal basis: Your consent, given in the cookie banner (GDPR Art. 6(1)(a)), which you can withdraw at any time in Cookie settings — see 12

Purpose: Keeping a record of your cookie choice: which text you saw, what you chose, and when
Legal basis: Legal obligation (to be able to show that you consented, GDPR Art. 7(1))

5. Section 05 "Who sees your data", the "Meta Platforms" item: replace its first sentence, "Meta Platforms — measurement of our advertising on Android: receives the advertising identifier and app events described in section 02.", with:

Meta Platforms — measurement of our advertising: from the Android app, the advertising identifier and app events described in section 02; from the web app, only with your consent, the events and details described in sections 02 and 12.

Keep the rest of that item ("For this data Meta Platforms Ireland Limited and Silvermind OÜ act as joint controllers …") unchanged.

6. Section 07 "How long we keep it": right after the entry "Purchases, balance and sessions", add a new entry in the same style:

Ad measurement in the web app
Your cookie choice is kept in your browser; after 12 months, or sooner if we change the banner's text, we ask again. If you accept, your browser keeps where your first visit came from — the ad click and campaign tags in the link, the first page and the time — for 90 days, and Meta's cookies expire after 90 days; all of them are deleted from your browser when you withdraw. On our servers, where you came from is kept with your account until you withdraw or delete your account. Your IP address, browser details and Meta's identifiers are kept for 7 days, and an event older than 7 days is never sent to Meta. The record of each choice you made — which text, what you chose and when — is kept as proof of consent, also after you delete your account, without your name or phone number. Meta keeps what it receives under its own privacy policy.

7. Section 08 "Your rights": after its last paragraph (it begins "You can stop Aura from sharing your advertising identifier"), add:

In the web app you can withdraw your consent to ad measurement at any time: open Cookie settings — the link at the end of the Home page, in Me → Legal, or at web.aura-app.cc/#cookie-settings — and switch ad measurement off. Meta's pixel stops at once, its cookies and the record of where your visit came from are deleted from your browser, and if you are signed in, our servers delete where you came from and your browser details. Withdrawing does not undo events already sent to Meta; Meta's privacy policy explains how to exercise your rights with Meta directly.

Make "web.aura-app.cc/#cookie-settings" a link to https://web.aura-app.cc/#cookie-settings and "Meta's privacy policy" a link to https://www.facebook.com/privacy/policy/.

8. Section 12 "This website, the web app and cookies":
a) Keep the first paragraph (about this website) unchanged.
b) In the second paragraph, replace "The web app at web.aura-app.cc uses no analytics or advertising cookies. It keeps your sign-in and a few settings, such as your language and how you view the advisor list, in your browser's storage," with "The web app at web.aura-app.cc uses no analytics. It keeps your sign-in, a few settings, such as your language and how you view the advisor list, and your cookie choice in your browser's storage,". Keep the rest of that paragraph — Google reCAPTCHA, Stripe's payment form and cookies, "so we do not ask for consent to them" — unchanged, with its links.
c) Replace the last paragraph, "If we ever add analytics or measurement cookies, we will ask for your consent first and update this section.", with the following: a sub-heading, one paragraph, a list of four points, and two paragraphs.

Ad measurement (Meta)

On your first visit, a banner asks whether you allow ad measurement. "Accept" and "Reject" carry equal weight, and until you choose, nothing is stored for it and Meta's pixel is not loaded. If you accept:

- Meta's pixel loads from Meta's servers and sets two cookies on aura-app.cc: _fbp, which identifies your browser to Meta, and _fbc, which carries the ID of the ad click that brought you, if there was one. Both expire after 90 days. If you are logged in to Facebook or Instagram in the same browser, Meta can link these events to your account.
- The pixel tells Meta when you view a page, sign up, start a card payment and complete a payment, with the amount in US dollars.
- Your browser keeps where your first visit came from — the ad click and campaign tags in the link, the first page and the time — for 90 days, and sends it to our server with your choice when you sign in or pay.
- Our server sends Meta the same sign-up and payment events through Meta's Conversions API, with Meta's two identifiers, your IP address and browser details, and a hashed (SHA-256) copy of your phone number and of your Aura account ID. Each event carries the same ID as the pixel's, so Meta counts it once.

Meta Platforms Ireland Limited and Silvermind OÜ are joint controllers for collecting and sending this data (see 05); what Meta does with it afterwards is governed by Meta's privacy policy. How long each part is kept is set out in 07.

Your choice is remembered in your browser for 12 months, and we ask again sooner if we change the banner's text. If you are signed in, our server also records each choice — which text, what you chose and when — so that we can show that you consented. You can change your mind at any time in Cookie settings: the link at the end of the Home page, in Me → Legal, or at web.aura-app.cc/#cookie-settings. Withdrawing stops the pixel, deletes Meta's cookies and the stored first visit from your browser and, if you are signed in, our servers delete where you came from and your browser details.

In this section, make "Meta's privacy policy" a link to https://www.facebook.com/privacy/policy/ and "web.aura-app.cc/#cookie-settings" a link to https://web.aura-app.cc/#cookie-settings. Keep the anchor #s12 on this section: the cookie banner links to https://aura-app.cc/privacy/#s12.

Do not change anything else. After publishing, the page must still have sections 01–13 with anchors #s01 … #s13.
```

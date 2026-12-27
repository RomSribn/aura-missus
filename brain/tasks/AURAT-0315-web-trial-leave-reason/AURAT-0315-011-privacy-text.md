# AURAT-0315-011 — Правки Privacy Policy

Дата: 2026-12-26. Статус: **опубликовано 26.12.2026, сверено манором** (живая страница https://aura-app.cc/privacy/, около 22:45 UTC: «Last updated 26 December 2026», все пять правок дословно, старых формулировок нет). Основа — редакция от 20 December 2026 (`AURAT-0311-007`, вторая правка, и правки `AURAT-0314`). Веб идёт в прод только после публикации.

## Сверка с кодом

Слот сверил текст с вебом (`f64c080`) и веткой BFF `AURAT-0321` (`6cb08d9`). Расхождений нет.

| Что сказано | Где в коде |
|---|---|
| За что платили — хранится у каждой попытки картой и остаётся после удаления аккаунта | веб шлёт `context` со стартом; удаление аккаунта `payContext` не трогает |
| Вопрос при следующем заходе — если страницу закрыли во время оплаты | `paymentQuestion`: попытка закрыта без слова от веба |
| Вопрос после пробы — если человек не продолжил | `trialQuestion`: проба через веб, без продления, без попытки оплаты, пополнения или новой записи после её начала |
| Не чаще раза в неделю в одном браузере | отметка в браузере; сервер строже — раз в неделю на аккаунт |
| Хранится, спросили сразу или при следующем заходе | `askedOn`, только у ответа об оплате |
| Без ответа — то же самое, но без ответа | показ шлёт `answer: null` |
| При удалении аккаунта ответы стираются | у попытки очищаются поля `leave*`, строки `TrialLeaveAnswer` удаляются |
| Дата последнего вопроса — в хранилище браузера | `aura.pay-reason-asked-at` |

## Текст

Privacy Policy edits for AURAT-0315 / AURAT-0321 (the question after a free trial, and the question on a later visit about a card payment left with its page). Based on the live text of 20 December 2026. Five edits; nothing else changes. Update «Last updated» on publish.

1. Section 02 «What we collect» → «Payments, balance and sessions», the paragraph «We keep your balance and your session history: …» — new sentence after «… what it cost, and any refund or dispute.»:

For a card payment in the web app we also keep what it was for — a booking, a top-up, or more time after a free trial or in a session.

2. Section 02, the paragraph «If you leave a payment without paying …» — replaced by:

If you leave a payment without paying — a card payment in the web app, or a purchase through Google Play or the App Store in the Aura app — Aura may ask what stopped you, no more than once a week in the same browser or on the same phone. In the web app we may ask right away or, if you closed the page while paying, on a later visit. After a free trial in the web app, if you did not go on, the web app may also ask what stopped you from continuing. Answering is optional. We keep the answer you tap, such as "Not now", or the words you write under "Other" (up to 300 characters), and when we asked — about a payment, together with what you were paying for and whether we asked right away or on a later visit; after a free trial, together with that trial. In the web app we keep an answer about a payment with the payment attempt; in the app, also the amount you chose, whether you opened the store's payment sheet, and whether you use Android or iOS. The app keeps only the date it last asked on your phone. Please do not write card details or other personal information there. If you close the question without answering, we keep the same, without an answer.

3. Section 03 table (purposes and legal bases) — the row «Asking why a payment in the web app or the app was left unpaid …» becomes:

Purpose: Asking why a payment in the web app or the app was left unpaid, or what stopped you from continuing after a free trial in the web app, and keeping your answer — the option you tap or the words you write
Legal basis: Legitimate interests — understanding what stops people from paying or from going on after a free trial, so that we can improve Aura. Answering is optional, and you can object at any time (see Your rights)

4. Section 07 «How long we keep it» — the entry «Why a payment was left unpaid» becomes:

Why a payment was left unpaid, or what stopped you after a free trial
Kept while your account exists, including any words you wrote. Erased when you delete your account — in the web app, even where the record of the payment attempt or of the session itself is kept (see Purchases, balance and sessions). What a card payment was for stays with the record of that payment attempt, like its amount.

5. Section 12 «This website, the web app and cookies», second paragraph — «… your cookie choice and the date it last asked why a payment was left unpaid in your browser's storage …» becomes:

… your cookie choice and the date it last asked why a payment was left unpaid or what stopped you after a free trial in your browser's storage …

# AURAT-0248-018 — Манор: сверка промптов Terms и Privacy перед публикацией (вместе с AURAT-0243)

Date: 2026-12-13 · Манор `manor-1d` по слову владельца «Сверить промпты». Заменяет для публикации `007` и
`AURAT-0243-014` (v2.1): оба уходят **одним промптом** (решение владельца).

## Что сверено

**Живые страницы, 2026-12-13** (снятые через headless Chrome, `innerText`):
- Terms — «Last updated 1 December 2026», якоря `#s01…#s15`. О Луне ничего нет.
- Privacy — «Last updated 11 December 2026», якоря `#s01…#s13`. Правки `AURAT-0243` v2.1 **не опубликованы**: в §05
  стоит старая фраза «Notifications tell your device…», строк про предложения команды нет. О Луне ничего нет.
- Каждое место вставки и каждая заменяемая фраза обоих промптов есть на странице ровно один раз:
  - Terms: абзацы «Paid sessions are private conversations with an advisor» и «Cancelling and rescheduling» — подряд
    в §06; метки «Buying in the app.» / «Buying on the web.» в §07;
  - Privacy: строки §03 «Processing credit purchases, sessions and refunds, and keeping accounting records» и
    «Service notifications about new messages and your sessions»; в §05 пункт «Google (Firebase) — …» и фраза
    про уведомления; в §07 «Push notification tokens»; в §10 фраза «Push notifications tell you when an advisor
    replies and when a paid session starts or ends.».

**Код** (BFF develop `8210fd8`, приложение develop `f48357c`):
- пороги $20…$350 и 2…25%, имена уровней — `LOYALTY_LEVELS`;
- окно 30 дней, шаг убывания 7 дней — `LOYALTY_WINDOW_MS`, `LOYALTY_WANE_STEP_MS`;
- в сумму идут `TOPUP` и возвраты / споры; `PROMO_CREDIT` и `SESSION_*` — нет (`LOYALTY_COUNTED_TYPES`);
- лестница продлений `[2, 3, 5, 7, 10, 14, 19, 25]`, потолок 50% — `EXTENSION_LADDER_PCT`, `EXTENSION_DISCOUNT_CAP_PCT`;
- напоминание — только Android, локальное (notifee), за 3 дня до понижения, окно 10:00–20:00, **перед каждым из
  первых трёх понижений одного убывания** (`MOON_REMINDER_MAX_ORDINAL = 3`, `AURAF-0025` «Напоминание»);
  выключается возражением против предложений (`remindersAllowed = !hasOfferObjection`) — та же отметка, что
  ставит `AURAT-0243`.

## Что изменено против `007` и `0243-014`

1. **Число напоминаний.** В `007` — «remind you once». Код и решение `AURAF-0025` — перед каждым из первых трёх
   понижений. Исправлено в Terms («Rising and waning») и в фразе Privacy §10.
2. **§10 Privacy — порядок.** `0243` заменяет первую фразу §10, а `007` вставлял фразу о Луне «после первой
   фразы, что кончается на "starts or ends."» — после правки `0243` такой фразы нет. В общем промпте фраза о Луне
   стоит сразу за текстом `0243`.
3. **«What counts»** — добавлено «including credits bought when you pay for a session or an extension» (владелец,
   «Добавить»: его вопрос, считается ли оплата сессии). Карта и веб не названы — `008`, Google Play.
4. **Лестница продлений** — абзац «Extension discounts» остаётся (владелец, «Оставить»), хотя
   `EXTENSION_LADDER_LAUNCHED_AT` на проде не задан и клиентские `AURAT-0252` / `0253` не начаты.
5. Одна дата «Last updated» на обеих страницах; в Privacy «section 07 included» из `007` убрано — §07 теперь
   получает запись `0243`.

## Промпт (один, в Claude Design; копировать только текст внутри блока)

```text
Update two pages of the site: the Terms of Service (https://aura-app.cc/terms/) and the Privacy Policy (https://aura-app.cc/privacy/).

Change ONLY what is listed below, using the new text word for word. Do not reword, reorder, shorten or restyle anything else: keep the layout, the headings and their numbers, the anchors (#s01 … #s15 on the Terms, #s01 … #s13 on the Privacy Policy), the table in section 03 of the Privacy Policy and every existing link.

TERMS OF SERVICE

1. Header: set "Last updated" to the date you publish this change, in the site's format (for example "15 December 2026").

2. Section 06 "Free start, paid depth": right after the paragraph that begins "Paid sessions are private conversations with an advisor" and before the paragraph that begins "Cancelling and rescheduling", add the blocks below, in this order. Each bold lead-in starts a paragraph, in the same bold-label style section 07 uses ("Buying in the app.", "Buying on the web."). Show the eight levels as a simple two-column list or small table in the page's existing style — level name, then "from $N topped up · N% off" — not as an image.

Moon levels. The more you have topped up in the last 30 days, the fuller your Moon, and the bigger the discount on every paid session you book and every extension:

New Moon — from $20 topped up · 2% off
Young Moon — from $40 topped up · 3% off
Waxing Crescent — from $60 topped up · 5% off
First Quarter — from $90 topped up · 7% off
Waxing Gibbous — from $130 topped up · 10% off
Bright Gibbous — from $180 topped up · 14% off
Almost Full — from $250 topped up · 19% off
Full Moon — from $350 topped up · 25% off

What counts. "Topped up in the last 30 days" is the credits you bought over the last 30 days — including credits bought when you pay for a session or an extension — less any of those purchases that was refunded or reversed (see 07). A refund or a reversed payment counts from the day of the top-up it takes back, so a level that money gave you is lost at once. Credits we give you for free, for example with a promo code, do not count, and spending credits on sessions does not lower it.

Rising and waning. Your Moon rises as soon as a top-up takes you to a new level. When what you topped up in the last 30 days falls below your level, your Moon begins to wane: it keeps its level for one more week, then wanes by one level each week, until it matches what you topped up in the last 30 days. A new top-up stops the wane at once and can raise your Moon again. The app may remind you a few days before each of the first three times your Moon wanes by a level.

Which discount applies. The discount of your level applies to the price of a session when you book it or extend it, never to the credits you buy. When more than one discount could apply to a booking — your first-session discount, a seasonal offer or your Moon level — you get the biggest one, not their sum. Your Moon belongs to your account: it has no cash value, and it is not carried over to another account, including a new account created after deleting one. We may change the levels, thresholds and discounts, or end the programme, for future bookings; a discount already applied to a booking stays.

Extension discounts. Within one session, every extension costs less than the one before: the first extension is 2% off, the second 3%, then 5%, 7%, 10%, 14% and 19%, and the eighth and every later one 25%. This discount is added to the discount of your Moon level or of a seasonal offer, up to 50% off in total; a seasonal offer of more than 50% stays as it is. It applies to extensions only — not to booking a session — and is never added to the first-session discount.

3. Sections 01–05 and 07–15 stay exactly as they are, and so does the rest of section 06.

PRIVACY POLICY

4. Header: set "Last updated" to the same date as the Terms of Service.

5. Section 03, the table: in the row whose purpose is "Service notifications about new messages and your sessions", replace the purpose with this text and keep its legal basis ("Performance of a contract") as it is:

Service notifications about new messages and your sessions, and occasional service notices from our team about your account or sessions

6. Section 03, the table: right after the row changed in step 5, add two rows:

Purpose: Occasional offers from our team by push notification, such as a promo code
Legal basis: Legitimate interests — telling our customers about offers for Aura. You can object at any time (see Notifications and marketing)

Purpose: Keeping a record of the notices and offers our team sends you: the text, when it was sent and who sent it
Legal basis: Legitimate interests — being able to check what was sent to you, and by whom

7. Section 03, the table: right after the row "Processing credit purchases, sessions and refunds, and keeping accounting records", add two rows:

Purpose: Working out your Moon level and its discount from what you topped up in the last 30 days, as described in our Terms of Service
Legal basis: Performance of a contract

Purpose: Reminding you in the Android app before your Moon wanes
Legal basis: Legitimate interests — telling you about a discount you have. You can object at any time (see Your rights), and the reminders stop

8. Section 05 "Who sees your data", in the list of service providers: in the item that begins "Google (Firebase) — phone-number sign-in and push notifications.", replace the sentence "Notifications tell your device that a new message has arrived; they do not contain the message text." with:

Notifications about new messages only tell your device that a message has arrived; they do not contain the message text. A notice or offer from our team carries its own short text, which passes through Firebase (and, on iOS, Apple) to reach your device.

9. Section 07 "How long we keep it": add one entry right after "Push notification tokens", in the same style as the others (a bold label, then the text):

Label: Notices and offers from our team
Text: The text of each one, when it was sent and which member of our team sent it: 12 months from sending, then erased. They are erased earlier if you delete your account. If you have asked us not to send you offers, we keep that request for as long as your account exists.

10. Section 10 "Notifications and marketing": in its first paragraph, replace the sentence "Push notifications tell you when an advisor replies and when a paid session starts or ends." with the text below, and keep the rest of the paragraph as it is:

Push notifications tell you when an advisor replies and when a paid session starts or ends, and occasionally bring a service notice from our team about your account or sessions. Our team may also occasionally send you an offer by push notification, such as a promo code. You can object to these offers at any time by writing to privacy@aura-app.cc, and we will stop sending them; turning notifications off in your device settings stops all of them. If you have a Moon level, the Android app may also remind you a few days before each of the first three times your Moon wanes by a level; it schedules these reminders on your device from the dates our server sends it, and you can turn them off in your device settings or by objecting (see 08).

11. Every other section and subsection of the Privacy Policy stays exactly as it is.

Do not change anything else. After publishing, the Terms of Service must still have sections 01–15 with anchors #s01 … #s15, and the Privacy Policy sections 01–13 with anchors #s01 … #s13.
```

## Когда публиковать

Перед прод-релизом BFF (`AURAF-0025`, «Порядок слотов» п. 1; `AURAT-0243-020`) и как можно ближе к нему: Terms
описывают программу, которая заработает только с `LOYALTY_LAUNCHED_AT`. Если до публикации одна из страниц
изменится — сначала заново сверить места вставки.

## После публикации

Манор снимает обе страницы и сверяет:
- Terms §06 — пять блоков и восемь уровней, дословно, между «Paid sessions…» и «Cancelling and rescheduling»;
- Privacy — §03: одна правка и четыре новые строки; §05 — правка; §07 — новая запись; §10 — новый текст;
- обе даты одинаковые, якоря на месте, остальное не изменилось.

Результат — `AURAT-0248-0NN-terms-privacy-published.md` (и ссылка из `AURAT-0243`). После него — вопрос владельцу
о прод-релизе BFF.

## Осталось от `007`

- Terms только на английском (`/de/terms/` и др. — 404); перевод юридических текстов — вопрос к юристу (`AURAI-0010`).
- Перед включением Луны на проде — по `014`: правила для чаттеров (`AURAF-0025-012`), клиентские задачи.

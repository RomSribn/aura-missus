# AURAT-0248-007 — Terms и Privacy: промпт для Claude Design

Date: 2026-12-12 · Status: **черновик промпта, на ревью манору и владельцу**.

Основа — спека `005` §12 и фича `AURAF-0025` («Документы и сторы»). Термины — как договорились с исполнителем
`AURAT-0245`: сумма уровня — «topped up in the last 30 days», понижение — только «wane».

## Когда публиковать

**До прод-релиза BFF** (блокер, `AURAF-0025` «Порядок слотов» п. 1). Опубликовать раньше, чем на проде задан
`LOYALTY_LAUNCHED_AT`. Абзац про лестницу продлений публикуется в том же промпте. `EXTENSION_LADDER_LAUNCHED_AT`
задают после этой публикации и после задач клиентов `AURAT-0252` и `AURAT-0253`.

Порядок отправки — как у `AURAT-0244-009`:
- один промпт в Claude Design;
- копировать только текст внутри блока;
- после публикации манор снимает обе страницы и сверяет их с промптом.

Промпт сверен с живыми страницами 2026-12-12:
- Terms — «Last updated 1 December 2026», разделы 01–15;
- Privacy — «Last updated 11 December 2026», разделы 01–13, вставки `AURAT-0244` уже стоят.

Если до публикации одна из страниц изменится, сначала сверить места вставки.

## Промпт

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

What counts. "Topped up in the last 30 days" is the credits you bought over the last 30 days, less any of those purchases that was refunded or reversed (see 07). A refund or a reversed payment counts from the day of the top-up it takes back, so a level that money gave you is lost at once. Credits we give you for free, for example with a promo code, do not count, and spending credits on sessions does not lower it.

Rising and waning. Your Moon rises as soon as a top-up takes you to a new level. When what you topped up in the last 30 days falls below your level, your Moon begins to wane: it keeps its level for one more week, then wanes by one level each week, until it matches what you topped up in the last 30 days. A new top-up stops the wane at once and can raise your Moon again. The app may remind you once, a few days before your Moon wanes.

Which discount applies. The discount of your level applies to the price of a session when you book it or extend it, never to the credits you buy. When more than one discount could apply to a booking — your first-session discount, a seasonal offer or your Moon level — you get the biggest one, not their sum. Your Moon belongs to your account: it has no cash value, and it is not carried over to another account, including a new account created after deleting one. We may change the levels, thresholds and discounts, or end the programme, for future bookings; a discount already applied to a booking stays.

Extension discounts. Within one session, every extension costs less than the one before: the first extension is 2% off, the second 3%, then 5%, 7%, 10%, 14% and 19%, and the eighth and every later one 25%. This discount is added to the discount of your Moon level or of a seasonal offer, up to 50% off in total; a seasonal offer of more than 50% stays as it is. It applies to extensions only — not to booking a session — and is never added to the first-session discount.

3. Sections 01–05 and 07–15 stay exactly as they are, and so does the rest of section 06.

PRIVACY POLICY

4. Header: set "Last updated" to the same date as the Terms of Service.

5. Section 03, the table: right after the row "Processing credit purchases, sessions and refunds, and keeping accounting records", add two rows:

Purpose: Working out your Moon level and its discount from what you topped up in the last 30 days, as described in our Terms of Service
Legal basis: Performance of a contract

Purpose: Reminding you in the Android app before your Moon wanes
Legal basis: Legitimate interests — telling you about a discount you have. You can object at any time (see Your rights), and the reminders stop

6. Section 10 "Notifications and marketing": right after its first sentence (the one that ends "when a paid session starts or ends."), add this sentence:

If you have a Moon level, the Android app may also remind you once, a few days before your Moon wanes; it schedules the reminder on your device from the dates our server sends it, and you can turn it off in your device settings or by objecting (see 08).

7. Every other section and subsection of the Privacy Policy stays exactly as it is — section 07 included.

Do not change anything else. After publishing, the Terms of Service must still have sections 01–15 with anchors #s01 … #s15, and the Privacy Policy sections 01–13 with anchors #s01 … #s13.
```

## После публикации

Манор снимает обе страницы и сверяет:
- в Terms §06 стоят пять блоков и список восьми уровней — дословно и в указанном месте;
- в Privacy §03 добавлены две строки, в §10 — одна фраза;
- обе даты обновлены, остальное не изменилось.

Результат — в `AURAT-0248-0NN-terms-privacy-published.md`.

## Сверено с кодом (почему текст именно такой)

| Фраза в Terms | Код |
|---|---|
| Пороги $20…$350, 2…25% | `LOYALTY_LEVELS` в `loyalty-policy.ts` |
| «less any … refunded or reversed», «counts from the day of the top-up» | `toLoyaltyMovements`: возврат и спор — на дату пополнения (`anchorAt`) |
| «free credits … do not count», «spending … does not lower it» | `LOYALTY_COUNTED_TYPES` без `PROMO_CREDIT` и `SESSION_*` |
| «keeps its level for one more week, then wanes by one level each week» | `level = max(L₀(t), k − ⌊(t − f_k)/7d⌋)`: шаг через 7 дней после выпадения суммы |
| «A new top-up stops the wane at once» | новый уровень по сумме — `max` с `L₀` |
| «biggest one, not their sum» | `priceBlock`: большая в центах; ничья → кампания → уровень → оффер |
| «book it or extend it» | `priceBlock` при брони, `priceExtension` при продлении |
| Лестница 2…25%, «up to 50%», «more than 50% stays» | `EXTENSION_LADDER_PCT`, `EXTENSION_DISCOUNT_CAP_PCT`, `pct = max(base, min(50, base + step))` |
| «never added to the first-session discount» | база продления — `offerAvailable: false` |
| «not carried over to another account» | уровень считается по журналу своего кошелька |

## Заметить владельцу

1. **«На всех языках».** Terms на сайте только на английском: `/de/terms/` и другие языки отдают 404. Перевод юридических
   текстов — открытый вопрос `AURAI-0010` («законы о государственном языке… вопрос к юристу»). Промпт правит
   английскую страницу. Строку `AURAF-0025-013` после публикации отмечаю как «Terms (en)».
2. **Добавлено сверх спеки** — фраза «We may change the levels… or end the programme, for future bookings; a
   discount already applied to a booking stays». Это защита для изменения порогов. Ничего не обещает сверх кода:
   цена фиксируется в брони. Можно убрать.
3. **Напоминание в Terms без платформы.** В Terms сказано «The app may remind you», в Privacy — «the Android app».
   В Terms это условие программы, в Privacy — описание обработки данных. iOS-напоминаний нет (App Store 4.5.4,
   `AURAT-0243`).
4. **Веб в «What counts» не назван.** Сказано «the credits you bought» — это любой канал. Так текст не ведёт к
   оплате мимо Play, хотя Terms и не экран приложения (`008`).

# AURAT-0273-007 — Юрпроверка: правки Terms и Privacy перед выкаткой пробы и данных квиза

Date: 2026-12-15 · Манор `manor-1d`.

## Слово владельца

На вопрос манора «Кто проверяет тексты перед публикацией?» владелец ответил: «Я сам по черновикам (Recommended)».

Порядок — как в `AURAT-0209-026/027`:
1. манор пишет точные промпты;
2. владелец читает, одобряет и отправляет их в Claude Design;
3. манор снимает живые страницы и сверяет с промптами.

## Что не так на живых страницах (снимок 2026-12-15, обе «Last updated 13 December 2026»)

- **Terms** (`/terms/`, разделы 01–15): о пробе нет ни слова.
  Условия из спеки `002` §10 (решения владельца В1–В5, Р1–Р5) — в §06 «Free start, paid depth», возврат — в §07.
- **Privacy** (`/privacy/`, разделы 01–13):
  - §05: «They do not see your email address or your date of birth.» После `AURAT-0276` это неправда. Советник
    видит дату рождения, возраст и знак у всех сессий, где дата есть в профиле (решение «Всегда, если есть»), и ответы
    квиза — даже без вопроса (решение «Уходят всегда»).
  - Вопрос брони (`AURAT-0121`, советник видит его с тех пор) в политике не упомянут нигде.
  - Отпечаток номера после удаления аккаунта с `AURAT-0274` помнит и пробу (`erasedPhones.trialBarred`). Абзац
    §02 и строка §03 называют только скидку первой сессии и промокоды.
  - Хранение: вопрос и ответы квиза стираются при удалении аккаунта (`removePersonalRows`), заметки — вместе с
    разговором. В §07 этого блока нет.

## Решения владельца по текстам

- **Р1 — пункт 7 промпта Privacy, фраза в §04.** §04 называет «love life» особой категорией (ст. 9 GDPR). Ответы
  квиза — выбор из списка: тема и «как сейчас» («I’m single», «I’m at a crossroads», «I feel anxious»).
  - Статус отношений как таковой — обычные данные: семейное положение в ст. 9 не входит.
  - Предложение манора — сказать прямо, что это выбор из списка, а не то, что человек пишет в чат, и что советник
    видит его для подготовки. Основание — исполнение договора, как у остального в брони.
  - Без пункта 7 политика молчит, к какой категории ответы относятся.
- **Р2 — строка в самом квизе.** «Your advisor will see your answers to prepare for your reading.» — на шаге
  ситуации, 24 языка, маленькая задача веба. Информация в момент сбора (ст. 13). Сейчас о советнике говорит только
  шаг карты, а ссылка на Privacy есть лишь в шторке брони.
- **Попутно, не блокирует — Р3.** Вопрос брони — свободный текст, как сообщение в чат. Уходит советнику до коробки
  согласия на чувствительные данные: она стоит над полем сообщения и показывается перед первым сообщением. Если в
  вопросе здоровье («Will my surgery go well?»), согласия ещё нет. Пробел с `AURAT-0121`. Возможная правка — коробка
  согласия чата в шторке брони, когда к брони приложен вопрос, а согласия ещё нет. Отдельная задача.

## Промпт 1 — Terms

```text
Update the Terms of Service page (https://aura-app.cc/terms/).

Change ONLY what is listed below, using the new text word for word. Do not reword, reorder, shorten or restyle anything else: keep the layout, the headings and their numbers, the anchors (#s01 … #s15), the list of Moon levels in section 06 and every existing link.

1. Header: set "Last updated" to the date you publish this change, in the site's format (for example "16 December 2026").

2. Section 06 "Free start, paid depth": right after the paragraph that begins "Paid sessions are private conversations with an advisor" and ends "and we may change them for future purchases and bookings.", insert this new paragraph. Start it with "Free trial." in bold, the same way the next paragraph starts with "Moon levels.":

Free trial. If you have not had a paid session or a free trial before, you can start a free trial session with an advisor: the first 3 minutes of a private session cost nothing. There is one free trial per person and per phone number. The 3 minutes start with the advisor's first reply to you, so waiting for that reply does not use them. If you have written to the advisor, or asked a question when booking, and the advisor does not reply within 10 minutes of the start, the trial ends unused and you can start it again later. If you book a trial for a later time and neither write nor have asked a question within 15 minutes of its start, the trial counts as used. A trial has no cash value and cannot be transferred or exchanged for credits, and minutes you do not use are not kept. Once the advisor has replied, you can add paid minutes to the trial: the first such extension gets your first-session discount, which is then used. If you do not extend, your first-session discount stays for your next booking. We may refuse or end a trial if we believe it is being misused, for example with several accounts or phone numbers.

3. Section 07 "Payments and refunds", the paragraph that begins "Booked sessions.": right after its sentence "If a session failed for technical reasons on our side, write to support@aura-app.cc and we will credit or refund it.", add this sentence:

A free trial costs nothing, so there is nothing to refund for it; paid minutes added to a trial are an extension like any other.

Do not change anything else. After publishing, the page must still have sections 01–15 with anchors #s01 … #s15.
```

Сверено с кодом (`AURAT-0274`):
- кто имеет право — `trialBarred`: была непрерванная и не оставшаяся без ответа проба или платная сессия;
- окна 10 и 15 минут — `TRIAL_ANSWER_WAIT_MINUTES`, `TRIAL_NO_SHOW_MINUTES`;
- до ответа не продлить — 409 `trial_not_started`;
- первое продление — `FIRST_SESSION`, `pct = max(base, 50)`, оффер считается использованным.

## Промпт 2 — Privacy

```text
Update the Privacy Policy page (https://aura-app.cc/privacy/).

Change ONLY what is listed below, using the new text word for word. Do not reword, reorder, shorten or restyle anything else: keep the layout, the headings and their numbers, the anchors (#s01 … #s13), the table in section 03 and every existing link.

1. Header: set "Last updated" to the date you publish this change, in the site's format (for example "16 December 2026").

2. Section 02 "What we collect", subsection "What you share in Aura", first paragraph: right after the sentence "The tarot cards dealt to you and the choices you make in a reading." insert this sentence:

When you book a session: the question you book with, if you add one, and — if you book after the quiz on our website — your answers to it: the topic, how things are for you right now, the ready question you picked and the card of the day you turned over.

3. Section 02, the paragraph that begins "When you delete your account, we keep a one-way fingerprint of your phone number": replace "whether the account had already received the first-session discount" with "whether the account had already had a free trial or received the first-session discount". Keep the rest of that paragraph as it is.

4. Section 03, the table:
a) In the row "Showing your name, phone number, profile photo and chat language to our advisor team", replace the purpose with "Showing your name, phone number, profile photo and chat language to our advisor team, and — when you book a session — your date of birth with the age and zodiac sign worked out from it, the question you book with and your quiz answers, so that the advisor can prepare for your reading". Keep its legal basis "Performance of a contract".
b) In the row "Making sure one-time offers (the first-session discount, promo codes) are not claimed again by deleting and re-creating an account", replace "(the first-session discount, promo codes)" with "(the free trial, the first-session discount, promo codes)". Keep its legal basis.

5. Section 05 "Who sees your data", the paragraph that begins "Our advisor team sees your conversations with advisors": replace the sentence "They do not see your email address or your date of birth." with:

When you book a session, they also see your date of birth if you have added it to your profile, with your age and zodiac sign worked out from it, the question you book with, and — if you booked after the quiz on our website — your answers to it: the topic, how things are for you right now, the ready question you picked and the card of the day. They do not see your email address.

6. Section 07 "How long we keep it": right after the block "Conversations and files", add a new block in the same style as the others, with the heading "Booking question and quiz answers" and this text:

Kept with the session while your account exists. They are erased when you delete your account, including the notes in our customer-conversation tool, even where the record of the session itself is kept for accounting (see Purchases, balance and sessions).

7. Section 04 "Readings are not health data", first paragraph: right after its last sentence, "We use them only with your explicit consent (GDPR Art. 9(2)(a)), and only to deliver your readings.", add:

The quiz on our website asks you to pick a topic and how things are for you right now from a short list, such as "I'm single" or "I'm at a crossroads". These are choices from a list, not the details you may write in chat; if you book after the quiz, your advisor sees them to prepare for your reading (see 05).

Do not change anything else. After publishing, the page must still have sections 01–13 with anchors #s01 … #s13.
```

Пункт 7 — по решению Р1: если владелец его не берёт, удалить пункт целиком.

## Что ещё не меняется

- Согласие в шторке пробы — «I agree to the Terms of Service.» (`terms-v1`), текст тот же. BFF засчитывает его
  оплате продления картой (`termsConsentSessionId`). Отдельная коробка возврата у продления (`extension-v1`)
  остаётся.
- `/delete-account/` — вопрос и ответы квиза стираются вместе с аккаунтом, как разговор.

## Дальше

1. Владелец решает Р1–Р3, одобряет тексты и отправляет промпты в Claude Design.
2. Манор снимает обе страницы и сверяет с промптами.
3. Вопрос о выкатке на прод:
   - BFF main с миграциями `0272` / `0274` / `0276`;
   - на проде `TAROT_GUEST_CLAIM_KEY`, `TRIAL_SESSION_ENABLED`, `desk:setup`;
   - web main.

## Ответы владельца (2026-12-15, AskUserQuestion манора, дословно)

- Тексты: «Одобрить с пунктом 7 (Recommended)» — оба промпта как есть, с пунктом 7 Privacy.
- Р2, строка в квизе: «Не нужно».
- Р3, согласие для вопроса брони: «оставь в беклоге на потом» — записано в бэклог (`active-work.md`, Paused).

Дальше: владелец отправляет оба промпта в Claude Design и публикует, манор сверяет живые страницы.

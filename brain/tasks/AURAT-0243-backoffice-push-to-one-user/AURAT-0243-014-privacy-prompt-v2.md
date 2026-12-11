# AURAT-0243-014 — Privacy: промпт для Claude Design, v2

Date: 2026-12-11 · Status: **черновик промпта v2** — заменяет `010`. Причина: В1 владельца — предложения одному
человеку без согласия (`013`); основание — законный интерес, нужен способ возразить. Срок журнала 12 месяцев — В6
(одобрено, `012`). Правка v2.1 (`015`): из §10 убрано «or telling us in the chat».

## Когда публиковать

**До релиза на прод.** До мёржа в develop публиковать не обязательно: на bff-dev реальных людей нет.

Отправлять так же, как `AURAT-0244-009`:
- один промпт в Claude Design;
- копировать только текст внутри блока;
- после публикации манор снимает страницу и сверяет с промптом.

Основа — живая страница на дату публикации. Формулировки ниже сверены по снимку `AURAT-0202-005` и цитатам манора
из живой страницы (`008`, замечание 1). Если к публикации их уже изменили, промпт не годится — переписать.

Покрыты служебные пуши **и** предложения одному человеку от команды (`013`). Массовые промо-пуши из Firebase
Console (topic `promo`) — по-прежнему за согласием `AURAT-0140`, их правка Privacy — вместе с ней.

## Промпт

```text
Update one page of the site: the Privacy Policy (https://aura-app.cc/privacy/).

Change ONLY what is listed below, using the new text word for word. Do not reword, reorder, shorten or restyle anything else: keep the layout, the headings and their numbers, the anchors (#s01 … #s13), the table in section 03 and every existing link.

1. Header: set "Last updated" to the date you publish this change, in the site's format (for example "15 December 2026").

2. Section 03, the table: in the row whose purpose is "Service notifications about new messages and your sessions", replace the purpose with this text and keep its legal basis ("Performance of a contract") as it is:

Service notifications about new messages and your sessions, and occasional service notices from our team about your account or sessions

3. Section 03, the table: right after the row changed in step 2, add two rows:

Purpose: Occasional offers from our team by push notification, such as a promo code
Legal basis: Legitimate interests — telling our customers about offers for Aura. You can object at any time (see Notifications and marketing)

Purpose: Keeping a record of the notices and offers our team sends you: the text, when it was sent and who sent it
Legal basis: Legitimate interests — being able to check what was sent to you, and by whom

4. Section 05 "Who sees your data", in the list of service providers: in the item that begins "Google (Firebase) — phone-number sign-in and push notifications.", replace the sentence "Notifications tell your device that a new message has arrived; they do not contain the message text." with:

Notifications about new messages only tell your device that a message has arrived; they do not contain the message text. A notice or offer from our team carries its own short text, which passes through Firebase (and, on iOS, Apple) to reach your device.

5. Section 07 "How long we keep it": add one entry right after "Push notification tokens", in the same style as the others (a bold label, then the text):

Label: Notices and offers from our team
Text: The text of each one, when it was sent and which member of our team sent it: 12 months from sending, then erased. They are erased earlier if you delete your account. If you have asked us not to send you offers, we keep that request for as long as your account exists.

6. Section 10 "Notifications and marketing": in its first paragraph, replace the sentence "Push notifications tell you when an advisor replies and when a paid session starts or ends." with:

Push notifications tell you when an advisor replies and when a paid session starts or ends, and occasionally bring a service notice from our team about your account or sessions. Our team may also occasionally send you an offer by push notification, such as a promo code. You can object to these offers at any time by writing to privacy@aura-app.cc, and we will stop sending them; turning notifications off in your device settings stops all of them.

Do not change anything else. After publishing, the Privacy Policy must still have sections 01–13 with anchors #s01 … #s13.
```

## После публикации

Манор снимает страницу и сверяет: правка и две новые строки в §03, правка в §05, новая запись в §07, правка в
§10 стоят дословно, дата обновлена, остальное не изменилось. Результат — в `AURAT-0243-0NN-privacy-published.md`.

## Вне правки — заметить владельцу

- `/delete-account/` не меняется: журнал удаляется с аккаунтом, как и остальные личные данные, а список «Deleted»
  там общий («your profile…», «your conversations…»). Если владелец хочет явную строку — добавить пунктом
  «notices our team sent you» в «Deleted».
- §06 «Transfers outside the EEA» уже называет Google и Apple — новой правки не нужно.

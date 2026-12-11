# AURAT-0243-010 — Privacy: промпт для Claude Design

Date: 2026-12-11 · Status: **черновик промпта** (замечание манора 1, `008`). Срок журнала 12 месяцев — В6 спеки
`009`; текст и срок утверждает владелец вместе со спекой.

## Когда публиковать

**До релиза на прод.** До мёржа в develop публиковать не обязательно: на bff-dev реальных людей нет.

Отправлять так же, как `AURAT-0244-009`:
- один промпт в Claude Design;
- копировать только текст внутри блока;
- после публикации манор снимает страницу и сверяет с промптом.

Основа — живая страница на дату публикации. Формулировки ниже сверены по снимку `AURAT-0202-005` и цитатам манора
из живой страницы (`008`, замечание 1). Если к публикации их уже изменили, промпт не годится — переписать.

Покрыты только **служебные** пуши (В1 = A). «Предложения» добавят свою правку Privacy вместе с `AURAT-0140`.

## Промпт

```text
Update one page of the site: the Privacy Policy (https://aura-app.cc/privacy/).

Change ONLY what is listed below, using the new text word for word. Do not reword, reorder, shorten or restyle anything else: keep the layout, the headings and their numbers, the anchors (#s01 … #s13), the table in section 03 and every existing link.

1. Header: set "Last updated" to the date you publish this change, in the site's format (for example "15 December 2026").

2. Section 03 "Why we use it", the table: in the row whose purpose is "Service notifications about new messages and your sessions", replace the purpose with this text and keep its legal basis ("Performance of a contract") as it is:

Service notifications about new messages and your sessions, and occasional service notices from our team about your account or sessions

3. Section 03, the table: right after the row changed in step 2, add one row:

Purpose: Keeping a record of the notices our team sends you: the text, when it was sent and who sent it
Legal basis: Legitimate interests — being able to check what was sent to you, and by whom

4. Section 05 "Who sees your data", in the list of service providers: in the item that begins "Google (Firebase) — phone-number sign-in and push notifications.", replace the sentence "Notifications tell your device that a new message has arrived; they do not contain the message text." with:

Notifications about new messages only tell your device that a message has arrived; they do not contain the message text. A service notice from our team carries its own short text, which passes through Firebase (and, on iOS, Apple) to reach your device.

5. Section 07 "How long we keep it": add one entry right after "Push notification tokens", in the same style as the others (a bold label, then the text):

Label: Notices from our team
Text: The text of each notice, when it was sent and which member of our team sent it: 12 months from sending, then erased. They are erased earlier if you delete your account.

6. Section 10 "Notifications and marketing": in its first paragraph, replace the sentence "Push notifications tell you when an advisor replies and when a paid session starts or ends." with:

Push notifications tell you when an advisor replies and when a paid session starts or ends, and occasionally bring a service notice from our team about your account or sessions.

Do not change anything else. After publishing, the Privacy Policy must still have sections 01–13 with anchors #s01 … #s13.
```

## После публикации

Манор снимает страницу и сверяет: две правки и одна новая строка в §03, правка в §05, новая запись в §07, правка в
§10 стоят дословно, дата обновлена, остальное не изменилось. Результат — в `AURAT-0243-0NN-privacy-published.md`.

## Вне правки — заметить владельцу

- `/delete-account/` не меняется: журнал удаляется с аккаунтом, как и остальные личные данные, а список «Deleted»
  там общий («your profile…», «your conversations…»). Если владелец хочет явную строку — добавить пунктом
  «notices our team sent you» в «Deleted».
- §06 «Transfers outside the EEA» уже называет Google и Apple — новой правки не нужно.

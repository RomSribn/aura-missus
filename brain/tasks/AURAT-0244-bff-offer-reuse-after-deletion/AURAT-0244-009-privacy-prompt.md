# AURAT-0244-009 — Privacy и /delete-account/: промпт для Claude Design

Date: 2026-12-11 · Status: **черновик промпта**. Текст одобрен владельцем в спеке `006` §7, срок — 12 месяцев (`007`).

## Когда публиковать

**До релиза на прод.** До мёржа в develop публиковать не обязательно: на bff-dev реальных людей нет.

Отправлять так же, как `AURAT-0209-026` / `027`:
- один промпт в Claude Design;
- копировать только текст внутри блока;
- после публикации манор снимает обе страницы и сверяет с промптом.

Основа — живые страницы на дату публикации. Если к тому времени `AURAT-0209-027` ещё не опубликован, его правки
не трогать: этот промпт меняет только перечисленное ниже.

## Промпт

```text
Update two pages of the site: the Privacy Policy (https://aura-app.cc/privacy/) and Delete your account (https://aura-app.cc/delete-account/).

Change ONLY what is listed below, using the new text word for word. Do not reword, reorder, shorten or restyle anything else: keep the layout, the headings and their numbers, the anchors (#s01 … #s13 on the Privacy Policy), the table in section 03 and every existing link.

PRIVACY POLICY

1. Header: set "Last updated" to the date you publish this change, in the site's format (for example "15 December 2026").

2. Section 02 "What we collect", subsection "Account and profile": after its existing paragraph (the one that begins "Your mobile phone number, which is how you sign in"), add this paragraph:

When you delete your account, we keep a one-way fingerprint of your phone number — a keyed code from which the number cannot be read back — with the date of deletion, whether the account had already received the first-session discount and which promotions it had already used a code from. If the same number signs up again within 12 months, those one-time offers are not given a second time. Nothing else is kept for this.

3. Section 03, the table: right after the row "Security, fraud prevention, abuse investigation and server logs", add one row:

Purpose: Making sure one-time offers (the first-session discount, promo codes) are not claimed again by deleting and re-creating an account
Legal basis: Legitimate interests

4. Section 07 "How long we keep it": add one entry at the end of the list, after "Reviews", in the same style as the others (a bold label, then the text):

Label: Phone fingerprint after deletion
Text: 12 months from the last deletion of an account with that number, then erased. It cannot be turned back into your number.

DELETE YOUR ACCOUNT

5. Header: set "Last updated" to the same date as the Privacy Policy.

6. Section 04 "What is deleted and what is kept", the list "Kept": add one item right after the item that begins "a record that the account was deleted and when":

a one-way fingerprint of your phone number, whether the account had already received the first-session discount and which promotions it had already used a code from — for 12 months, so these one-time offers are not given twice;

Do not change anything else. After publishing, the Privacy Policy must still have sections 01–13 with anchors #s01 … #s13.
```

## После публикации

Манор снимает обе страницы и сверяет: четыре вставки в Privacy и одна в `/delete-account/` стоят дословно, даты
обновлены, остальное не изменилось. Результат — в `AURAT-0244-0NN-privacy-published.md`.

## Вне правки — заметить владельцу

- В «Deleted» на `/delete-account/` остаётся «your profile: name, phone number, …». Это верно: сам номер
  стирается. Отпечаток — не номер, он описан в «Kept».
- §08 «Your rights»: возражение (ст. 21) уже описано общими словами. Отдельной строки про отпечаток не
  добавляем — порядок для такого запроса записан в спеке `006` §11.

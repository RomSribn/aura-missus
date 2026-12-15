# AURAT-0280-002 — Промпт Privacy: измерение рекламы на вебе по региону

Date: 2026-12-15 · Манор `manor-1d`.

Порядок — как в `AURAT-0273-007`:
1. Манор пишет точный промпт.
2. Владелец читает, одобряет и отправляет его в Claude Design.
3. Манор снимает живую страницу и сверяет её с промптом.

- Основа — живая `/privacy/` («Last updated 15 December 2026», sha256 `67a494b410af6a11…`): она совпадает со
  снимком после публикации `AURAT-0273-008`.
- Terms о cookies не говорят ничего, их не правим.

## Промпт — Privacy

```text
Update the Privacy Policy page (https://aura-app.cc/privacy/).

Change ONLY what is listed below, using the new text word for word. Do not reword, reorder, shorten or restyle anything else: keep the layout, the headings and their numbers, the anchors (#s01 … #s13), the table in section 03, the links and the footer.

1. Header: set "Last updated" to the date you publish this change, in the site's format (for example "16 December 2026").

2. Section 02 "What we collect", subsection "Advertising measurement", the paragraph that begins "In the web app, measurement runs only if you accept it in the cookie banner.": replace its beginning
"In the web app, measurement runs only if you accept it in the cookie banner. Then Meta's pixel in your browser,"
with
"In the web app, where we ask first — in Europe, and wherever we cannot tell where you are (see 12) — measurement runs only if you accept it in the cookie banner; elsewhere, it runs from your first visit unless you switch it off in Cookie settings. While it runs, Meta's pixel in your browser,"
Keep the rest of that paragraph as it is.

3. Section 03, the table:
a) In the row "Measuring which of our ads lead to visits, sign-ups and payments in the web app, with Meta's pixel and our server", replace the legal basis with:
"Where we ask first (see 12): your consent, given in the cookie banner (GDPR Art. 6(1)(a)), which you can withdraw at any time in Cookie settings. Elsewhere: legitimate interests — knowing whether our advertising works; you can object at any time by switching ad measurement off in Cookie settings — see 12"
b) In the row "Keeping a record of your cookie choice: which text you saw, what you chose, and when", replace the legal basis with:
"Legal obligation (to be able to show that you consented, GDPR Art. 7(1)); for a choice to switch ad measurement off, legitimate interests — being able to show that we respect it"

4. Section 05 "Who sees your data", the entry "Meta Platforms": replace
"from the web app, only with your consent, the events and details described in sections 02 and 12."
with
"from the web app, the events and details described in sections 02 and 12 — where we ask first (see 12), only with your consent; elsewhere, unless you switch ad measurement off."

5. Section 07 "How long we keep it", the block "Ad measurement in the web app":
a) Replace its first sentence "Your cookie choice is kept in your browser; after 12 months, or sooner if we change the banner's text, we ask again." with:
"Your cookie choice is kept in your browser. Where we ask first (see 12), we ask again after 12 months, or sooner if we change the banner's text; elsewhere, a choice to switch ad measurement off stays until you change it."
b) Replace "If you accept, your browser keeps where your first visit came from" with "While ad measurement is on, your browser keeps where your first visit came from".
c) Replace "all of them are deleted from your browser when you withdraw." with "all of them are deleted from your browser when you switch ad measurement off."
d) Replace "kept with your account until you withdraw or delete your account." with "kept with your account until you switch ad measurement off or delete your account."

6. Section 08 "Your rights": replace the whole paragraph that begins "In the web app you can withdraw your consent to ad measurement at any time" with:
"In the web app you can switch ad measurement off at any time: open Cookie settings — the link at the end of the Home page, in Me → Legal, or at web.aura-app.cc/#cookie-settings — and switch ad measurement off. Where we ask first (see 12), this withdraws your consent; elsewhere, it is how you object to ad measurement. If your browser sends a Global Privacy Control signal, we treat it as switching ad measurement off. Meta's pixel stops at once, its cookies and the record of where your visit came from are deleted from your browser, and if you are signed in, our servers delete where you came from and your browser details. Switching it off does not undo events already sent to Meta; Meta's privacy policy explains how to exercise your rights with Meta directly."

7. Section 12 "This website, the web app and cookies", subsection "Ad measurement (Meta)": replace its first paragraph — "On your first visit, a banner asks whether you allow ad measurement. "Accept" and "Reject" carry equal weight, and until you choose, nothing is stored for it and Meta's pixel is not loaded. If you accept:" — with these two paragraphs:
"We ask first in Europe. We tell where you are from your device's time zone. If it is in Europe or in a part of the European Union outside Europe, or if it does not tell us where you are, a banner on your first visit asks whether you allow ad measurement. "Accept" and "Reject" carry equal weight, and until you choose, nothing is stored for it and Meta's pixel is not loaded. Elsewhere — for example in the United States — ad measurement is on from your first visit, unless your browser sends a Global Privacy Control signal; you can switch it off at any time in Cookie settings."
"While ad measurement is on:"
Keep the list that follows it as it is, except for the change in point 8.

8. Section 12, in that list, the item that begins "Your browser keeps where your first visit came from": replace "and sends it to our server with your choice when you sign in or pay." with "and sends it to our server, with your choice if you made one, when you sign in or pay."

9. Section 12, the last paragraph of "Ad measurement (Meta)", which begins "Your choice is remembered in your browser for 12 months": replace the whole paragraph with:
"Where we ask first, your choice is remembered in your browser for 12 months, and we ask again sooner if we change the banner's text; elsewhere, a choice to switch ad measurement off stays until you change it. If you are signed in, our server also records each choice — which text, what you chose and when — so that we can show that you consented, or that we respect your choice. You can change your mind at any time in Cookie settings: the link at the end of the Home page, in Me → Legal, or at web.aura-app.cc/#cookie-settings. Switching ad measurement off stops the pixel, deletes Meta's cookies and the stored first visit from your browser and, if you are signed in, our servers delete where you came from and your browser details."

Do not change anything else. After publishing, the page must still have sections 01–13 with anchors #s01 … #s13.
```

## Что должно быть правдой в коде к выкатке

Это пункты для спеки слота. Текст правдив, только если веб делает всё это:
- **Регион:** по часовому поясу, правило из `001`. Европа, части ЕС вне Европы и неясный пояс — баннер.
- **Вне Европы:**
  - пиксель работает с первого визита;
  - first touch хранится 90 дней;
  - cookies Meta — 90 дней;
  - GPC работает как выключение.
- **Выключение в «Cookie settings»:**
  - пиксель останавливается;
  - cookies Meta и first touch стираются;
  - вошедший сообщает серверу «rejected», и тот стирает источник и данные браузера — как сейчас.
- **Срок выбора:** вне Европы «выключено» не истекает. В Европе — 12 месяцев или до новой версии текста, как сейчас.
- **Сервер.** Что сервер получает «where you came from» без выбора и шлёт события CAPI, текст говорит заранее, на
  фазу 2. В фазе 1 сервер получает меньше описанного, и это допустимо.

## Сверка после публикации

- Снять `/privacy/` и сравнить с `privacy-after.html` (`AURAT-0273-008`).
- Должно измениться ровно десять мест:
  - дата;
  - абзац §02;
  - две строки таблицы §03;
  - запись Meta в §05;
  - блок §07;
  - абзац §08;
  - первый абзац §12, который станет двумя;
  - пункт списка §12;
  - последний абзац §12.
- Якоря `#s01` … `#s13` на месте; ссылки те же.

# AURAT-0299-004 — Промпт для публикации: Privacy A + B, Terms T1 + T2

Дата: 2026-12-18. Пишет манор `manor-1d` по словам владельца «выдай мне промпт для claude design, выкатим юр тексты»
(после проверки ночного ассистента на dev, `AURAT-0300-008`).

На 2026-12-18 ~16:50Z на живых страницах ни A, ни T1 нет: Privacy «Last updated 17 December 2026» (только перевод),
Terms «15 December 2026». Решение E1 (`003`) — публиковать A и T1 сразу — ещё не выполнено. Владелец публикует
одним заходом этапы 1 и 2.

## Что в промпте

- A и T1 — из `002` дословно, кроме мест ниже.
- B и T2 — из черновиков `002`, сверены с кодом `0300` на develop (`a82cded`).
- Все 23 фразы, которые промпт заменяет или ищет, есть на живых страницах дословно (рендер headless Chrome,
  ~16:50Z); кавычки и апострофы на страницах прямые, как в промпте.
- Согласие на чат v2 (E2) не входит — не решено, клиенты показывают v1.

## Отличия от черновиков `002` и почему

- **Ассистент не зависит от «Translate my chat».** Подсказчик работает только при `translationActive`
  (`assistant.service.ts`), а ночной код его не проверяет; ответ ассистента переводится на язык чата и при
  выключенном переводе (`assistantTranslationLanguage`: `translationActive` или `assistantEnabled`). Поэтому:
  - A 3(a): «nothing from your chat is ever sent to Anthropic» → «… for translation or reply suggestions»;
  - A 3(c): «not sent to Anthropic at all» → «for translation or suggestions», «advisors' replies reach you in
    English», + «Aura's AI assistant has its own switch»;
  - A 4(b), 5, 6(b): Anthropic получает и ответы ассистента — «only after you choose to use it»;
  - B 04: + «It is a separate choice from "Translate my chat" … even if translation is off».
- **Что уходит в модель ночью** — то же, что у подсказчика, плюс свои прошлые ответы и время возвращения
  (`night-request.ts`: «What goes out is what the draft sends (Privacy A) plus the assistant's own earlier
  replies»; блок `Advisors back`). Отсюда в A 4(b) «To suggest a reply, or to answer you as Aura's AI assistant» и
  «whether our team is online and when it is back».
- **Заметка `🤖 Night`** (что хотел человек, настроение, тема) — сотрудникам. B 04: «a short note from the
  assistant, only for our team, on what you asked and the mood of the conversation»; A 4(a): «its replies and its
  notes for them».
- **Записи перерывов** (`assistant_nights`: число ответов, карточка брони, флаги, без текста) — 90 дней
  (`night-reporting.deleteExpired`, `ASSISTANT_DRAFT_RETENTION_DAYS`), удаляются вместе с разговором (FK
  `ON DELETE CASCADE`). B 07 — отдельная запись «Aura's AI assistant».
- A 3(b): «every reply you receive» → «every reply you receive from an advisor» — ассистент тоже отвечает.
- A 3(f): + «While you use Aura's AI assistant, it is also read by the assistant.»
- B 08 — отдельным пунктом списка и отдельной фразой, а не дописью в чужое предложение.
- T1 2: + «or to answer you as Aura's AI assistant». T2 08 — пункт перед последним, с «;».

## Дальше

- Владелец публикует промпт через Claude Design. Манор сверяет живые страницы с промптом и записывает дату
  публикации отдельным шагом (`005`).
- От даты публикации — 7 дней до подсказчика на проде (E1). Ночной режим включает и подсказчика (`ASSISTANT_MODE`:
  подсказчик выключен только при `off`), поэтому ночь на проде — не раньше той же даты, если не заведена задача
  «ночь без подсказчика».

## Промпт (английский — дословно, как отдан владельцу)

Файл передан владельцу в буфере обмена; текст ниже — тот же.

````
Update two pages of the Aura website: the Privacy Policy (aura-app.cc/privacy/) and the Terms of Service (aura-app.cc/terms/). Change only what is listed below and keep everything else word for word — headings, numbering, styling and links. Text after ">" is the exact English to use. Set "Last updated" on both pages to 18 December 2026.

Before publishing, check that every sentence this prompt tells you to replace or to find is on the page exactly. If one is not, stop and tell me which one, instead of rewriting around it.

# PART 1 — PRIVACY POLICY (aura-app.cc/privacy/)

## 1. Section 02 · What we collect → "What you share in Aura"

Directly after the paragraph that begins "Your chat language: the language your app is set to when you send a message." add these two paragraphs:

> While "Translate my chat" is on, also the replies an AI suggests to our advisor team for your messages (see 04). They are notes in your conversation that only our team sees.

> If you use Aura's AI assistant: its replies to you, and a record of your choice to use it — which text you saw, in which language and when.

## 2. Section 03 · Why we use it → table

Directly after the row "Machine translation of your chat, while "Translate my chat" is on | …", add these rows (first column | second column):

| Suggesting replies to our advisor team with AI, while "Translate my chat" is on — a member of our team reads every suggestion and decides what to send you | Performance of a contract; for sensitive details in your chat, your explicit consent (GDPR Art. 9(2)(a)) — see 04 |
| Flagging a message that needs a member of our team quickly, such as a complaint or signs that someone may be at risk | Performance of a contract; for sensitive details in your chat, your explicit consent (GDPR Art. 9(2)(a)) — see 04 |
| Keeping a record of whether each suggestion was used — as it was, edited or not at all — without its text | Legitimate interests — knowing whether the suggestions help our team |
| Answers from Aura's AI assistant while our advisors are away, if you choose to use it | Your explicit consent (GDPR Art. 6(1)(a) and 9(2)(a)), which you can withdraw at any time in your profile — see 04 |
| Keeping a record of your choice to use the AI assistant | Legal obligation (GDPR Art. 7(1)) |

## 3. Section 04 · Readings are not health data

(a) In the paragraph that begins "The app asks for this consent before your first message", replace the last two sentences

> If we change the text, we ask again, and your chat is not translated until you agree to the new version. Without this consent, nothing from your chat is ever sent for translation.

with

> If we change the text, we ask again; until you agree to the new version, your chat is not translated and our team gets no reply suggestions. Without this consent, nothing from your chat is ever sent to Anthropic for translation or reply suggestions.

(b) Directly after the paragraph that begins "Our advisor team writes in English, and the same consent covers machine translation of your chat." add the paragraph:

> The same consent, and the same switch, cover help with replies. While "Translate my chat" is on, whatever language your app is set to, Anthropic's AI also reads your recent messages and suggests a reply to our advisor team. The suggestion is a note in your conversation that only our team sees. A member of our team reads it and decides what to send, so every reply you receive from an advisor is written and sent by a person. The AI gives no readings and makes no decisions about you. It may also flag a message for our team's quick attention, such as a complaint or signs that someone may be at risk.

(c) Replace the paragraph that begins "If your app is set to another language, translation turns on when you tick the box." with

> When you tick the box, "Translate my chat" turns on. If your app is set to another language, your chat is translated from then on, and whatever the language, our advisor team may get reply suggestions. You can turn it off at any time under Profile → "Translate my chat". From then on, new messages are not sent to Anthropic for translation or suggestions: your messages reach the advisor team as you wrote them, advisors' replies reach you in English, and our team gets no suggestions. Translations made earlier are not erased. They stay with their messages, and you still see them (see 07). You can turn the switch back on later without ticking the box again. Aura's AI assistant has its own switch (see below).

(d) In the paragraph that begins "Turning translation off is how you withdraw your consent to translation.", replace its first sentence with

> Turning "Translate my chat" off is how you withdraw your consent to translation and to reply suggestions.

(e) Directly after that paragraph, add the paragraph:

> When no advisor is online, you can choose to talk to Aura's AI assistant for now. It is an AI, not an advisor or a person, and every message it writes is marked as coming from the AI assistant. It gives no readings and no advice: it answers questions about Aura, helps you put your question into words for an advisor and can offer you a session with an advisor when they are back. It reads what you write to it, including any sensitive details you choose to share, and the conversation it has with you is kept with your other messages. It starts only after you tap "Ask Aura's AI assistant", and you can turn it off at any time in your profile. It is a separate choice from "Translate my chat": while the assistant is on, its replies reach you in your app's language, machine-translated, even if translation is off. If you mention harming yourself, it gives you crisis lines, such as 988 in the United States, and tells our team at once. When an advisor is back, they see what you and the assistant wrote, with a short note from the assistant, only for our team, on what you asked and the mood of the conversation, and carry on from there.

(f) In the last paragraph of the section, replace

> Whatever you write is read by our advisor team and, while translation is on, sent for translation.

with

> Whatever you write is read by our advisor team and, while "Translate my chat" is on, sent to Anthropic for translation and reply suggestions. While you use Aura's AI assistant, it is also read by the assistant.

## 4. Section 05 · Who sees your data

(a) In the paragraph that begins "Our advisor team sees your conversations with advisors", directly after the sentence ending "sometimes the English is added as a separate note in the conversation." add

> While "Translate my chat" is on, they also see the replies an AI suggests for your messages (see 04). If you use Aura's AI assistant, they see its replies and its notes for them.

(b) Replace the provider item that begins "Anthropic (USA) — machine translation of the chat" with

> Anthropic (USA) — machine translation of the chat, and replies suggested to our advisor team, only while "Translate my chat" is on; and the replies of Aura's AI assistant, only after you choose to use it (see 04). For each message it translates, it receives the text of that message (for a file, only its caption); up to four earlier messages from the same chat as context, each cut to 500 characters; whether each was written by you or by the advisor; the language to translate into. To suggest a reply, or to answer you as Aura's AI assistant, it receives up to 20 recent messages of the conversation as they were written, with a file shown only as "photo" or "file"; the first word of the name you chose; the advisor's name and description; your chat language and local time; and facts from our system, such as whether our team is online and when it is back, our prices and the state of your session or free trial. Email addresses, phone numbers and links in the messages are hidden before they are sent. It does not receive your files. No phone number, email address, profile photo, or account or conversation identifier is attached, but it does receive whatever you write in those messages yourself. It acts as our processor under its data processing terms and does not use this data to train its models.

## 5. Section 06 · Transfers outside the EEA

Replace

> While translation is on, it processes the chat texts described in 05 outside the EEA.

with

> While "Translate my chat" is on, and while you use Aura's AI assistant, it processes the chat texts described in 05 outside the EEA.

## 6. Section 07 · How long we keep it

(a) Directly after the entry "Chat translations", add these two entries:

> **AI reply suggestions**
> Kept as notes in your conversation in our customer-conversation tool, and erased with the conversation, including when you delete your account. A record of whether each suggestion was used, without its text, is kept for 90 days, or until you delete your account if that is sooner. To compare a suggestion with the reply that was sent, our servers keep a coded fingerprint of the suggestion, not its text, for up to 24 hours.

> **Aura's AI assistant**
> Its messages, and its notes for our team, are kept with your conversation and erased with it, including when you delete your account. A record of each time it answered for our team — how many replies it wrote, whether it offered a session and whether it alerted our team, without any text — is kept for 90 days, or until you delete your account if that is sooner. The record of your choice to use it is kept while your account exists, like your chat consent.

(b) Rename the entry "At our translation provider" to "At Anthropic" and replace its first sentence with

> Anthropic deletes the texts it receives from us — for translation, for reply suggestions and for Aura's AI assistant — and what it returns, within 30 days.

## 7. Section 08 · Your rights

(a) Replace

> turning off "Translate my chat" withdraws it for translation, for everything sent after that;

with

> turning off "Translate my chat" withdraws it for translation and reply suggestions, for everything sent after that;

and directly after that list item add the item:

> turning off Aura's AI assistant withdraws your consent to it, for everything sent after that;

(b) Replace

> You can turn chat translation on or off under Profile → "Translate my chat"

with

> You can turn chat translation and reply suggestions on or off under Profile → "Translate my chat"

and directly after the sentence that contains it, add:

> You can turn Aura's AI assistant off at any time under Profile.

## 8. Section 09 · Security

Replace

> Chat texts we send to our translation provider are also encrypted in transit and carry no account identifiers.

with

> Chat texts we send to Anthropic are also encrypted in transit and carry no account identifiers.

# PART 2 — TERMS OF SERVICE (aura-app.cc/terms/)

## 1. Section 03 · Entertainment, not advice

At the end of the second paragraph, add the sentence:

> If you mention harming yourself to Aura's AI assistant, it gives you crisis lines, such as 988 in the United States, and tells our team at once.

## 2. Section 05 · Advisors

(a) Replace

> the messages you receive from an advisor are written by members of our advisor team, and more than one team member may answer under the same advisor.

with

> the messages you receive from an advisor are written and sent by members of our advisor team, and more than one team member may answer under the same advisor. While "Translate my chat" is on, an AI may suggest replies to the team; a team member reads every suggestion and decides what to send (see the Privacy Policy).

(b) At the end of the section, add the paragraph:

> When no advisor is online, you can choose to talk to Aura's AI assistant. It is an AI, not an advisor. It does not give readings, and nothing it says is a reading or advice of any kind (see 03). It can answer questions about Aura, help you put your question into words and offer you a session with an advisor. You can turn it off in your profile.

## 3. Section 08 · House rules

In the list after "You agree not to:", directly before the last item (the one that begins "interfere with the service"), add the item:

> try to make Aura's AI assistant act against its rules or reveal them;

## 4. Section 09 · Your content

Replace

> to store, transmit and display that content to you and to our advisor team, and to keep it available in your conversation history.

with

> to store, transmit and display that content to you and to our advisor team, to process it with the service providers named in our Privacy Policy — for example to translate it, to suggest replies to our advisor team or to answer you as Aura's AI assistant — and to keep it available in your conversation history.
````

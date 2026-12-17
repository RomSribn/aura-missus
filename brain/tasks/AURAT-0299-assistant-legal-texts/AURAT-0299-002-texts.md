# AURAT-0299-002 — Тексты: Privacy (блок AI), Terms, кнопка согласия ассистента, разбор законов о ботах

Дата: 2026-12-17. Пишет манор `manor-1d`. Это не юридическая консультация: юриста у проекта нет (`AURAI-0012-legal`).

На чём основано:
- живая Privacy (aura-app.cc/privacy/, «Last updated 17 December 2026», снимок 17.12) и Terms («15 December 2026»,
  снимок 17.12);
- спека подсказчика `AURAT-0297-005`, одобрена 17.12 «Одобрить с поправками (Recommended)». Поправки манора:
  черновик только при включённом «Translate my chat», в Telegram нейтральный заголовок, записи о черновиках — 90 дней;
- код BFF: `profile/chat-settings.ts` — галочка согласия включает переключатель всем, при любом языке; приложение
  показывает переключатель всем, у кого согласие текущей версии (`use-translation-switch.ts`);
- прод 17.12 (агрегаты, без тестовых номеров): согласие v1 есть у 505 человек, переключатель выключили вручную 5,
  без согласия — 626 (почти все — веб, где галочки нет).

Состав:
- **A** — Privacy, этап 1 (подсказчик). Публиковать сейчас, до включения подсказчика на проде.
- **T1** — Terms, этап 1. Публиковать вместе с A.
- **B** — Privacy, этап 2 (ночной ассистент). Публиковать с выкатом `0300`–`0302`.
- **C** — кнопка согласия ассистента. **T2** — Terms, этап 2.
- **D** — разбор законов.
- **E** — решения владельцу.

## Главное решение текста: подсказки идут по тому же переключателю, что и перевод

Privacy обещает: Anthropic получает чат «only while "Translate my chat" is on», а без согласия «nothing from your chat
is ever sent for translation». Чтобы обещание осталось правдой, подсказчик работает только при включённом
переключателе (`translationActive`). Так:
- подсказки получают только те, кто уже согласился, что чат обрабатывает внешний сервис;
- выключить их можно тем же переключателем в профиле — 5 человек, кто его выключил, ассистента не увидят;
- в Privacy не появляется новый получатель: Anthropic уже назван, меняется только «для чего» и «что получает».

Остаток риска: текст согласия v1 называет «machine-translated», но не подсказки. Закрывается новой версией текста
на этапе 2 (E, решение 2).

## A. Privacy, этап 1 — промпт для Claude Design (английский текст — дословно)

Update the Aura Privacy Policy (aura-app.cc/privacy/). Change only what is listed below; keep everything else
word for word. Set "Last updated" to the publication date.

**1. Section 02 · What we collect → "What you share in Aura".**

Directly after the paragraph that begins "Your chat language: the language your app is set to when you send a
message." add the paragraph:

> While "Translate my chat" is on, also the replies an AI suggests to our advisor team for your messages (see 04).
> They are notes in your conversation that only our team sees.

**2. Section 03 · Why we use it → table.**

Directly after the row "Machine translation of your chat, while "Translate my chat" is on | …", add the rows:

| Suggesting replies to our advisor team with AI, while "Translate my chat" is on — a member of our team reads every suggestion and decides what to send you | Performance of a contract; for sensitive details in your chat, your explicit consent (GDPR Art. 9(2)(a)) — see 04 |
| Flagging a message that needs a member of our team quickly, such as a complaint or signs that someone may be at risk | Performance of a contract; for sensitive details in your chat, your explicit consent (GDPR Art. 9(2)(a)) — see 04 |
| Keeping a record of whether each suggestion was used — as it was, edited or not at all — without its text | Legitimate interests — knowing whether the suggestions help our team |

**3. Section 04 · Readings are not health data.**

(a) In the paragraph that begins "The app asks for this consent before your first message", replace the last two
sentences

> If we change the text, we ask again, and your chat is not translated until you agree to the new version. Without
> this consent, nothing from your chat is ever sent for translation.

with

> If we change the text, we ask again; until you agree to the new version, your chat is not translated and our
> team gets no reply suggestions. Without this consent, nothing from your chat is ever sent to Anthropic.

(b) Directly after the paragraph that begins "Our advisor team writes in English, and the same consent covers
machine translation of your chat." add the paragraph:

> The same consent, and the same switch, cover help with replies. While "Translate my chat" is on, whatever language
> your app is set to, Anthropic's AI also reads your recent messages and suggests a reply to our advisor team. The
> suggestion is a note in your conversation that only our team sees. A member of our team reads it and decides what
> to send, so every reply you receive is written and sent by a person. The AI gives no readings and makes no
> decisions about you. It may also flag a message for our team's quick attention, such as a complaint or signs that
> someone may be at risk.

(c) Replace the paragraph that begins "If your app is set to another language, translation turns on when you tick
the box." with

> When you tick the box, "Translate my chat" turns on. If your app is set to another language, your chat is
> translated from then on, and whatever the language, our advisor team may get reply suggestions. You can turn it off
> at any time under Profile → "Translate my chat". From then on, new messages are not sent to Anthropic at all: your
> messages reach the advisor team as you wrote them, replies reach you in English, and our team gets no suggestions.
> Translations made earlier are not erased. They stay with their messages, and you still see them (see 07). You can
> turn the switch back on later without ticking the box again.

(d) In the paragraph that begins "Turning translation off is how you withdraw your consent to translation.",
replace its first sentence with

> Turning "Translate my chat" off is how you withdraw your consent to translation and to reply suggestions.

(e) In the last paragraph of the section, replace

> Whatever you write is read by our advisor team and, while translation is on, sent for translation.

with

> Whatever you write is read by our advisor team and, while "Translate my chat" is on, sent to Anthropic for
> translation and reply suggestions.

**4. Section 05 · Who sees your data.**

(a) In the paragraph that begins "Our advisor team sees your conversations with advisors", directly after the
sentence ending "sometimes the English is added as a separate note in the conversation." add

> While "Translate my chat" is on, they also see the replies an AI suggests for your messages (see 04).

(b) Replace the provider item that begins "Anthropic (USA) — machine translation of the chat" with

> Anthropic (USA) — machine translation of the chat, and replies suggested to our advisor team, only while
> "Translate my chat" is on (see 04). For each message it translates, it receives the text of that message (for a
> file, only its caption); up to four earlier messages from the same chat as context, each cut to 500 characters;
> whether each was written by you or by the advisor; the language to translate into. To suggest a reply, it receives
> up to 20 recent messages of the conversation as they were written, with a file shown only as "photo" or "file";
> the first word of the name you chose; the advisor's name and description; your chat language and local time; and
> facts from our system, such as whether our team is online, our prices and the state of your session or free trial.
> Email addresses, phone numbers and links in the messages are hidden before they are sent. It does not receive your
> files. No phone number, email address, profile photo, or account or conversation identifier is attached, but it
> does receive whatever you write in those messages yourself. It acts as our processor under its data processing
> terms and does not use this data to train its models.

**5. Section 06 · Transfers outside the EEA.** Replace

> While translation is on, it processes the chat texts described in 05 outside the EEA.

with

> While "Translate my chat" is on, it processes the chat texts described in 05 outside the EEA.

**6. Section 07 · How long we keep it.**

(a) Directly after the entry "Chat translations", add the entry

> **AI reply suggestions**
> Kept as notes in your conversation in our customer-conversation tool, and erased with the conversation, including
> when you delete your account. A record of whether each suggestion was used, without its text, is kept for 90 days,
> or until you delete your account if that is sooner. To compare a suggestion with the reply that was sent, our
> servers keep a coded fingerprint of the suggestion, not its text, for up to 24 hours.

(b) Rename the entry "At our translation provider" to "At Anthropic" and replace its first sentence with

> Anthropic deletes the texts it receives from us — for translation and for reply suggestions — and what it returns,
> within 30 days.

**7. Section 08 · Your rights.**

(a) Replace

> turning off "Translate my chat" withdraws it for translation, for everything sent after that;

with

> turning off "Translate my chat" withdraws it for translation and reply suggestions, for everything sent after that;

(b) Replace

> You can turn chat translation on or off under Profile → "Translate my chat"

with

> You can turn chat translation and reply suggestions on or off under Profile → "Translate my chat"

**8. Section 09 · Security.** Replace

> Chat texts we send to our translation provider are also encrypted in transit and carry no account identifiers.

with

> Chat texts we send to Anthropic are also encrypted in transit and carry no account identifiers.

### Сверка A с кодом перед публикацией

Каждое «что получает» — из спеки `0297-005` §5 с поправками. Если код разойдётся, слот `0297` скажет манору, и
текст правится до публикации:
- «up to 20 recent messages», «photo» / «file», первое слово имени, маскировка почт, телефонов и ссылок;
- персона — имя и описание (`bio`, слоган, специализации);
- 90 дней и удаление вместе с аккаунтом — `assistant_drafts`;
- отпечаток 24 ч — Redis.

Сигналы в чат сотрудников (Telegram) без вида и без текста в Privacy не попадают: там нет данных человека — как у
уведомлений о сессиях (`staff-chat.channel.ts`).

## T1. Terms, этап 1 — промпт для Claude Design (английский текст — дословно)

Update the Aura Terms of Service (aura-app.cc/terms/). Change only what is listed below; keep everything else word
for word. Set "Last updated" to the publication date.

**1. Section 05 · Advisors.** Replace

> the messages you receive from an advisor are written by members of our advisor team, and more than one team member
> may answer under the same advisor.

with

> the messages you receive from an advisor are written and sent by members of our advisor team, and more than one
> team member may answer under the same advisor. While "Translate my chat" is on, an AI may suggest replies to the
> team; a team member reads every suggestion and decides what to send (see the Privacy Policy).

**2. Section 09 · Your content.** Replace

> to store, transmit and display that content to you and to our advisor team, and to keep it available in your
> conversation history.

with

> to store, transmit and display that content to you and to our advisor team, to process it with the service
> providers named in our Privacy Policy — for example to translate it or to suggest replies to our advisor team — and
> to keep it available in your conversation history.

## B. Privacy, этап 2 (ночной ассистент) — черновик к выкату `0300`–`0302`

Сверить с одобренными спеками `0300`–`0302` перед публикацией. Новое по сравнению с A: ассистент отвечает человеку
сам, по отдельному явному согласию (кнопка C).

- **02 → What you share in Aura**, добавить: «If you use Aura's AI assistant: its replies to you, and a record of
  your choice to use it — which text you saw, in which language and when.»
- **03**, добавить строки:
  - «Answers from Aura's AI assistant while our advisors are away, if you choose to use it | Your explicit consent
    (GDPR Art. 6(1)(a) and 9(2)(a)), which you can withdraw at any time in your profile»;
  - «Keeping a record of your choice to use the AI assistant | Legal obligation (GDPR Art. 7(1))».
- **04**, новый абзац:

  > When no advisor is online, you can choose to talk to Aura's AI assistant for now. It is an AI, not an advisor or
  > a person, and every message it writes is marked as coming from the AI assistant. It gives no readings and no
  > advice: it answers questions about Aura, helps you put your question into words for an advisor and can offer you
  > a session with an advisor when they are back. It reads what you write to it, including any sensitive details you
  > choose to share, and the conversation it has with you is kept with your other messages. It starts only after you
  > tap "Ask Aura's AI assistant", and you can turn it off at any time in your profile. If you mention harming
  > yourself, it gives you crisis lines, such as 988 in the United States, and tells our team at once. When an
  > advisor is back, they see what you and the assistant wrote and carry on from there.

- **05 → Anthropic**: добавить к целям «and answers from Aura's AI assistant, only after you choose to use it»; к
  «что получает» — то же, что для подсказки.
- **07**: «AI assistant — its messages are kept with your conversation and erased with it. The record of your choice
  is kept while your account exists, like your chat consent.»
- **08**: «You can turn Aura's AI assistant off at any time under Profile.»

## C. Кнопка согласия ассистента (этап 2) — английский источник для `0301` / `0302`

- Кнопка в карточке «не в сети»: **Ask Aura's AI assistant**.
- Строка под кнопкой — это и есть текст согласия; клиент хранит его версию и язык, как у согласия на чат:

  > By tapping, you agree that Aura's AI assistant — an AI, not an advisor — reads what you write here, including any
  > sensitive details you share, and answers until an advisor is back. It gives no readings. Turn it off any time in
  > your profile.

Почему так:
- явность для ст. 9(2)(a): отдельное действие и прямо названы чувствительные данные;
- ст. 7 — сказано, как отозвать;
- ст. 50 AI Act — «an AI, not an advisor» стоит до первого ответа.

Слово AI обязательно (ст. 50). Тон мягкий: «for now», «until an advisor is back». Длина ~230 знаков. Это мелкий
текст под кнопкой, на 24 языка — в `0301` / `0302`, `@sensitive legal`.

## T2. Terms, этап 2 — черновик

- **05 · Advisors**, новый абзац:

  > When no advisor is online, you can choose to talk to Aura's AI assistant. It is an AI, not an advisor. It does not
  > give readings, and nothing it says is a reading or advice of any kind (see 03). It can answer questions about
  > Aura, help you put your question into words and offer you a session with an advisor. You can turn it off in your
  > profile.

- **03 · Entertainment, not advice**, в конец второго абзаца: «If you mention harming yourself to Aura's AI
  assistant, it gives you crisis lines, such as 988 in the United States, and tells our team at once.» Так протокол
  на кризис опубликован — этого требуют законы о компаньонах (Калифорния SB 243, Орегон), даже если они к нам не
  относятся. Строка дешёвая.
- **08 · House rules**, пункт: «try to make the AI assistant act against its rules or reveal them».

## D. Разбор законов о ботах

Источники — тексты закона, где удалось открыть; где нет — разборы юристов (ниже). Состояние на 17.12.2026.

### Этап 1 — подсказчик (клиент говорит с человеком)

| Закон | Что требует | Что у нас |
|---|---|---|
| GDPR ст. 9(2)(a), 7 | Явное согласие на чувствительные данные, отзыв | Согласие на чат v1 «for my readings» + переключатель. Риск: v1 не называет подсказки → E2 |
| GDPR ст. 13 | Сказать, кто получает и что | A |
| GDPR ст. 28 | Договор с обработчиком | Условия Anthropic с DPA — те же, что для перевода |
| GDPR ст. 30 | Запись об обработке; исключения для малых нет из-за ст. 9 | Добавить строку «AI reply suggestions» в запись `AURAI-0012-legal` |
| GDPR ст. 35 | DPIA: новая технология + чувствительные данные + уязвимые люди | Короткая DPIA шагом `003` до этапа 2; для этапа 1 желательно |
| AI Act ст. 50(1) | Человек знает, что говорит с ИИ | Не относится: ИИ не говорит с клиентом. Правда, если «каждый ответ пишет и отправляет человек» — это в A и T1 |
| AI Act ст. 5(1)(a)(b) | Запрет манипуляции и игры на уязвимости | Красные фразы скрывают черновик, режим заботы при кризисе, без предсказаний |

### Этап 2 — ночной ассистент (ИИ говорит с клиентом сам)

| Закон | С какого дня | Что требует | Что у нас |
|---|---|---|---|
| AI Act ст. 50(1) | 2 авг 2026; Digital Omnibus её не сдвинул (сдвинуты только высокий риск и пометка контента 50(2)) | Сказать, что это ИИ, не позже первого ответа | Подпись «AI-ассистент Aura» на каждом пузыре + первая фраза + строка C до нажатия |
| AI Act ст. 5 | 2 фев 2025, штрафы с 2 авг 2025 | Без манипуляции и игры на уязвимости | Список «никогда» (`AURAF-0026`), правила `0298`, 50 ситуаций |
| GDPR ст. 9(2)(a), 7 | — | Отдельное явное согласие, отзыв | Кнопка C, переключатель в профиле, запись версии |
| Директива о недобросовестных практиках (UCPD) | действует | Запрещены ложная срочность (прил. I, п. 7) и давление на беду человека (ст. 9(c)) | В «никогда» ассистента. Касается и живого чата — это уже не про бота |
| Калифорния B&P §17941 (боты в продажах) | действует | Раскрыть бота, если он склоняет к покупке | Подпись и первая фраза |
| Мэн LD 1727 | 24 сен 2025 | Раскрытие в торговле, если человек может принять бота за живого | То же |
| Юта (AI Policy Act; HB 452 — только боты психологической помощи) | действует | Честно ответить «да, я ИИ», если спросили | Правило: на «ты ИИ?» — прямо «да» |
| Теннесси SB 1580 | 1 июл 2026 | ИИ не выдаёт себя за специалиста по психическому здоровью | «Никогда»: без медицины и психологии |
| Нью-Йорк GBL ст. 47 (AI companion) | 5 ноя 2025 | Протокол на кризис (988), «вы говорите не с человеком» в начале и каждые 3 ч; штрафы через AG | Подпись на каждом пузыре, протокол есть |
| Калифорния SB 243 | 1 янв 2026 | Для компаньонов: раскрытие, опубликованный протокол на кризис, отчёты с июля 2027; иск до $1000 за нарушение | T2 публикует протокол |
| Орегон SB 1546, Вашингтон HB 2225 | 1 янв 2027 | То же для компаньонов; иск | То же |
| Калифорния SB 1119; Айдахо, Небраска (1 июл 2027) | — | В основном о несовершеннолетних | Только 18+; признаки несовершеннолетнего — вежливо закончить и сигнал |

**Компаньон или бот поддержки.** Законы о компаньонах исключают ботов только для обслуживания клиентов. Нью-Йорк
(§ 1700(4)(c)(i)) — «solely for customer service or to strictly provide users with information about available
commercial services». Вашингтон — боты, которые «не поддерживают отношения и не вызывают эмоций».

В Нью-Йорке компаньон — это все три признака сразу (§ 1700(4)(a)):
1. помнит прошлые разговоры;
2. сам задаёт вопросы о чувствах, сверх ответа на сказанное;
3. ведёт разговор о личном.

Первый и третий у ночного ассистента есть почти неизбежно: он читает историю, люди пишут о любви. Значит, держим
**второй признак выключенным**. Правило для `0298` (rules, раздел ассистента):
- одно тёплое признание того, что человек сказал, — да;
- вопросы — только о вопросе к советнику и о записи («What would you most like the advisor to look at?»);
- вопросов о чувствах по своей инициативе нет («How does that make you feel?», «Are you lonely?»);
- отношений не строит («I'm always here for you» — нет);
- лимит 8 сообщений за ночь — уже в `0300`.

У подсказчика этого ограничения нет: текст отправляет человек.

**США: законы штатов множатся** — по счёту Bloomberg Law, 15 штатов, из них 10 законов подписаны в 2026. Перед
запуском ночного режима (`0300` на проде) — свежая сверка этой таблицы: Колорадо HB26-1263, Гавайи SB 3001,
Коннектикут SB 5, Род-Айленд SB 2195, Джорджия SB 540, Айова SF 2417, Нью-Гэмпшир HB 143, Нью-Йорк S 9008C названы
юристами, но не разобраны.

## E. Решения владельцу (рекомендации — первыми)

1. **Когда публиковать A и T1.** Рекомендация: сразу, как одобришь. Подсказчик на проде включаем не раньше 7 дней
   после публикации, отдельного пуша или письма не шлём. Privacy §13 обещает «For material changes we will make
   reasonable efforts to tell you in advance, for example in the app». Обработка не новая: тот же получатель, та же
   цель, тот же выключатель. Но шире — неделя форы и новая дата на странице и есть «reasonable efforts». Строже —
   служебный пуш всем через уведомления команды (`AURAT-0243`), но он пугает словом AI.
2. **Согласие на чат v2 — на этапе 2** (`0301` / `0302`, заодно галочка на вебе). Новая версия текста называет
   подсказки, без слова AI (JSDoc строки: «No "AI" and no provider's name»):

   > I agree that Aura may use sensitive details I choose to share in chat, like health, love life or beliefs, for my
   > readings, and that an external service machine-translates my chat and suggests replies to the advisor team. I
   > can turn this off or withdraw this consent at any time in my profile.

   Цена: при v2 у всех снова карточка согласия, до неё нет перевода и подсказок.
3. **Подпись переключателя** «Advisors’ replies in your language, machine-translated» — подсказки не упоминает.
   Рекомендация: не трогать до v2, тогда же — «Translation and reply help».

## Источники

- Privacy, снимок 17.12 (DOM); Terms, снимок 17.12 (DOM).
- Нью-Йорк GBL §§ 1700–1702: https://www.nysenate.gov/legislation/laws/GBS/1700 (определение, исключения, протокол,
  уведомление каждые 3 ч).
- Калифорния SB 243 (официальный текст недоступен автоматически, 403): Skadden
  https://skadden.com/insights/publications/2025/10/new-california-companion-chatbot-law, FPF
  https://fpf.org/blog/understanding-the-new-wave-of-chatbot-legislation-california-sb-243-and-beyond/.
- Законы штатов 2026: Orrick
  https://www.orrick.com/en/Insights/2026/04/2026-State-Chatbot-Laws-Key-Provisions-and-Regulatory-Trends, Fenwick
  https://www.fenwick.com/insights/publications/chatbot-compliance-wave-californias-new-law-not-only-one-watch, Mayer
  Brown https://www.mayerbrown.com/en/insights/publications/2026/04/oregon-and-washington-join-california-in-enacting-companion-chatbot-laws,
  Bloomberg Law https://news.bloomberglaw.com/daily-labor-report/ai-chatbot-laws-are-emerging-as-a-hot-ticket-item-for-states.
- AI Act ст. 50 и Digital Omnibus: Goodwin
  https://www.goodwinlaw.com/en/insights/publications/2026/08/alerts-technology-dpc-eu-ai-act-transparency-obligations-now-in-force,
  CMS https://cms.law/en/esp/legal-updates/eu-ai-act-developments-key-political-agreement-on-the-digital-omnibus-on-ai-implementation-timeline-and-transparency-consultation.
- `AURAI-0012-legal.md`, `AURAT-0202-005-published.md`, `AURAT-0289-007` (формат промпта), `AURAF-0026`.

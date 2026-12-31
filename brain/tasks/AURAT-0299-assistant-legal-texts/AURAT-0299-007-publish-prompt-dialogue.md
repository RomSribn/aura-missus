# AURAT-0299-007 — Промпт для публикации: бот, который поддерживает разговор (AURAT-0331)

Дата: 2026-12-31. Пишет манор. Публикует владелец через Claude Design, до включения нового бота на проде.

## Зачем

`AURAT-0331` меняет поведение ночного ассистента: он говорит в общем о картах, знаках и отношениях, получает цену со
скидкой этого человека, в опасной ситуации отвечает и после лимита сообщений. Живые тексты (Privacy от 26 декабря, Terms
от 18 декабря) описывают прежнего.

## Что меняется

| Где | Было | Стало |
|---|---|---|
| Privacy 04 | «no readings and no advice: it answers questions about Aura» | Нет гаданий и нет медицинских, психологических, юридических и денежных советов; говорит в общем о таро, астрологии и отношениях |
| Privacy 04 | «If you mention harming yourself» | + «or being in danger»; остальное откладывается; ссылка на Terms 03 |
| Privacy 05, Anthropic | «our prices» | + «any discount you have» |
| Terms 03 | Одна фраза о телефонах помощи | Порядок целиком: что бот делает, какие номера даёт, сколько раз давал с запуска |
| Terms 05 | «answer questions about Aura» | + разговор в общем о таро, астрологии и отношениях |

Не меняется: «It does not give readings, and nothing it says is a reading or advice of any kind» (Terms 05), согласие
`assistant-v1` — оно этот разговор уже покрывает, срок хранения, «up to 20 recent messages».

## Число в Terms 03

Это число отправленных сообщений с телефонами помощи, а не людей: 4 с 18 по 31 декабря 2026, 15:30 по Мадриду
(`assistant_drafts`, вид `NIGHT`, `WITHHELD` / `crisis`), двум людям, обе тревоги ложные. Утром 31-го было 2, владелец
получил файл второй раз, уже с числом 4. Манор пересчитает его 1 января: если за ночь станет больше, пришлёт правку одной фразы.
Дальше — раз в год, за прошлый год. Основание — закон штата Вашингтон HB 2225, действует с 1 января 2027 (чтение манора,
не совет юриста).

## Проверка

Все пять фраз, которые промпт заменяет, стоят на живых страницах дословно и по одному разу (31.12, 10:56 по Мадриду).
Новых фраз там ещё нет.

## Промпт (английский — дословно, как отдан владельцу)

````
Update two pages of the Aura website: the Privacy Policy (aura-app.cc/privacy/) and the Terms of Service (aura-app.cc/terms/). Change only what is listed below and keep everything else word for word — headings, numbering, styling and links. Text after ">" is the exact English to use. Set "Last updated" on both pages to 31 December 2026.

Before publishing, check that every sentence this prompt tells you to replace is on the page exactly. If one is not, stop and tell me which one, instead of rewriting around it.

# PART 1 — PRIVACY POLICY (aura-app.cc/privacy/)

## 1. Section 04 · Readings are not health data

In the paragraph that begins "When no advisor is online, you can choose to talk to Aura's AI assistant for now."

(a) replace

> It gives no readings and no advice: it answers questions about Aura, helps you put your question into words for an advisor and can offer you a session with an advisor when they are back.

with

> It gives no readings and no medical, psychological, legal or financial advice: it answers questions about Aura, can talk with you in general terms about tarot, astrology and relationships, helps you put your question into words for an advisor and can offer you a session with an advisor when they are back.

(b) replace

> If you mention harming yourself, it gives you crisis lines, such as 988 in the United States, and tells our team at once.

with

> If you mention harming yourself or being in danger, it leaves everything else aside, gives you crisis lines, such as 988 in the United States, and tells our team at once (see section 03 of our Terms of Service).

## 2. Section 05 · Who sees your data

In the provider item that begins "Anthropic (USA)", replace

> our prices and the state of your session or free trial

with

> our prices, any discount you have, and the state of your session or free trial

# PART 2 — TERMS OF SERVICE (aura-app.cc/terms/)

## 1. Section 03 · Entertainment, not advice

Replace

> If you mention harming yourself to Aura's AI assistant, it gives you crisis lines, such as 988 in the United States, and tells our team at once.

with

> If you tell Aura's AI assistant that you may harm yourself, or that you are in danger, it leaves everything else aside: no talk of readings or sessions. It gives you crisis lines — 988 in the United States, Samaritans on 116 123 in the United Kingdom and Ireland, 112 in an emergency in the European Union — asks whether you are safe right now, and tells our team at once. Between its launch on 18 December 2026 and 31 December 2026, it gave these crisis lines 4 times.

## 2. Section 05 · Advisors

In the paragraph that begins "When no advisor is online, you can choose to talk to Aura's AI assistant.", replace

> It can answer questions about Aura, help you put your question into words and offer you a session with an advisor.

with

> It can answer questions about Aura, talk with you in general terms about tarot, astrology and relationships, help you put your question into words and offer you a session with an advisor.
````

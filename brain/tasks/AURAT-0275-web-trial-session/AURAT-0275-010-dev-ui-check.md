# AURAT-0275-010 — Живой прогон пробы в вебе на web-dev: квиз → вход → проба → продление картой

Date: 2026-12-15 · Манор `manor-1d`. Проверка по слову владельца: «Да, с номером №4 (Recommended)».

## Стенд

- web-dev — develop `a420a6f` (0238 + 0275); bff-dev — develop `c8bb644`, `TRIAL_SESSION_ENABLED=true`.
- Тестовый номер №4 (`+1415…`): добавлен сегодня, до прогона без оплат. В начале — проба и оффер активны, баланс 0.
- Headless Chrome 159, экран iPhone 390×844, пиксель Meta заблокирован. Профиль удалён после прогона.
- Ответ советника — владелец в Chatwoot dev. Оплата — тестовая карта песочницы Stripe.

## Итог — путь пройден целиком

| Шаг | Что на экране |
|---|---|
| `/start?topic=LOVE` | «Your card of the day and a psychic matched to you», купон «First 3 minutes free · Then 50% off your first session» |
| Квиз | имя → дата рождения → знак → тема → ситуация → вопрос |
| Карта дня | «Three of Wands», «We'll add this card to your question» |
| `/start/result` | «Ana, meet your advisor» — Marta Nebula, «Free now · First 3 minutes free», «Start free reading». Вопрос с картой: «I'm single. What does the future hold for us? My card today: Three of Wands.» |
| «Start free reading» гостем | сначала вход: «Log in to start your free reading» |
| После входа | шаг «Tell us who you are»: имя и дата рождения из квиза уже заполнены |
| Шторка записи | «3 min · Free» выбрано: «Starts now · 3 min · starts with the first reply · one free trial per person». Кнопка «Start free 3 minutes» заперта до галочки Terms |
| Старт пробы | тред `/chats/marta`: «FREE TRIAL · Your 3 free minutes start with Marta Nebula's first reply» |
| Ответ владельца | 09:15:13 — `clockStartedAt`. В треде «FREE TRIAL · 3 free min · 02:45 LEFT» |
| Полоса продления | «Next 10 min — $15.50 ~~$31.00~~ · −50% welcome offer · one time», коробка отказа от отзыва |
| Галочка | открылась оплата картой: «We'll add $16.00 to your balance — $0.50 stays on it after the session», Link и «Other ways to pay» |
| «Other ways to pay» | шторка «Add more minutes» (+10 / +20 / +30 со скидкой −50%, «Balance $0.00»), галочка заново → «Payment $16.00 · Adds $16.00 to your Aura balance» |
| Оплата | 09:17:09 — «PAID SESSION LIVE · 13 min booked · 10:56 LEFT» |
| API после | сессия 13 мин, конец 09:28:13 (= конец пробы 09:18:13 + 10), `costMinor` 1550. Баланс 50, оффер и проба `active: false` |

## Замечания — решение владельца

1. Под именем советника в шапке треда во время пробы — «Paid session». Для пробы точнее «Free trial».
2. Под запертой кнопкой «Start free 3 minutes» — «Tick the box above to pay.», а строкой ниже — «Nothing to pay now».
   Для пробы — «…to start».
3. «Other ways to pay» в полосе ведёт в полную шторку, там галочку ставят второй раз. Защитимо: в шторке можно
   выбрать другой блок, и согласие относится к той покупке. Но это лишний шаг.

## Не баги

- Тёмная плашка Stripe внизу справа — метка песочницы, только в тестовом режиме.
- Узкие обрезанные формы Stripe на снимках — артефакт headless: эмуляция масштаба не доходит до межсайтовых
  iframe.
- Высокий пузырь «hey» — в самом ответе из Chatwoot `"hey\n\n "`.

## Не проверено

- Оплата через Link, Apple Pay и Google Pay.
- Полоса на ширине десктопа.
- Метки стола (`free-trial`, бейдж, заметка) — смотрит владелец в Chatwoot dev.

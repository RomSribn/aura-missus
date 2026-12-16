# AURAT-0289-007 — Privacy, блок E (письма): готовый текст и места правок

Дата: 2026-12-16. По ответу 4 владельца (`006`): блок E — к публикации сейчас, публикует владелец по отчёту
манору. Основа — живая страница aura-app.cc/privacy/ («Last updated 15 December 2026», снимок 16.12) и код BFF
develop `a3e6b6c` (`AURAT-0287`):
- `email_messages` — вид, шаг, время, клик и HMAC адреса, удаляются с аккаунтом;
- `email_suppressions` — HMAC адреса, переживает удаление;
- согласия на рассылку остаются при надгробии аккаунта, как остальные согласия;
- письмо `TRIAL_UNANSWERED` уходит всем, у кого есть email;
- окно отправки — по `users.timeZone`.

Блок W (веб-пуши) — в `005` §4, публикуется с выкатом части 3.

## Промпт для Claude Design (английский текст — дословно)

Update the Aura Privacy Policy (aura-app.cc/privacy/). Change only what is listed below; keep everything else
word for word. Set "Last updated" to the publication date.

**1. Section 02 · What we collect → "Technical data".**

Replace the sentence
> Your time zone, so that the daily card and booking times match your day.

with
> Your time zone, so that the daily card and booking times match your day and our emails reach you at a sensible
> hour. If you click a link in an email we sent you, we record that you clicked it; we do not track whether you
> open our emails.

**2. Section 03 · Why we use it → table.**

Directly after the row "Service notifications about new messages and your sessions, … | Performance of a
contract", add the row:

| Emails about your free trial or your sessions, such as telling you that a free trial was returned to you because the advisor could not reply in time | Performance of a contract |

Directly after the row "Marketing emails | Your consent, which you can withdraw at any time", add the rows:

| Keeping a record of each time you switch email updates on or off: which text you saw, where, in which language and when | Legal obligation (to be able to show that you consented, GDPR Art. 7(1)) |
| Counting clicks on links in our emails | Legitimate interests — knowing which of our emails are useful |
| Keeping a coded fingerprint of an address that unsubscribed, or to which our emails could not be delivered or were reported as spam, so that we do not email it again | Legitimate interests — respecting your choice and protecting our email delivery |

**3. Section 05 · Who we share it with → list of service providers.**

Replace the item
> Resend — delivery of the emails our customer-conversation tool sends to our team.

with
> Resend — delivery of the emails we send you, such as reminders of your first-session offer and notices about
> your free trial, and of the emails our customer-conversation tool sends to our team. For an email to you, it
> receives your email address, your name and the content of the email.

**4. Section 07 · How long we keep it.**

Directly after the entry "Push notification tokens", add three entries:

> **Emails we sent you**
> A record of each email — which one, when it was sent, and whether you clicked a link in it — while your account
> exists. It is erased when you delete your account.

> **Email updates choice**
> The record of each time you switched email updates on or off — which text, where, in which language and when —
> is kept as proof of consent, also after you delete your account, without your name or phone number.

> **Unsubscribed and undelivered addresses**
> If you unsubscribe, or an email to you cannot be delivered or is reported as spam, we keep a coded fingerprint
> of your email address, from which the address cannot be read back. We keep it also after you delete your
> account, so that the address is not sent offers again without a new consent.

**5. Section 10 · Notifications and marketing.**

Replace the last two sentences of the section
> Marketing emails about offers and recommendations are sent only if you switch on email updates — the switch is
> off unless you turn it on — and you can switch it off again under Edit Profile. Every marketing email will carry
> a way to unsubscribe.

with
> Marketing emails about offers and recommendations are sent only if you switch on email updates — the switch is
> off unless you turn it on. After a free trial, if you have switched on email updates, we may send you up to
> three reminders of your first-session offer within three days. You can unsubscribe in one click from any
> marketing email, or switch email updates off in your profile at any time. If your free trial is returned to you
> because the advisor could not reply in time, we may email you once to tell you, whether or not email updates
> are on; that email carries no offers.

## Что проверить после публикации (манор)

- Пять мест на месте дословно. Старой строки Resend и фразы «Every marketing email will carry a way to
  unsubscribe» нет.
- Ссылки `#s08`, `#s10`, `#s12` целы.
- Дата «Last updated» новая.

## Заметки

- «under Edit Profile» заменено на «in your profile»: на вебе переключатель в `/me` → Notifications, в
  приложении — в Edit Profile. Формулировка верна для обоих.
- §06 не меняется: Resend там уже есть.
- Terms не меняются (`AURAT-0285-003` §4.5).

# AURAT-0292-007 — execute

Дата: 2026-12-16. Ветка `feature/AURAT-0292-bff-email-on-consent` от develop `a3e6b6c`. Не закоммичено, всё в
индексе (master и missus). Контрактов, миграций и новых env-ключей нет.

## 1. Письмо сразу после согласия `trial_end`

- `profile.service.ts`: после сохранения, если пришёл `marketingConsent.source = 'trial_end'`, переключатель был
  выключен и стал включён, а `WINBACK_EMAIL_ENABLED` включён, — задача `winback-consent { userId, consentedAt }`,
  id `winback-consent-{userId}-{ms}`. Если очередь отказала, сохранение не падает: пишется warn только с
  `userId`. Очередь `email` зарегистрирована в `profile.module.ts`.
- `queues.ts`: `EMAIL_CONSENT_JOB`, `EmailConsentJobData`, `emailConsentJobId`. `email.processor.ts` — тонкий
  `case`.
- `winback.service.ts` `onConsent`:
  - берёт последнюю закрытую пробу человека (`findLatestClosedTrial`);
  - `at = nextSendTime(now)` — сейчас или ближайшие 9:00 по поясу;
  - `plan` шага 1 (создаётся, только если его нет);
  - `askedEmailOf(rows)` выбирает письмо:
    - шаг 1, если он `SCHEDULED` или `SKIPPED`;
    - шаг 1 в `SENDING` → ничего;
    - иначе ближайший `SCHEDULED` шаг 2 или 3;
  - `rearm` на `at` (если шаг уже стоит раньше, время остаётся прежним);
  - ставит задачу `send`;
  - в лог: `messageId`, шаг, прежний статус.
- `winback-verdict.ts`: факт `asked` — шаг 1 `WINBACK` и последнее согласие `TRIAL_END`, то же условие, что для
  текста `as_you_asked`. При нём `recently_active` не держит письмо (В1). Окно 9–20, «одно в сутки», лимит и
  все пропуски — как были.
- Шаги 2 и 3 не трогаются и остаются на +24 ч / +72 ч от конца пробы (В2).
- Репозитории:
  - `WinbackRepository.findLatestClosedTrial`;
  - `EmailRepository.listForTrial(sessionId, kind)`;
  - `EmailRepository.rearm(id, at)`: `SCHEDULED`/`SKIPPED` → `SCHEDULED`, `skipReason = null`.

## 2. Простое служебное письмо

`render-email.ts`: у `TRIAL_UNANSWERED` своя вёрстка `plainLayout`:
- нет таблиц, фона, карточки, знака «Aura», кнопки и скрытого preheader;
- текст — абзацы `<p>` системным шрифтом, ссылка «Start your free N minutes» прямо в тексте;
- подвал: `footerService` / Privacy / адрес Silvermind.

Фразы и текстовая версия — без изменений. Письма `WINBACK` не тронуты.

## 3. Отправитель

`Aura <hello@aura-app.cc>` в `env.schema.ts`, `.env.example`, `deploy/env/bff.env.example` (значение и комментарий
«sending access to aura-app.cc only»), `resend-mailer.spec.ts` ×2. `send.aura-app.cc` в репозитории больше нет.

## Тесты

- `winback-verdict.spec`: `asked` против `recently_active`; при `asked` остаются «одно в сутки» и окно.
- `winback.service.spec` `onConsent` — 10 тестов:
  - первый час;
  - письмо уходит, пока человек в чате (`as_you_asked`);
  - шаг 1 после `no_consent`;
  - после +72 ч — одно письмо;
  - проба закрылась при выключенных письмах;
  - ночь → 9:00;
  - шаг 1 уже отправлен → шаг 2;
  - писать нечего;
  - повтор;
  - выключено или нет пробы.

  В старом тесте «puts off… chatting» теперь `consentSource: 'PROFILE'`.
- `profile.service.spec` — 4 теста:
  - задача ставится при `trial_end` и сдвиге переключателя;
  - нет задачи из другого места или при уже включённом переключателе;
  - нет задачи при выключенных письмах;
  - сохранение проходит, если очередь отказала.
- `render-email.spec`: простое служебное письмо (без `<table>`, цветов, знака, preheader и `%`, ссылка
  текстом); `WINBACK` по-прежнему в цветах.
- `prisma-email.repository.spec`: `rearm`.
- `profile.smoke` и `account.smoke`: в DI добавлена очередь `email`.

## Проверки

lint ✓, typecheck ✓, build ✓, jest — 255 файлов / 4128 тестов ✓.

## Открыто

- `findLatestClosedTrial` (Prisma) покрыт только типами: живой проверки нет, она у манора на bff-dev.
- Попадёт ли служебное письмо в «Основные», видно только на живом Gmail (проверка манора, `005` §5).

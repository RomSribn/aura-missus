# AURAT-0224-013 — Вход по SMS на проде: QUOTA_EXCEEDED, у проекта Firebase выключен биллинг

Date: 2026-11-30

## Симптом (владелец, браузер на `web.aura-app.cc`)

«We are sending too many codes right now» — `accounts:sendVerificationCode` → 400. Текст веб
показывает только на `auth/quota-exceeded` (`features/auth-by-phone/lib/auth-error.ts:34`).
Владелец: «нас задудосили что-ли?» — нет, это ответ Firebase.

## Причина (gcloud, только чтение)

- `gcloud billing projects describe aura-2781b` → `billingEnabled: false`, аккаунт
  `billingAccounts/01E3AB-…` («My Billing Account»).
- `gcloud billing accounts describe` → **`open: false`** — платёжный аккаунт закрыт. Так бывает,
  когда кончился пробный период / кредиты, а аккаунт не переведён в платный, хотя карта привязана.
- Без биллинга Firebase работает как Spark: вход по телефону — **10 SMS в сутки на проект** →
  `QUOTA_EXCEEDED`. Проект один на приложение, web и web-dev — **вход по SMS в прод-приложении
  тоже упирается в этот лимит**.
- На том же закрытом аккаунте ещё `project-a8cf180d-…`.
- Конфиг Identity Platform: телефон включён, тестовый номер `+34611111111`, allowlist SMS-регионов —
  ЕС + CA, CH, GB, IS, LI, NO, UA, US (ES есть); `quota` пустая — своих лимитов нет.

## Что делать (владелец)

Google Cloud Console → Billing → «My Billing Account» → активировать аккаунт / перевести в платный
(карта уже привязана) → убедиться, что у `aura-2781b` `billingEnabled: true` → Firebase снова
Blaze. Исполнитель проверит `gcloud billing projects describe` и повторит вход.

## Инцидент при проверке

Вывод `admin/v2/projects/aura-2781b/config` напечатал в лог сессии `signIn.hashConfig`
(`signerKey` scrypt) — ключ хэширования паролей Firebase. В проекте только вход по телефону, хэшей
паролей нет, поэтому вред практически нулевой; ротации у Firebase для него нет. Дальше —
только явные поля.

## Ещё (для `AURAT-0209`, Privacy §12)

На скриншоте — шрифт Roboto (`KFO7Cqnq…`) с `fonts.gstatic.com`: его грузит **iframe reCAPTCHA**,
не наша страница (CSP страницы — `font-src 'self'`, на iframe Google не действует). Формулировка
§12 должна это учитывать — передать манору `aura-app-manor`.

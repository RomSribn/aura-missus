# AURAT-0289-013 — execute: часть 2 (2a + 2b), согласие на рассылку

Дата: 2026-12-16. Слот slave-2, ветка `feature/AURAT-0289-web-unsubscribe-notifications`
(база — develop `b73c0b3`). Не закоммичено, всё застейджено на ревью.

## 2a — запись согласия там, где оно уже даётся

- `entities/user`:
  - `config/marketing-consent.ts` — `MARKETING_CONSENT_VERSION = 'marketing-email-v1'`,
    литерал с `satisfies` по `MARKETING_EMAIL_CONSENT_VERSIONS` (как `CONSENT_VERSION` у сессий);
  - `lib/marketing-consent.ts` — `marketingConsentOf(source, language)`;
  - `lib/time-zone.ts` — `deviceTimeZone()`: IANA-пояс браузера или `null` (пусто, длиннее
    `TIME_ZONE_MAX_LENGTH`, исключение); существует ли пояс — проверяет сервер.
- `/me` → «Email updates about offers»: и включение, и выключение шлют `marketingConsent`
  (`profile`, язык на экране); включение берёт с собой `timeZone`.
- signup («Tell us who you are»): `namePatch(values, profile, language, timeZone)` всегда шлёт
  `marketingConsent` (`signup`), и при «да», и при «нет»; при «да» ещё и `timeZone`.
- `useTimeZoneSync` (`entities/user/model`, вызывается в `app/session/use-account-session.ts`):
  после входа один `PATCH /v1/me { timeZone }`. В `sessionStorage` запоминается отправленный пояс:
  при перезагрузке вкладки повтора нет, при смене пояса — новая отправка. При выходе метка стирается,
  поэтому пояс следующего человека тоже уйдёт. При ошибке метка стирается, и попытка будет при
  следующей загрузке.
  **Отклонение от 005 §2a:** «если в профиле нет или он другой» проверить нельзя — в
  `ProfileResponse` нет `timeZone` (контракты v0.48.0). Поэтому пояс шлётся раз на вкладку и при
  смене. Если нужно строго «только когда отличается», это поле `timeZone` в `ProfileResponse` —
  задача контрактов и BFF.

## 2b — блок «Email me this offer»

- **Место: `entities/user`, не отдельная фича.** Steiger (`fsd/excessive-slicing`) не пускает
  21-й срез в `features` (порог 20). Блок — это согласие пользователя с сохранением профиля, а
  `entities/user` уже владеет `useViewer`/`useSaveViewer`/`ProfileFieldsForm`. Прецедент — согласия
  сессии (`SessionConsentBox`) в `entities/session`.
- `model/use-email-offer.ts` — `useEmailOffer()` и чистая `emailOfferPatch()`. Статусы:
  - `hidden` — гость, профиль не прочитан или рассылка уже включена;
  - `form`, `saving`, `failed`;
  - `done` — остаётся на экране после успеха.

  Адрес подставляется из профиля и обрезается по краям (trim), как в форме профиля; уходит только
  если отличается от профильного. Проверка — `isValidEmail` при нажатии.
- `ui/email-offer.tsx` и `.module.css` (только токены). Варианты с ранним return (`Done`,
  `OfferForm`), один тернарник. Что внутри:
  - заголовок «Get your {{pct}}% off by email» — `section` с `aria-labelledby`;
  - поле `Field type=email` со строками `user:fields.*`;
  - кнопка «Email me this offer» (soft);
  - под ней строка «Up to 3 reminders over 3 days, then occasional offers from Aura. Unsubscribe
    any time.» и ссылка «Privacy Policy» (`LEGAL_URLS.privacy`);
  - успех — «Done — check your inbox in about an hour.» (`role=status`);
  - ошибка — «That didn't save. Please try again.» (`role=alert`).
- Слоты:
  - `TrialAfterCard` получил `children` (под кнопкой);
  - `TrialContinueBar` получил `emailOffer` (вместо комментария-заглушки, над кнопкой);
  - подключают их виджеты: `chat-thread` (только `after === 'ended'` с офертой) и
    `extend-sheet/extend-bar` (когда у «Continue» есть `offerPct`).
- Строки: namespace `user`, ключи `emailOffer.{title,cta,line,privacy,saving,done,failed}`, все
  24 языка. Регистр по языкам как в остальном вебе: hr/bg/sl/… на «вы», кнопки bg/hr/sl — в
  единственном числе.

## Пины слов v1

`app/__tests__/marketing-consent-pins.test.ts`:
- английский каждого места равен `MARKETING_EMAIL_CONSENT_TEXTS['marketing-email-v1'][source]`;
- слова в 23 языках прибиты в `PINNED`.

Как собираются слова каждого места:
- `signup` = `auth-by-phone:name.optIn`;
- `profile` = `me:notifications.offers` + «. » + `offersText`;
- `trial_end` = `user:emailOffer.cta` + «. » + `line`.

Изменение слов означает новую версию в контрактах.

## Тесты

- Новые:
  - `email-offer-patch.test.ts`;
  - `use-time-zone-sync.test.tsx` — один раз, гость, выход, ошибка;
  - pins (24 языка);
  - `trial-extension.test.tsx` ×3:
    - карточка: неверный адрес не уходит, потом один PATCH со словами и поясом;
    - «Continue»: адрес из профиля, 500, повтор, Done;
    - рассылка уже включена — блока нет;
  - `profile.test.tsx`: выключение несёт слова и не несёт пояса.
- Обновлены:
  - `name-patch.test.ts`, `auth-dialog.test.tsx` (signup несёт `marketingConsent`);
  - `profile.test.tsx` (переключатель несёт `marketingConsent` и `timeZone`);
  - `test-support/top-up-bff.ts`: `/v1/me` PATCH сохраняет `email`/`marketingOptIn`, есть опция
    `profile`.

## Проверки

lint ✓ (eslint + steiger), typecheck ✓, `npm test` 186 файлов / 3053 ✓, build ✓ (старое
предупреждение о размере чанка).

## Дальше

Ревью мэнора и владельца, затем коммит и второй мёрж (по слову владельца). После этого — часть 3
(веб-пуши), когда готовы контракты и BFF `AURAT-0290`.

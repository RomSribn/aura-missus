# AURAT-0289-015 — execute: правки ревью части 2

Дата: 2026-12-16. Слот slave-2. Ничего не закоммичено, всё застейджено на ревью.

## Сделано (по пунктам 014)

1. **`emailOffer.done`** → «Done — we'll email you this offer.» во всех 24 языках. Условие показа
   блока не менялось.
2. **FSD.** `EmailOffer` (`ui/email-offer.tsx` + `.module.css`) и `useEmailOffer`
   (`model/use-email-offer.ts`) теперь в `features/extend-session`, экспорт через его `index.ts`.
   Виджеты `chat-thread` и `extend-sheet/extend-bar` берут `EmailOffer` из
   `@/features/extend-session`. Фича получает из `@/entities/user` четыре вещи: `useViewer`,
   `useSaveViewer`, `deviceTimeZone`, `marketingConsentOf`.
   - В `entities/user` остались только `MARKETING_CONSENT_VERSION`, `marketingConsentOf`,
     `deviceTimeZone` и `useTimeZoneSync`. Локали `user` совпадают с develop.
   - Строки теперь в namespace `extend-session`, ключи `emailOffer.*`. Подписи поля
     (`email`, `emailPlaceholder`, `emailInvalid`) скопированы из `user:fields.*`: у фичи свой
     namespace, а читать чужой не принято. В вебе нет прецедента `useTranslation('user')` вне
     `entities/user`.
   - Пины `trial_end` читаются из `extendSessionI18n`.
3. **`emailOfferPatch`** перенесена в `features/extend-session/lib/email-offer-patch.ts`, её тест —
   в `lib/__tests__/`.
4. **`cta` по форме кнопок веба:**
   - de: «Mir dieses Angebot per E-Mail schicken»;
   - fr: «M’envoyer cette offre par e-mail»;
   - el: «Αποστολή της προσφοράς στο email μου»;
   - hu: «Az ajánlat elküldése az e-mail-címemre».

   Пины `trial_end` для этих четырёх языков обновлены.

## Выкат

Часть 2 идёт на прод только после задачи BFF `AURAT-0292` («ближайшее письмо сразу после `trial_end`») и
включения писем (014).

## Проверки

lint (eslint + steiger) ✓, typecheck ✓, `npm test` 186 файлов / 3053 ✓, build ✓.

## Ревью

Мэнор перепроверил: все 4 правки на месте, eslint, steiger, tsc и 1255 тестов затронутых срезов
зелёные. Копию подписей поля в `extend-session` оставили как есть.

Решение владельца — «Влить в develop (Recommended)»: только develop / web-dev. Прод — после BFF
`AURAT-0292` и включения писем.

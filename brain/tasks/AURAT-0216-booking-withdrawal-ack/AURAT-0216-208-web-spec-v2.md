# AURAT-0216-208 — Веб: спека v2

Дата: 2026-11-20 · Status: **draft — ждёт одобрения владельца**. Спека `205` с замечаниями манора
(`207`): решения 1–4 манор поддерживает. Тип: задача, без новой фичи.
Скоуп — `004`–`006` (кнопки — `002` п. 2), решение `AURAD-0024`, контракт `@aura/contracts` v0.35.0
(`consent.ts`), образец — приложение (`103`–`107`). Контекст — `204`. Это не юридическая консультация.

## Что увидит человек

| Где | Над кнопками (новое) | Кнопка с баланса |
|---|---|---|
| Book, слот | строка отмены → пустая галочка `booking-v1` со ссылкой §07 | «Confirm & pay {{amount}}» (как есть) |
| Book, «сейчас» | строка о начатом блоке → галочка `now-v1` со ссылкой §07 | «Start now · $9» → **«Pay {{amount}} & start now»** |
| Продление | `note` (как есть) → галочка `extension-v1` со ссылкой §07 | «Extend · $9» → **«Pay {{amount}} & extend»** |

- Галочка всегда пустая при открытии шторки. Пока она пуста, **ничто, что платит за сессию, не
  работает**: кнопка с баланса, кошельки Stripe (`inert`), «Pay {{amount}}» / «Other ways to pay» и
  кнопка шага оплаты. Под кнопками — строка-подсказка, как у галочки Terms (0218).
- Галочка снимается сама, когда меняются её слова: «сейчас» ↔ слот, смена языка. Время, длительность
  или блок её не снимают — как в приложении: правило «снимается со сменой текста».
- В Book галочка появляется, когда выбрано время или «сейчас»: до этого неизвестно, какие слова
  показать, а кнопка всё равно «Pick a time».
- Пока платёж идёт, галочка неактивна.

### Book и продление с картой — две галочки

Раскладка одна в обеих шторках (`207` п. 3). Сверху вниз:
1. строка отмены или «сейчас» (в продлении — его `note`) и **галочка сессии** со ссылкой §07 — на том же месте, что и с баланса;
2. строка пополнения «We’ll add $X…», **галочка Terms** и строка продавца (0218);
3. кошельки и кнопки;
4. подсказка: «Tick the box above to pay.», а если пусты обе — «Tick both boxes above to pay.»

Сессия Stripe по-прежнему открывается по галочке Terms (0218); платить нельзя, пока нет обеих.

### Тексты (24 языка)

Все новые и перенесённые строки помечены `@sensitive legal`: галочки, строка отмены, строка «сейчас»,
`sellerShort`, `hintBoth`, подсказка. Переводы из приложения носители ещё не вычитали — на вебе они
тоже «ждут native-review» (`207` п. 4).

Дословно из приложения, переводы копируются как есть:
- галочки — `session-consent:box.*` (английский = `SESSION_CONSENT_TEXTS`);
- строка отмены — `session-consent:cancellation`: «Free cancellation up to 24 hours before the start;
  after that, half the cost is kept. Rescheduling is free until 4 hours before.» Она **заменяет**
  `pay.policy` и `pay.cancellation` (в них нет половины после 24 ч; ключи удаляются в 24 языках). В
  строке под кнопкой остаются «You save $X» и «Secure payment by Stripe»;
- строка «сейчас» — `paid-session:sheet.note`: «A started block can’t be refunded. Unused credit always
  stays on your balance.» (`107`, «по строке да»);
- ссылка — `session-consent:termsLink` «Cancellation and withdrawal terms» → `LEGAL_URLS.refunds`
  (`#s07`), под словами галочки, внутри её подписи;
- кнопки — `chat-thread:extend.cta`, `quickBook.startNow`;
- «What we keep» — `account-deletion:keptBody` → `delete-account:kept.text`.

Новые строки, которых в приложении нет, — перевожу сам, 24 языка:
- `pay:terms.hintBoth` «Tick both boxes above to pay.»;
- подсказка галочки сессии с баланса — «Tick the box above to pay.»: в Book это `pay:terms.hint`, в
  продлении — новый `extend-session:consentHint` с переводами `pay:terms.hint`. Подсказка — слова
  замка оплаты, поэтому живёт в фичах, не в `entities/session` (`207` п. 5);
- `pay:terms.sellerShort` — строка продавца без ссылки §07 (решение 2): переводы — нынешний
  `terms.seller` без последнего звена.

## Что уходит на сервер

- `consent: { version, language }` в `BookSessionRequest` / `ExtendSessionRequest` — **только** при
  отмеченной галочке. Без неё кнопка неактивна, так что на деле поле есть всегда.
- `version` — литерал показанной версии с `satisfies` типу контрактов (`booking-v1` …), как
  `TERMS_VERSION` у 0218 и в приложении. `language` — язык показанного текста (`useCurrentLanguage`).
- Согласие берётся **в момент нажатия** и едет в попытке: с баланса, после зачисления картой (та же
  бронь / то же продление) и в записи `PendingBooking` — её бронирует `/checkout` после банка. У
  продления после банка минуты добавляются в чате новым нажатием (`AURAT-0215-006` §4) — с новой
  галочкой.
- Повтор с тем же ключом после неизвестного исхода — с тем же полем.
- 400 `consent_required` / `consent_invalid` — по константам `CONSENT_REQUIRED` / `CONSENT_INVALID`
  контрактов, как `SESSION_PRICE_CHANGED` (`207` п. 1):
  - бронь — «That didn’t go through. Please try again.» (`failed`), ключ сгорает: ничего не списано.
    Сейчас любой 400 брони — «время недоступно»;
  - бронь после зачисления картой — `failed` со строкой о зачисленной сумме («The booking didn’t go
    through. $X is safely on your balance…»), ключ сгорает; следующее нажатие платит уже с баланса
    (`207` п. 2);
  - продление — уже `failed`, ничего не меняется.

## Код (FSD)

- **`entities/session`** — здесь живёт согласие сессии (`204`, FSD: его рисуют две фичи). Только
  слова, версии, `SessionConsent` и сама галочка; о платеже entity не знает — замок кнопок и подсказка
  в фичах (`207`, решение 1):
  - `config/consent.ts` — `CONSENT_VERSION = { booking, now, extension }`, литералы с `satisfies`;
  - `config/locales` — ключи в namespace `session`: `consent.box.<версия>`, `consent.cancellation`,
    `consent.started`, `consent.termsLink`;
  - `model/use-session-consent(kind)` — `{ kind, ticked, toggle, consent }`; сброс при смене `kind` и
    языка — прямо в рендере, чтобы не было кадра с галочкой у новых слов; открытие шторки — её монтаж;
  - `ui/session-consent-box.tsx` — `Checkbox` + слова версии + ссылка §07;
  - `ui/session-terms.tsx` — строка отмены (слот) или о начатом блоке («сейчас»).
- **`entities/session/api`** — `BookSessionArgs.consent: SessionConsent | null` → в тело.
- **`features/pay`**:
  - `usePay` держит согласие (`booking` / `now` по выбору), кладёт его в `PayAttempt`, `PendingBooking`
    (zod: `consent` — необязательно, старые записи без него читаются) и в бронь после зачисления;
  - `refusalOf`: `CONSENT_REQUIRED` / `CONSENT_INVALID` → новый исход `refused` → ошибка `failed`,
    ключ сгорает;
  - `useCardCheckout` — новая опция `held` (галочка сессии пуста): замок кнопок, `confirm` и
    `openPayment` ничего не делают. Срез не знает, *почему* держит; у Top up `held` нет;
  - `PayActions` рисует строку и галочку сессии над способом оплаты, замок и подсказку;
  - `CardChoice` / `AgreementHint` — подсказка по тому, чего нет: Terms, сессии или обеих
    (`terms.hintBoth`); `CardTopUpChoice` принимает тот же `held` для продления;
  - `TermsAgreement` — проп `refunds` (по умолчанию да): в Book и продлении строка продавца без §07;
  - `confirmNow` → «Pay {{amount}} & start now»; `policy` и `cancellation` удаляются.
- **`features/extend-session`**:
  - `useExtendSession` держит галочку `extension`, согласие — в `extendSession` и в продление после
    зачисления (в момент `card.begin`);
  - `SessionBlockSheet` рисует галочку над кнопками (и над блоком карты, `payment.choice`), замок и
    подсказку `consentHint` у кнопки с баланса;
  - `confirm` → «Pay {{amount}} & extend».
- **`widgets/extend-sheet`** передаёт `held: !view.consent.ticked` в `useCardTopUp` и `CardTopUpChoice`.
- **`features/delete-account`** — `kept.text`, 24 языка.
- Документы: `.claude/aura-web-build-rules.md` (Payments — галочка сессии рядом с Terms).

## Тесты

- **Закрепка** `entities/session/config/__tests__/consent-pins.test.ts` — как у 0218, слова целиком:
  - английский каждой версии = `SESSION_CONSENT_TEXTS`;
  - 3 версии × 24 языка;
  - у каждой версии контрактов есть закрепка, у каждого литерала `CONSENT_VERSION` — тоже;
  - набор `consent.box` = набор версий.
- `use-session-consent`: пусто при старте, `consent` `null` → `{ version, language }`, сброс по виду и
  языку, не по прочему.
- `session-api`: `consent` в теле при отметке, нет поля без неё.
- `refusalOf`: 400 `CONSENT_REQUIRED` / `CONSENT_INVALID` → `refused`; прочий 400 — по-прежнему `taken`.
- `use-pay` / шторка Book (Testing Library): кнопка неактивна до галочки, с баланса и картой; бронь
  несёт согласие нужной версии; «сейчас» ↔ слот снимает галочку; две галочки → «Tick both…»; запись
  `PendingBooking` несёт согласие; `/checkout` бронирует с ним; 400 `consent_invalid` → «That didn’t go
  through»; 400 `consent_invalid` после зачисления картой → строка о сумме на балансе, ключ сгорел,
  следующее нажатие — бронь с баланса с новым ключом.
- Продление: кнопка неактивна до галочки; согласие `extension-v1` в теле с баланса и после карты;
  повторное открытие — пусто; с картой — две галочки и «Tick both…», строка продавца без §07.
- Обычные: `typecheck`, `lint` (eslint + steiger), `vitest`, `build`; тест переводов (пустые строки,
  потерянные `{{…}}`), шрифты 24 языков.

## Вне задачи

- Перенос брони — без галочки (BFF, решение 8).
- `WEB_CONSENT_REQUIRED=true` на bff-dev / проде — решает владелец после выката веба.
- Живая проверка — манор на web-dev вместе с BFF, приложением и 0218 B: запись согласия у брони,
  «сейчас», продления (с баланса и картой, после банка); ссылка `#s07`; новый текст удаления.

## Решения владельца (манор за все четыре рекомендации, `207`)

1. **Место — `entities/session`**, а не отдельная фича, как в приложении: на вебе галочку рисуют две
   фичи, а друг друга они не импортируют (`204`). Рекомендую.
2. **Одна ссылка на §07 в Book и продлении с картой** — у галочки сессии («Cancellation and withdrawal
   terms»), а строка продавца там идёт без своей «Refund & cancellation policy» (`terms.sellerShort`).
   В шторке Top up сессии нет — строка продавца там остаётся целиком. Рекомендую.
   Иначе — галочка сессии без ссылки, когда платят картой (ссылка тогда в строке продавца); ссылка
   скачет между двумя местами.
3. **Галочка сессии — над блоком карты**, на том же месте, что и с баланса; галочка Terms — ниже, у
   кошельков. Рекомендую. (В комментарии 0218 предполагалось наоборот.)
4. **Галочка не снимается при смене времени или блока** — только при смене слов (как в приложении).
   Рекомендую. Иначе — снимать и при смене времени и блока: строже, но лишнее нажатие.

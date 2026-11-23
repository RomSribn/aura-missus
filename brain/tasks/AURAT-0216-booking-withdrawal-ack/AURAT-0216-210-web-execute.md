# AURAT-0216-210 — Веб: реализация

Дата: 2026-11-20. slave-1, ветка `feature/AURAT-0216-booking-withdrawal-ack-web`. Изменения застейджены,
**не закоммичены** — ждут просмотра владельцем и ревью кода манором. Сделано по спеке `208`.

## Сделано

- **`entities/session`** — согласие сессии:
  - `config/consent.ts` — `CONSENT_VERSION` (`booking-v1` / `now-v1` / `extension-v1`), литералы с
    `satisfies` типам контрактов;
  - `model/use-session-consent(kind)` — `{ kind, ticked, toggle, consent }`; сброс прямо в рендере при
    смене вида и языка; каждое открытие шторки — новая галочка;
  - `ui/SessionConsentBox` — `Checkbox` + слова версии + ссылка «Cancellation and withdrawal terms» →
    `LEGAL_URLS.refunds` (`#s07`);
  - `ui/SessionTerms` — строка отмены (слот) или о начатом блоке («сейчас»);
  - namespace `session`, группа `consent` — 24 языка, дословно из приложения (`session-consent`, у
    «сейчас» — `paid-session:sheet.note`), `@sensitive legal`, «ждут native-review»;
  - `api/session-api` — `consent` в теле брони, только при отметке.
- **`features/pay`**:
  - `usePay` держит галочку (`booking` / `now`); согласие берётся при нажатии и едет в `PayAttempt`, в
    бронь после зачисления и в `PendingBooking`. Zod: старая запись без поля — `null`; поле, которого
    контракты не знают, отбрасывается, а запись остаётся, чтобы пополнение всё равно довели;
  - `refusalOf`: `CONSENT_REQUIRED` / `CONSENT_INVALID` → `refused` → «That didn’t go through», ключ
    сгорает. После зачисления — строка о сумме на балансе; следующее нажатие — с баланса. На `/checkout`
    `refused` возвращает в шторку: там новая галочка и оплата с баланса;
  - `useCardCheckout` / `useCardTopUp` — опция `held`: при пустой галочке нет `confirm` и
    `openPayment`, шаг оплаты возвращается к выбору. `null` — галочки нет (Top up);
  - `CardChoice` — замок по обеим галочкам, подсказка «Tick the box above to pay.» или «Tick both boxes
    above to pay.» (`terms.hintBoth`); строка продавца без §07 (`terms.sellerShort`), если у шторки есть
    своя галочка. Шаг оплаты и Top up — со строкой целиком;
  - `PayActions` — строка и галочка над кнопками, замок кнопки «с баланса» и подсказка;
  - строки: `confirmNow` → «Pay {{amount}} & start now» (из приложения); `policy` и `cancellation`
    удалены; новые `terms.sellerShort` (нынешний `seller` без звена §07) и `terms.hintBoth` (перевёл
    сам) — 24 языка.
- **`features/extend-session`** — галочка `extension`; согласие едет в продление с баланса и после
  карты, причём то, что было при `card.begin`. Галочка стоит над кнопкой или над блоком карты.
  `confirm` → «Pay {{amount}} & extend» (из приложения); новый `consentHint` (слова `pay:terms.hint`).
- **`widgets/extend-sheet`** — `held` в `useCardTopUp`.
- **`shared/ui/LockHint`** — строка-подсказка под запертыми кнопками. Теперь она нужна в двух фичах
  (правило 3), `pay` переведён на неё.
- **`features/delete-account`** — `kept.text` из приложения (`keptBody`), 24 языка.
- **Документы** — `.claude/aura-web-build-rules.md` (Payments): галочка сессии.

## Тесты

- `entities/session/config/__tests__/consent-pins.test.ts`:
  - 3 версии × 24 языка, слова целиком;
  - английский = `SESSION_CONSENT_TEXTS`;
  - набор `consent.box` = версии контрактов;
  - литералы `CONSENT_VERSION` — из контрактов.
- `use-session-consent` — пусто, версия и язык, сброс по виду и языку, сохранение при прочих рендерах.
- `outcome` — 400 `consent_*` → `refused`, прочий 400 — `taken`.
- `pending` — согласие в записи, старая запись без него, непонятное поле отбрасывается.
- Интеграционные:
  - Book с баланса: кнопка неактивна с подсказкой, ссылка `#s07`, согласие в теле, повторное открытие —
    пусто;
  - «сейчас» ↔ слот снимает галочку, `now-v1` в теле;
  - 400 `consent_invalid` → «That didn’t go through», время не сброшено, новый ключ;
  - Book картой — две галочки по порядку, «Tick both…», одна ссылка на §07;
  - 400 после зачисления картой — сумма на балансе, бронь с баланса с новым ключом, одно пополнение;
  - `/checkout` бронирует с согласием из записи;
  - продление: замок, `extension-v1` в теле с баланса и после карты, повторное открытие — пусто, две
    галочки с картой.
  - Существующие тесты отмечают галочку перед оплатой (`test-support/session-consent.ts`).
- `tsc -b`, `eslint` + `steiger` — чисто; vitest — 131 файл, 2301 тест, все зелёные; `npm run build` — ок.

## Открыто

- Native review переводов `@sensitive legal` (из приложения и новые `hintBoth`) — до выхода в страну.
- Ревью кода — манор aura-app-manor (`manor-8e`), сводка дельты отправлена.
- Проверка в маноре на web-dev после мёржа (вместе с BFF, приложением, 0218 B):
  - запись согласия у брони, «сейчас» и продления: с баланса, картой, после банка;
  - `language` — язык шторки;
  - две галочки и одна ссылка `#s07` с картой;
  - новые кнопки, новый текст в шторке удаления;
  - псевдоязык / узкий телефон: слова галочки целиком.

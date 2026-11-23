# AURAT-0216-211 — Веб: ревью кода манора

Дата: 2026-11-20. `manor-8e` проверил застейдженный срез `210`. Его прогон: tsc, eslint + steiger, vitest
(131 / 2301), build — зелёные.

Манор сверил скриптом:
- 216 скопированных строк совпадают с приложением дословно во всех 24 языках;
- `sellerShort` = `seller` без звена §07;
- `consentHint` = `pay:terms.hint`;
- `hintBoth` переведён во всех 24, `@sensitive legal` стоит.

Логика — ок.

## Правки (читаемость, до мёржа)

1. `held: boolean | null` → явный союз `sessionBox: 'none' | 'empty' | 'ticked'` (`'none'` по умолчанию,
   Top up). `CardChoice` читает `=== 'empty'`, строка продавца — `=== 'none'`.
2. `use-card-checkout`: поле ref `latest.current.agreed` хранит `payable` → переименовать в `payable`.
3. Тип состояния в model назвать `SessionConsentState` (не `SessionConsentBox`, как компонент), без
   алиасов при экспорте и импорте.

## Мелочи

4. `session-terms.tsx` — проверить раздел в комментарии. Строка отмены — §06, ссылка галочки — §07, а
   §07 сам отсылает к §06. Комментарий уточнён.
5. JSDoc `refusalOf` — перенести строки.
6. `TermsAgreement` — один `<Trans>` с ключом по условию; проп `refunds` → `linksRefunds`.

## Сделано

1. `SessionBox = 'none' | 'empty' | 'ticked'` (`use-card-checkout.ts`). Поле — `sessionBox` в аргументах
   `useCardCheckout` / `useCardTopUp` и в `CardCheckoutView`. Book и продление передают
   `'ticked' | 'empty'`, Top up — ничего (`'none'`).
2. Поле ref — `latest.current.payable`.
3. Тип — `SessionConsentState`, без алиасов.
4. Комментарий `session-terms.tsx`: правила — §06, ссылка галочки — §07, а он отсылает к §06.
5. JSDoc `refusalOf` переписан; комментарий о 409 — у своей проверки.
6. `TermsAgreement` — один `<Trans>`, ключ `sellerKey` (тип сужен явно: условный литерал типизированный
   i18next расширял до всех ключей), проп `linksRefunds`.

Проверки: tsc -b, eslint + steiger — чисто; vitest — 131 / 2301, все зелёные; build — ок. Всё
застейджено, ничего не закоммичено.

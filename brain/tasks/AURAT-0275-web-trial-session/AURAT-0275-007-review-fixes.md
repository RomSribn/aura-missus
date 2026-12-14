# AURAT-0275-007 — Правки по ревью манора, бамп v0.45.0, оплата в полосе (не закоммичено)

Дата: 2026-12-14. Слот `slave-1`, ветка `feature/AURAT-0238-web-quiz-funnel`. Всё в staged, коммитов нет.

## Слово владельца

Ревью манора (скилл `review-slave`). AskUserQuestion манора, дословно: «Да, поправить до коммита
(Recommended)». Текст варианта: «Слот делит карточку после пробы на два варианта и переносит код отказа в
общий разбор — вместе с оплатой в полосе и заменой типов. Манор перепроверяет всё разом.»

## Что сделано

### 1. Бамп `@aura/contracts` до `v0.45.0`

- Тег на origin, main `bd1be39`.
- Изменены только `package.json` и `package-lock.json` (`resolved` → `bd1be39`), затем `npm ci`.
- Это пойдёт отдельным коммитом перед кодом.

### 2. Временные мосты сняты (правило веба 6)

- Удалён `entities/session/api/trial-contract.ts`.
- `session-api.ts` разбирает ответы контрактными схемами `SessionPricing`, `SessionsResponse`,
  `BookSessionResponse`. `BookSessionRequest.parse` принимает `trial` и `termsConsent`.
- `TrialBlock` — тип у `session-api.ts`.
- `lib/trial.ts`: `trialOf` = `session.trial ?? null`; `lacksTrialField` удалён.
- `session-cache.ts`: инвалидация `Session` на кадрах без `trial` снята, сигнатура снова `(dispatch)`.
- `wallet-api.ts`, `card-top-up-api.ts`, `marker.ts` — контрактные типы:
  - `WalletResponse.trial`;
  - `CardTopUpRequest.termsConsentSessionId`;
  - `MessageMarker` с `trial_unanswered`.
- `TRIAL_UNAVAILABLE` и `TRIAL_NOT_STARTED` импортируются из `@aura/contracts`, а не из `entities/session`.

### 3. Оплата прямо в полосе продления: 2 касания (§5, В4)

- **Полоса.**
  - Для пробы с идущим отсчётом, пока она не продлена, над полем ввода стоит полоса продления.
  - В ней: «Next 10 min — $10 ~~$20~~ · −50% welcome offer · one time», коробка `extension-v1`, затем:
    - кнопки кошелька Stripe (Express Checkout) и «Other ways to pay»;
    - или «Pay $X & extend», если хватает баланса.
  - Своей коробки Terms нет: старт оплаты шлёт `termsConsentSessionId` = id пробы.
  - Кошельки не нажимаются, пока коробка пуста. Нажатия два: коробка и кошелёк.
- **«Other ways to pay»** открывает существующую шторку продления. Пока шторка открыта, полоса прячется,
  а её сессия Stripe закрывается: в один момент у сессии одна оплата.
- **Сессия Stripe** открывается вместе с полосой — согласие с Terms уже дано в шторке пробы.
- **Слои FSD.**
  - `features/extend-session`: `ExtensionBar` (рисует) и `NudgeText` (слова предложения, общие с
    баннером).
  - `widgets/extend-sheet`:
    - `useExtensionPayment` — общая композиция шторки и полосы;
    - `useExtendBar`, `ExtendBar`.
  - `widgets/chat-thread` получает полосу слотом `extendBar` от `pages/chats`, потому что один виджет не
    импортирует другой.
  - `CardTopUpChoice` получил `onOtherWays`.
- **Предложение в баннере** у продлённой пробы — снова только в последние минуты: `freeTrial` =
  `bookedMinutes ≤ trial.minutes`.
- Новая строка `extend-session:bar.label` переведена на 24 языка.

### 4. Карточка после пробы (правило веба 10)

- Варианты — таблица `entities/session/config/trial-after.ts` (`TRIAL_AFTER_VARIANTS`): ключи eyebrow,
  title, text, book и иконка.
- Разметка одна, тернарников по варианту нет.

### 5. `trial_unavailable` — в общем разборе отказов

- `refusalOf` (`features/pay/lib/outcome.ts`) отдаёт `trialUnavailable`. Это новый вид `PayOutcome`.
- `useTrialStart` смотрит только на `refusal`.
- Платные пути (`use-pay`, `use-payment-return`) обрабатывают его как `refused`.

## Тесты и проверки

- **Новые тесты:**
  - `app/__tests__/trial-extension.test.tsx`:
    - до ответа нет ни полосы, ни Extend;
    - полоса: −50%, нет коробки Terms, старт с `termsConsentSessionId` и без `termsConsent`, кошельки
      выключены до коробки, коробка + кошелёк → одно продление с `extension-v1`;
    - «Other ways» открывает шторку, полоса прячется.
  - `entities/session/ui/__tests__/trial-after-card.test.tsx` — два варианта и вариант без карточки.
  - `outcome.test.ts` — `trial_unavailable`.
- **Обновлены:**
  - `trial.test.ts`: без `lacksTrialField` и без разбора неправильной пробы.
  - `quiz-funnel.test.tsx`: проба принимает «Start» или «Book free 3 minutes». Время в фикстуре —
    «через 2 часа», и около полуночи оно попадает на завтра, тогда «Now» не показывается. К правкам это
    отношения не имеет, но тест падал в зависимости от часа.
- **Проверки:**
  - `npm run lint` (со steiger) — чисто;
  - `npm run typecheck` — чисто;
  - `npx vitest run` — 177 файлов, 2852 теста, всё зелёное;
  - `npm run build` — собирается.

## Осталось

- Коммит — по слову владельца. Сначала бамп отдельным коммитом, потом код.
- Вопрос 1 из `006` (три касания) снят: в полосе теперь два касания.
- Проверка на bff-dev вместе с манором, когда BFF `AURAT-0274` будет в develop и проба включена.

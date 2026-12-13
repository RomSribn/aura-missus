# AURAT-0262-004 — Контекст

Date: 2026-12-13. Код — ветка от develop `a49837f`.

- `src/screens/profile/ui/ProfileScreen.tsx:73-85` — под `MoonCard` отдельная белая плашка `styles.spent`
  (`moon:card.spent` + `moon.spentLabel`); стили `moon` (`gap: 14` — только между карточкой и плашкой), `spent`,
  `spentLabel`, `spentAmount` (`:165-189`).
- `src/screens/profile/model/use-profile.ts:57-68` — `moon = { loyalty, waning, spentLabel }`;
  `spentLabel = formatUsdMinor(loyalty.spent30dMinor, language)`; комментарий «and what was spent in 30 days».
  `formatUsdMinor` ещё нужен для `balanceLabel` — импорт остаётся.
- `src/entities/moon/config/locales/*.ts` — `card.spent` во всех 24 файлах; JSDoc namespace в `en.ts:10-11`:
  «the level follows what was **topped up** … money paid for sessions is **spent**».
- `src/features/booking/model/use-booking-confirm.ts:334-340` — комментарий «it moves what the moon card shows: the
  30-day spend always, the level after a store payment (a top-up)».
- Других потребителей `card.spent` / `spentLabel` нет; тестов на строку нет (`ProfileScreen.test.tsx` Луну не
  проверяет). `spent30dMinor` остаётся в фикстурах тестов — это поле типа `WalletLoyalty` из контрактов.
- `scripts/i18n/glossary.json` v5 — термин `moon-spent` («spent in the last 30 days», `web: moon:card.spent`, 23
  перевода `use`, без `avoid`). Глоссарий целиком копирует BFF для машинного перевода (`GLOSSARY_VERSION`,
  «перекопировать при любой смене version»); веб копии не держит (`AURAF-0023-glossary.md`).
- `scripts/i18n/native-review.json` — `card.spent` не упоминается.
- Холст Луны `https://claude.ai/artifact/5z9ix1UWAYyQv8XjQCKiJb`, артборд «Profile — moon level»
  (`project/Main.dc.html`): под plum-карточкой — белая плашка «Spent in the last 30 days · $41.20». Отступление.
- `AURAF-0025` §«aura-app и aura-web» → «Профиль»: пункт «Потрачено за последние 30 дней: $X»; §«Термины»: «траты на
  сессии — «spent»»; контракт: `spent30dMinor`.
- `design_handoff_aura/*.md` — строки нет.

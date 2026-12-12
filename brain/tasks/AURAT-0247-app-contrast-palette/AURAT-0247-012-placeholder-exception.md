# AURAT-0247-012 — Решения владельца по скриншотам и исключение для плейсхолдеров

Date: 2026-12-12
Владелец посмотрел скриншоты (`011`), его решения передал манор. Правка в slave-3, коммит на ветке
`feature/AURAT-0247-app-contrast-palette` поверх `123b7b2`. Сделать до OTA.

## Решения владельца

1. **«$16.00 · not enough»** (`PayWith.tsx:177`, тусклый вариант, opacity 0.55) оставляем как есть. Это
   неактивный способ оплаты, и WCAG не требует от него контраста. Отдельной задачи нет.
2. **Плейсхолдеры делаем исключением.** Слова владельца: «Плейсхолдер номера стал тёмным — действительно,
   это ж будет работать по всему проекту, я бы сделал исключения». После `0247` все шесть полей рисовали
   плейсхолдер цветом `ink2` (4.9:1), и он читался как уже введённый текст. До `0247` (`a6f1fc7`) все шесть
   были `ink3`, этот цвет и возвращаем.

## Сделано

- `theme.ts`: в блоке исключений новый псевдоним `inkPlaceholder: INK3` с комментарием: «A field's
  placeholder — a hint the field's label already gives; pale so it never reads as typed text (owner,
  AURAT-0247)». Цвет разрешён только в `placeholderTextColor`.
- `placeholderTextColor={theme.colors.inkPlaceholder}` теперь в шести полях: `SearchField`,
  `ChatInputBar`, `CountryPickerSheet`, `PhoneAuthScreen`, `ReviewTextField`, `FormField`.
- `.eslintrc.js`: в `PALETTE_SELECTORS` два новых селектора (`Property` и `JSXAttribute`). Они ловят
  `colors.inkPlaceholder` в `color` и `preferredControlTintColor` (`PLACEHOLDER_ONLY_COLOR`,
  `NOT_PLACEHOLDER_PROP`). Override для i18n повторяет их через spread. `inkPlaceholder` добавлен в
  сообщение `LOW_CONTRAST` и в комментарий над ним.
- `palette-lint-probe.tsx`:
  - проходит `placeholderTextColor={theme.colors.inkPlaceholder}`;
  - ловятся три случая: `color: theme.colors.inkPlaceholder` в стиле, `color` у `AuraIcon` и
    `preferredControlTintColor`;
  - `ink3` в `placeholderTextColor` ловится по-прежнему.
- `contrast.test.ts` не менялся: список исключений из него убрали ещё на ревью (`009`), так что
  добавлять некуда.
- Правила сборки (раздел «Text colour») манор правит сам при мёрже.

`FormField.tsx` не проходил prettier и до задачи (длинный импорт в первой строке), поэтому формат не трогал.

## Проверки

- `npm run lint` (`--max-warnings 0`) ✔. Скрипта `npm run typecheck` нет, вместо него `npx tsc --noEmit` ✔.
- `npx jest --no-watchman`: 295 наборов, 3753 теста ✔.
- Мутация: в селекторе `inkPlaceholder` заменён на `inkPlaceholderX`. Три директивы пробы перестают
  срабатывать, линт падает. После восстановления проходит.

Дальше по порядку:
1. Перепроверка кода манором.
2. «Да» владельца на мёрж в develop.
3. Скриншоты плейсхолдеров в маноре.
4. «Да» владельца на вид.
5. OTA.

# AURAT-0247-009 — Execute: правки ревью кода (`008`)

Date: 2026-12-12
Застейджено в slave-3 (`git add -A`), не закоммичено.

1. **Белый в моём пузыре — чистый.** `metaMe` в `MessageBubble` и `AttachmentFile`, `labelMe` / `timeMe` и
   `MIC_COLOR.mine` в `AttachmentVoice`: было `hexToRgba(white, 0.75 / 0.9)` → `white`. Заливки (`trackMe`
   0.42, плитка файла 0.2, плитка видео) не тронуты. Белый с прозрачностью на plum (герой сессии, карта дня,
   таро, просмотрщик) — вне задачи, как и веб `.meta { opacity: 0.6 }`.
   Хелпер `src/test-support/white-on-fill.ts` считает `rgba(255, 255, 255, a)`: смешивает с заливкой и берёт
   контраст смеси. Мутация: `metaMe` обратно на 0.75 → «my bubble» падает
   (`"color": "rgba(255, 255, 255, 0.75)"`).
2. **Псевдонимы без повтора hex.** В `theme.ts` над `colors` — `INK3` / `ACCENT` / `TEAL`; `ink3`, `accent`,
   `teal` и псевдонимы (`inkStruck`, `inkDisabled`, `inkDecor`, `spinner`, `onPlumTeal`) ссылаются на них.
   Тесты «псевдоним = базовый» удалены (`contrast.test.ts` — 47 проверок).
3. **Тесты white-on-fill.** `expectWhiteHoldsIn(element)` в test-support (рендер, проверка, unmount); три
   файла — `describe('white holds 4.5:1 on', …)`, без копий `rendered`.

Мелочи: `Colour` → `Color` в идентификаторах (`LABEL_COLOR`, `TRANSPORT_COLOR`, `MIC_COLOR`, `glyphColor`,
`ColorName`, `FILL_ONLY_COLOR`, `COLOR_PROP`, `ProbeColors`; в комментариях британское написание осталось);
у `inkDecor` — «a stand-in glyph» вместо «a placeholder»; `voiceTone({ failed, isMe, playing })`.

`theme.ts` до задачи не проходил prettier — форматировал только свои строки (выравнивание `line` / `line2`
вернул).

## Проверки

`npx tsc --noEmit` ✔, `npm run lint` (с пробой) ✔, `npx jest` — 295 наборов, 3753 теста ✔.

Дальше — перепроверка манора → «да» владельца на мёрж.

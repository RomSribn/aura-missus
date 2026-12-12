# AURAT-0247-008 — Fix: ревью кода манора

Date: 2026-12-12
Манор (сессия «Ответ Apple на апелляцию (2)») — ревью кода; владелец: «да, передай слоту, пункт 1 чини в этой
задаче». Манор перепрогнал lint / tsc / 61 новый тест ✔, 23 места с псевдонимами — по делу.

Правки:
1. Полупрозрачный белый в моём пузыре ниже 4.5 (75% на `accentStrong` — 3.15, 90% — 3.93): `metaMe`
   (`MessageBubble`, `AttachmentFile`), `labelMe` / `timeMe` / `MIC_COLOR.mine` (`AttachmentVoice`) → чистый
   белый; заливки (`trackMe`, плитка видео) не трогать. Хелпер white-on-fill — учить `rgba(255,255,255,a)`
   (смесь с заливкой); мутация: 0.75 в `metaMe` → «my bubble» падает.
2. Псевдонимы повторяют hex — константы `INK3` / `ACCENT` / `TEAL` над `colors`; тесты «псевдоним = базовый»
   удалить.
3. `rendered` скопирован в трёх тестах → `expectWhiteHoldsIn(element)` в test-support; `describe('white holds
   4.5:1 on', …)`.

Мелочи: `Colour` → `Color` в именах (комментарии — как есть); у `inkDecor` «a placeholder» → «a stand-in
glyph»; `voiceTone` — объект вместо трёх булевых.

Веб (`.meta { opacity: 0.6 }`) — не здесь, отдельной задачей.

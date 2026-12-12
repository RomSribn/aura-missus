# AURAT-0247-007 — Execute

Date: 2026-12-12
Ветка `feature/AURAT-0247-app-contrast-palette` (aura-app, slave-3), база `develop` @ `a6f1fc7`. Не закоммичено —
застейджено (`git add -A`), ждёт ревью кода манора и владельца. Только `src/` и `.eslintrc.js` — OTA.

## Что сделано

**Токены** (`src/shared/config/theme.ts`): `ink2` → `#6E665A`; новые `accentInk #B4364B`, `tealStrong #008577`,
`goldInk #7A5A1E`; псевдонимы `inkStruck` / `inkDisabled` / `inkDecor` (= ink3), `spinner` (= accent),
`onPlumTeal` (= teal). У групп — комментарии «текст / под белым / только заливка»; комментарий у
`accentStrong` про «кнопки остаются на accent» снят.

**Линт** (`.eslintrc.js`): `PALETTE_SELECTORS` — `Property` и `JSXAttribute` с ключом
`color | placeholderTextColor | preferredControlTintColor` и потомком
`MemberExpression[object.property.name='colors'][property.name=/^(teal|accent|ink3|accentStrong|tealStrong)$/]`;
дописаны в оба списка `no-restricted-syntax` (корень и i18n-override), ничего не заменено. Проба —
`src/shared/config/palette-lint-probe.tsx` (9 утечек под `-- probe: must stay caught` + чистые строки с
инками и псевдонимами). Мутация: убрать `accentStrong|tealStrong` из селектора → 2 неиспользованные директивы
→ `npm run lint` падает.

**Код** — около 95 файлов в `src/`:
- 209 мест по отчёту линта: `teal` → `tealInk`, `accent` → `accentInk`, `ink3` → `ink2` (текст, иконки,
  плейсхолдеры); спиннеры (8) → `spinner`; иконки-декор (16: шевроны, пустые состояния, заглушки, иконки в
  полях, превью вложения) → `inkDecor`; занятый слот и отключённая отправка → `inkDisabled`; зачёркнутая
  цена в `PriceTag` и старое время в переносе → `inkStruck`; «Live» в герое сессии и «Chat is free» на карте
  дня → `onPlumTeal`; замок телефона, крестик поиска, неактивные табы → `ink2`.
- Под белым → strong: кнопка `primary`, начало `GradientButton`, свой пузырь, выбранные дата / слот (с рамкой
  и тенью), тег длительности, `OffChip`, корешок купона по умолчанию, отправка, кружок воспроизведения
  голосового (их пузырь).
- Вручную: активный таб по умолчанию → `accentInk`; фокус `FormField` / поля отзыва / ячейки OTP →
  `accentInk`; `Pill` teal / accent → инки; `PayNotice` (ошибка / успех); eyebrow купона → `accentInk`;
  комментарий `AuraIcon`.
- Правило 6: вложенные тернарники заменены — `ButtonContent` (таблица `LABEL_COLOUR` по варианту),
  `AttachmentVoice` (`voiceTone` + таблицы цветов + `transportIcon`), `AttachmentFile` (`glyphColour`).
- Без изменений (заливки): точки онлайн, полосы `SessionBanner`, радио, чекбоксы, тумблер, рамки выбора,
  линия зачёркивания `PriceTag`, пагинация, точки «печатает», дорожки прогресса, орбы, тень купона.

**Тесты:**
- `src/shared/config/__tests__/contrast.test.ts` — 52: 5 текстовых × 6 светлых фонов ≥ 4.5; белый на strong;
  белый / gold / `onPlumTeal` на plum и plumDark; фокус ≥ 3; teal / accent / ink3 не держат 4.5 (зачем
  инки); каждый псевдоним = своему базовому.
- `white-on-fill.test.tsx` в трёх слайсах (shared/ui, features/booking, screens/chat-thread), хелпер
  `src/test-support/white-on-fill.ts` (от белого узла вверх до первой заливки или первой остановки
  градиента): primary, gradient, `OffChip`, `DateStrip`, `SlotGrid`, `DurationPicker`, свой пузырь,
  отправка; корешок купона — парой скина (это SVG-прямоугольник рядом с подписью, рисуется после layout).
  Мутация: `primary` обратно на `accent` → тест падает.
- Обновлены ожидания: `SessionMarker` (tealInk / ink2), `offer` (eyebrow купона accentInk),
  `WriteReviewScreen` (счётчик accentInk).

**Правило** — абзац «Text colour» в `.claude/aura-build-rules.md` воркспейса (после правила 6), только он;
чужие незакоммиченные правки файла не тронуты. Коммит — манору.

## Отступления от спеки

- Спиннер истории треда → `ink2` (не `spinner`): он серый, `spinner` перекрасил бы его в коралл; `ink2` —
  обычный цвет без исключения. Спиннер повтора кода (`ResendTimer`) → `tealInk` по той же причине.
- Кнопка «вниз к новым» — не трогал: на teal там только точка-индикатор, белого нет.
- `ThreadDivider` красит одним цветом и подпись, и волоски по бокам — волоски стали темнее (ink2 /
  tealInk вместо ink3 / teal). Отдельный цвет линий не заводил; виден на скриншотах в маноре.
- Иконка на белом кружке в моём голосовом — `accentInk` (была `accent`).

## Проверки

- `npm ci` в слоте (контракты были старые — `APP_PLATFORM_HEADER` не находился).
- `npx tsc --noEmit` ✔; `npm run lint` (`--max-warnings 0`, с пробой) ✔; `npx jest` — 295 наборов,
  3758 тестов ✔.
- Prettier — только по изменённым файлам; отформатированы два, что были чистыми до задачи.

## Дальше

Ревью кода манора → «да» владельца на мёрж → скриншоты до / после в маноре → «да» на вид → OTA. До «да» на
вид — без OTA из `develop`.

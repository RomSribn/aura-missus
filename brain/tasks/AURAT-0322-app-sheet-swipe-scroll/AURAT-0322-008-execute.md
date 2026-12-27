# AURAT-0322-008 — execute

Дата: 2026-12-27. Код в индексе slave-0 (`feature/AURAT-0322-app-sheet-swipe-scroll`), без коммита. Сделано по 005 + 006.

## Код (`src/shared/ui/bottom-sheet/`)

- `BottomSheet.tsx`
  - один путь тяги для всех шторок: `onDrag` = `listPullEvent`, отпускание — `onPullRelease` (бывшие `onListGesture`,
    `onListRelease`); прежний отдельный путь обычной шторки и `waitFor` удалены;
  - тело обычной шторки — `BottomSheetScrollView` под общим `SheetListContext`;
  - касание тела — касание списка только при переполнении (`overflowsRef`, решается в начале касания);
  - тело снова поместилось — прокрутка к верху и `onListGone`;
  - слушатели и `pullFrom` взводятся при каждом открытии любой шторки;
  - подъём на 24 pt (`RUBBER_*`) удалён.
- `BottomSheetLists.tsx`, `drag.ts`, `list-pull.ts` — только комментарии.

## Тесты

- Новый `BottomSheet.body.test.tsx` — случаи 005 и 006 в порядке событий iOS и Android.
- `BottomSheet.test.tsx`: убраны проверки `waitFor` и нативного события у обычной шторки (Jest идёт как iOS, там теперь
  JS-событие); нативный подхват проверяется в новом файле на Android.
- `jest.setup.js`: `PanGestureHandler.prototype.toJSON`. Мок `ScrollView` печатает `simultaneousHandlers`, и
  `JSON.stringify(tree.toJSON())` зацикливался в 10 файлах тестов.
- 12 мутаций, каждую ловит тест. Одна сначала проходила (`overflowsRef` после закрытия), тест добавлен.

Прогон: eslint, tsc и весь Jest — чисто.

## Не проверено

На устройстве не запускалось: это проверка манора после мёржа (списки в 005 и 006), в том числе свайп с поля «Other».
Нативный код и зависимости не тронуты, годится для OTA на Android.

## Дальше

Ревью манора и владельца, затем коммит, мёрж и OTA — по слову владельца.

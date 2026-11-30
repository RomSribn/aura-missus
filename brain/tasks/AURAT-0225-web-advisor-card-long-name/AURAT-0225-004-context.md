# AURAT-0225-004 — context

## Код (ground truth, develop 5fde55d = main на проде)

- `entities/advisor/ui/advisor-tile.module.css` — при поддержке subgrid `.root` —
  `display: grid; grid-template-rows: subgrid` **без** `grid-template-columns`:
  единственная колонка неявная, `auto`. Её минимум = min-content самого широкого ребёнка
  (`.media` / `.body` / `.actions`, у них `min-width: auto`). min-content `.body` —
  имя целиком (`white-space: nowrap`) + gap + `OffChip` (nowrap) или цена (`PriceTag`,
  nowrap, «зачёркнутая + цена/мин» в одну строку). Колонка становится шире самой
  карточки: фото (`width: 100%` области), текст и кнопки вылезают за фон карточки.
- `pages/advisors` и `pages/home`: `.grid` уже `repeat(N, minmax(0, 1fr))`,
  `.grid > li > * { min-width: 0 }` (AURAT-0175) — ячейки сетки не растут, но плитка
  внутри переполняется; у второй колонки переполнение выходит за вьюпорт →
  `scrollWidth` документа > 375 → таб-бар/шапка «обрезаны».
- `.link` — уже `overflow: hidden; text-overflow: ellipsis` (задумано многоточие),
  но в subgrid-ветке до него дело не доходит.
- `AdvisorRow` (список) — `.main { min-width: 0 }`, имя переносится по словам; одно
  длинное слово без пробела не переносится (роль/имя приходят от BFF).
- `PriceTag` (shared) — `inline-flex`, `white-space: nowrap`, без переноса частей.
- Кнопки — `wrap` у `ButtonLink` уже есть (`white-space: normal`, `min-width: 0`).

## Проверка гипотезы

Статическая копия разметки/правил плитки в headless Chrome, iframe 375 px, длинные
строки (hu «Ingyenes csevegés», «/perc»; длинное имя; роль из одного длинного слова):
- до: `scrollWidth` документа 557, дети карточки второй колонки до 557 px;
- с `grid-template-columns: minmax(0, 1fr)` у `.root`, `min-width: 0` детям,
  переносом частей цены и `overflow-wrap: anywhere` у роли: `scrollWidth` 375, всё
  внутри карточек.
(Не dev-сервер и не BFF — файл в scratchpad; живая проверка — в маноре после мёржа.)

## Связанное

AURAT-0175 («advisor tiles hold longer translations») — subgrid-выравнивание строк
плитки; его поведение (кнопки на одном уровне в линии) сохраняется.

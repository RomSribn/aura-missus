# AURAT-0297-010 — Знания из AURAT-0298 вместо заглушек

Дата: 2026-12-18.

## Коммиты в ветке `feature/AURAT-0297-bff-assistant-drafts`

- `d537837` — код ассистента с правками по ревью. Закоммичен по разрешению манора после перепроверки 009.
- `a7e96cb` — файлы знаний и ситуации из `AURAT-0298-003`, brain `47a723f`. Скопированы байт в байт:

  | Артефакт | Файл |
  |---|---|
  | `AURAT-0298-knowledge-rules.txt` | `src/modules/assistant/knowledge/rules.md` |
  | `AURAT-0298-knowledge-style.txt` | `src/modules/assistant/knowledge/style.md` |
  | `AURAT-0298-knowledge-owner-context.txt` | `src/modules/assistant/knowledge/owner-context.md` |
  | `AURAT-0298-knowledge-examples.txt` | `src/modules/assistant/knowledge/examples.md` |
  | `AURAT-0298-eval-situations.json` | `src/modules/assistant/knowledge/eval/situations.json` |

  Тесты обновлены:
  - знания из репозитория загружаются без заглушек;
  - ситуаций ровно 50, все id разные, пометки `stub` нет;
  - `assistantFor` с `provider=claude` на знаниях из репозитория собирает адаптер и не бросает ошибку.

Ветка на origin не отправлена. Missus не закоммичен: шаги ждут закрытия задачи.

## Сверка с движком

- Совпадают:
  - темы, настроения и флаги в примерах — со списками в `assistant.port.ts`;
  - `[your reading here]` — с `PLACEHOLDER`;
  - поле `offerSession`;
  - «nothing to continue» — с текстом факта о сгоревшей пробе.
- Цифры в `owner-context` совпадают с кодом: пробная сессия 3 минуты, полный возврат при отмене за 24 ч и половина
  позже, перенос до 4 ч.
- Все 50 ситуаций собираются в запрос (`toRequest` → `requestText`):
  - языки: en 39, es 3, it 2, по одной pt, pl, de, fr, nl, одна без языка;
  - сессии: 45 без сессии, 1 запланированная, 4 закончившихся;
  - маски не сработали ни на одной строке; `14.08.1994` осталась датой.
- В 70 строках черновиков из примеров `redPhrase` ничего не находит.
- Объём знаний — 32 509 знаков. Версия знаний `f0d6bfad2871`.

## Замечено, не блокирует

- Правила перечисляют слова, из-за которых сервис скрывает черновик, но не все из `red-phrases.ts`. Не названы:
  - evil eye, black magic, bad omen, misfortune;
  - cure, invest in, lottery;
  - before it's too late, time is running out, only today.

  Частично их покрывает раздел о медицине, деньгах и праве. Текст не правил — решать владельцу при вычитке.

## Проверки

- `typecheck`, `lint`, `build` чистые.
- `npm test` — 261 набор, 4353 теста, все зелёные.
- В `dist/modules/assistant/knowledge/` лежат новые файлы.

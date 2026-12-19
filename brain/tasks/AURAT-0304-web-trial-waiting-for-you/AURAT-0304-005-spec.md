# AURAT-0304-005 — Спека: проба ждёт человека и исход `away` (веб)

Статус: **done** — одобрена 2026-12-18 с поправками манора (`006`), принята 2026-12-19 (`013`). Дата: 2026-12-17.
Сервер — `AURAT-0303-005`, контракты `v0.51.0`. Пара в приложении — `AURAT-0305`.

## 1. Контракты

Пин `@aura/contracts` `v0.50.0` → `v0.51.0`, `npm install` (лок), отдельным коммитом (правило 6).

## 2. Кого ждёт проба — одно правило в `entities/session/lib/trial.ts`

`trialWaitingFor(session): 'advisor' | 'you' | null` — `null`, когда отсчёт пошёл (`clockStartedAt` задан);
иначе `'you'` только при `trial.waitingFor === 'you'`; `'advisor'`, `null`, поля нет, неизвестная строка → `'advisor'`
(JSDoc контрактов). Все места ниже читают ожидание только через него.

`LiveSession.trial` становится `{ minutes, waitingFor: 'advisor' | 'you' | null }` вместо `{ minutes, waiting }`
(`null` = минуты идут). Чат (`use-chat-thread`) по-прежнему не продаёт ничего в любом ожидании — полосы продления,
подсказки и цены продления нет и в `you` (Р5, 409 `TRIAL_NOT_STARTED`).

## 3. Плашка в чате (`SessionBanner`)

| Ожидание | Текст под «Free trial» | Справа | `aria-label` ссылки |
|---|---|---|---|
| `advisor` (как сейчас) | Your 3 free minutes start with ‹name›’s first reply | Joining… | Free trial with ‹name›: waiting for the first reply. Open the session. |
| `you` (новое) | **Your 3 free minutes start when you reply** | — (пусто) | **Free trial with ‹name›: your free minutes start when you reply. Open the session.** |

- Без таймера, без полосы, без `endsAt` — как в ожидании советника; иконка `gift`, плам.
- Справа в `you` пусто: «Joining…» — про советника, а он уже ответил. Состояние говорит строка под заголовком.
- Компонент — ранний `return` на каждое ожидание (правило 10), слова — из таблицы в `config` по `waitingFor`.
- Человек ответил → сервер запускает отсчёт (`session.updated`) → обычная плашка с таймером; если советник ушёл —
  снова `advisor` и «Joining…». Ничего не выводим сами — только из `waitingFor`.

## 4. Время от `endsAt` в ожидании — убрать везде

В ожидании (`advisor` или `you`) `endsAt` — потолок ожидания (в `you` — часы). Сейчас его показывают два места:

- `/sessions?id=…` (`session-detail`): «In progress · N min left» и «Open session chat · N min left» → в ожидании
  N = минуты пробы (как пилюля списка чатов). Одна функция `liveMinutesLeft(session, now)` в
  `entities/session/lib/live-session.ts`, её же берёт `liveMinutesByAdvisor` (сейчас там своя копия правила).
- Home, карточка «Now» (`NextSessionCard`): «3 min private chat · 10:02 – 10:02» → в ожидании без диапазона
  времени: «3 min private chat». Решение — в модели страницы, карточка получает готовую строку или `null`.

Новых строк в §4 нет.

## 5. Исход `away` — карточка в чате

`trialAfterFor`: `unanswered` → `again` (как сейчас), **`away` → новый вариант `away`**, прочее → `ended`.
Карточка та же (`TrialAfterCard`), вариант в `TRIAL_AFTER_VARIANTS`:

| | `again` (как сейчас) | `away` (новое) |
|---|---|---|
| Надзаголовок | Free trial | Free trial |
| Заголовок | Your free trial is yours again | Your free trial is yours again |
| Текст | ‹name› couldn’t reply in time. Book your free minutes again whenever you like. | **‹name› replied while you were away. Your free minutes weren’t used — book them again whenever you like.** |
| Кнопка | Start free reading | Start free reading |

Без извинения: советник ответил. Можно ли снова взять пробу — решает кошелёк (`trial`), как после `unanswered`;
кошелёк и цены уже сбрасываются на любом конце пробы (`session-cache`). Второй `away` сервер пишет `no_show` →
вариант `ended`, как сейчас.

## 6. Строки (namespace `session`, 24 языка, правило 9)

| Ключ | en |
|---|---|
| `banner.trial.you_one` / `_other` (+ формы языка) | Your {{count}} free minute starts when you reply / Your {{count}} free minutes start when you reply |
| `banner.trial.labelYou` | Free trial with {{name}}: your free minutes start when you reply. Open the session. |
| `after.away.text` | {{name}} replied while you were away. Your free minutes weren’t used — book them again whenever you like. |

Переводы — без согласования по роду, `{{name}}` стоит отдельно (как в `waiting_*`), регистр продукта языка; плюралы
по правилам языка, как у `waiting_*`. Нативная вычитка не блокирует.

## 7. Тесты (Vitest)

- `trialWaitingFor`: число/`null`/нет поля/`'advisor'`/`'you'`/неизвестная строка/отсчёт пошёл.
- `liveSessionFor` / `liveMinutesLeft`: `you` — без `nearEnd`, `elapsed` 0, минуты = минуты пробы, а не потолок.
- `trialAfterFor`: `away` → `away`; `unanswered` → `again`; `no_show`/`used` → `ended`.
- Экран (`app/__tests__/trial-extension.test.tsx`): `you` — текст «…when you reply», нет «Joining…», нет таймера и
  Extend; `advisor` — как было; `away` — карточка с новым текстом, кнопка, нет «couldn’t reply».
- Детали сессии и Home в `you` — минуты пробы, без диапазона.
- Существующая проверка переводов (`i18n.test.ts`) ловит пустые строки и потерянные `{{name}}`/`{{count}}`.

## 8. Не входит

- Пуш «ждёт человека» — тип B уже показывается (BFF §5).
- Письма после пробы на `away` — BFF.
- `Session.endsAt` в `you` не показываем нигде — отсчёта до закрытия ожидания нет (сервер этого не просил).

## 9. Порядок

Одобрение владельца → код в слоте (lint, typecheck, test, build) → ревью → мёрж в develop по слову владельца →
проверка манора на dev №6–№10 → прод веба только после BFF `0303` на проде, по слову владельца.

## Решения для владельца

1. Справа на плашке `you` — пусто (*рекомендую*) или своё слово («Your turn»).
2. Текст `away` — как в §5 (*рекомендую*) или другой.
3. Убрать время от `endsAt` в ожидании в деталях сессии и на Home (§4) — в этой задаче (*рекомендую*: в `you` там
   было бы «1440 min left» и «10:02 – 10:02»), или отдельно.

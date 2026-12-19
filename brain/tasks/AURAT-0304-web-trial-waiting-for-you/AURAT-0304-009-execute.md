# AURAT-0304-009 — Правки по ревью (`008`), не закоммичены

Дата: 2026-12-18. Всё staged.

1. **Тип из контрактов.** Свой `TrialWait` убран; `trialWaitingFor`, `LiveSession.trial.waitingFor` и
   `TRIAL_WAIT_WORDS … satisfies Record<TrialWaitingFor, …>` — на `TrialWaitingFor` из `@aura/contracts` v0.51.0.
   JSDoc перенесён на функцию.
2. **Одна строка состояния.** `entities/session/ui/session-live-line.tsx` — `SessionLiveLine` (экспорт слайса):
   карточка списка `/sessions` и `HeroStatus` страницы сессии для `active`. `TRIAL_WAIT_WORDS` из public API убран.
   `liveMinutesLeft` снаружи нужен — кнопка «Open session chat · N min left» (`OpenChatLabel`). Ключи
   `session-detail` `hero.live_*` стали мёртвыми — удалены во всех 24 файлах (их переводы совпадали с
   `session` `card.live_*` дословно, проверено скриптом).
3. **Без капслока.** В ожидании строка шапки страницы сессии получает `.eyebrow.sentence` — 13/18 px, без uppercase и
   разрядки (заодно греческие капители).
4. **Переводы.** pl / lt / lv / el `label` и `labelYou` — «… · {{name}}: …» (как et). el без «ο σύμβουλος /
   του συμβούλου»: `waiting_*` — «{{name}} · …», `after.again.text` и `after.away.text` — «{{name}} · η απάντηση …».
   fr `label` — U+00A0 перед «:». Не тронуто (вне блоков задачи): el `after.offer.text` «με τον σύμβουλο {{name}}»,
   `soon.label*` «με {{name}}»; cs / sk / hr / sl «poradce {{name}}» — на заметку.
5. **Home по спеке.** Модель отдаёт `next.timeRange: string | null` (готовый диапазон на языке человека или `null` в
   ожидании); карточка его только ставит.
6. **Тест** страницы сессии — `test.each` по `advisor` и `you`: слова плашки дважды (шапка и карточка списка), в
   шапке — `.sentence`, «Open session chat», нет «min left».

`lint` ✓, `typecheck` ✓, `vitest run` 201 / 3237 ✓, `build` ✓.

Карточку списка `/sessions` (сверх одобренного в `007`) владелец оставил — верная.

## Перепроверка манора и коммиты

Манор перепроверил (19 файлов / 176 тестов по `entities/session`, `widgets/session-detail`, `pages/home`) — пройдено.
Последняя мелочь: bg `label` / `labelYou` «със {{name}}» → «с {{name}}».

Коммиты в ветке (по слову манора «коммить»): `1bc4282` — `@aura/contracts` v0.51.0; `d40a2b9` — код. Missus —
не закоммичен (до закрытия задачи). Мёрж в develop — только по слову владельца.

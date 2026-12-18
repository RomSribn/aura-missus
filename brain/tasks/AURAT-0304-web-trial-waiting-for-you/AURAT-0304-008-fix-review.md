# AURAT-0304-008 — Замечания ревью манора

Дата: 2026-12-18. От манора `manor-1d`; владелец сказал передать всё. **Карточку списка `/sessions` владелец
оставляет** (правка сверх одобренного из `007` — верная).

1. `TrialWait` повторяет контракт → `TrialWaitingFor` из `@aura/contracts` v0.51.0.
2. Строка состояния дважды (`LiveLine` в `session-card`, `HeroStatus` в `session-detail`) → один компонент из
   `entities/session` (`SessionLiveLine`); `TRIAL_WAIT_WORDS` убрать из public API; проверить `liveMinutesLeft`.
3. На странице сессии слова плашки в `.eyebrow` — капслок с разрядкой → в ожидании обычный регистр.
4. Переводы: pl / lt / lv / el `label`, `labelYou` — имя после падежного предлога → «… · {{name}}: …» (как et);
   el — артикль мужского рода у советника (`waiting_*`, `after.*`) → нейтрально; fr `label` — U+00A0 перед «:».
   cs / sk / hr / sl «poradce {{name}}» — на заметку, не блокер.

Мелочи: JSDoc на функцию `trialWaitingFor`; Home — готовая строка из модели (спека §4) или записать осознанно;
тест страницы сессии для `advisor` и `you` через `it.each`.

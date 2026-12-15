# AURAT-0273-009 — Выкатка на прод: проба, гостевая карта, квиз, данные квиза

Date: 2026-12-15 · Манор `manor-1d`.

## Слово владельца

AskUserQuestion манора, дословно: «Да, весь план (Recommended)».

План, который он одобрил:
1. на проде BFF — `TRIAL_SESSION_ENABLED` и новый `TAROT_GUEST_CLAIM_KEY`;
2. BFF develop → main (PR #19);
3. `desk:setup`;
4. проверка BFF;
5. веб develop → main (PR #9);
6. проверка веба.

Terms и Privacy опубликованы и сверены до этого (`008`).

## BFF

- Coolify прода BFF:
  - `TAROT_GUEST_CLAIM_KEY` — новый случайный секрет, 64 символа, не как на dev, нигде не напечатан;
  - `TRIAL_SESSION_ENABLED=true`.
  Оба — runtime, literal. API Coolify не отдаёт значения переменных нашему токену (нет `read:sensitive`).
  Проверка значения — запуск: схема окружения проверяет ключ (≥ 32) при старте.
- PR `RomSribn/aura-bff#19` (develop `a441959` → main), merge → main `e7ce1fc`. Состав: `0272`, `0274`, `0276`.
- Coolify: деплой `e7ce1fc` 12:34:51 → finished 12:37:55 UTC. Контейнер поднят.
- Миграции на проде: `20261214120000_trial_session` и `20261215120000_session_quiz` применены, без отката.
- `desk:setup`:
  - `label free-trial: created`, `paid-session: unchanged`;
  - атрибуты — создан `aura_session_kind`, обновлён `aura_session_status`, 12 без изменений;
  - в очередь встали 2539 синхронизаций разговоров и 775 обновлений контактов.
- Проверка `bff.aura-app.cc`:
  - `GET /v1/tarot/daily/guest` → 200, карта и claim;
  - `GET /v1/advisors/:id/sessions/pricing?trial=1` → в `blocks` блок 3 мин, `trial: true`, `costMinor` 0
    (как на dev).
- Журнал прода после деплоя и `desk:setup`: 218 строк уровня info, warn/error — 0.

## Веб

- PR `RomSribn/aura-web#9` (develop `110a668` → main), merge → main `6f4411f`. Состав: `0238`, `0275`, `0278`, `0277`
  (с плам-шапкой), `0279`.
- Coolify: деплой `6f4411f` 12:39:28 → finished 12:41:45 UTC.
- `web.aura-app.cc`: `/`, `/start`, `/start/result`, `/daily`, `/chats` → 200. В бандле есть:
  «Tick the box above to start.», новая фраза шага карты, «Online · free trial», `assets.aura-app.cc`,
  «Start free reading».
- Квиз гостем в headless Chrome (пиксель Meta заблокирован):
  - шаг знака — `zodiac/aries.webp` загружена, 512;
  - шаг карты — плам-шапка, гостевая карта с прода («Five of Swords»), фраза «Your advisor will see this card…»;
  - брони на проде не делались.

## Дальше

- Приёмка `0238`, `0273`, `0274`, `0275` — слово владельца, затем `wts-release`: веб slave-1, BFF slave-2.
- Реклама на квиз («Клики + считать квиз», `0238` D1) — переключает владелец в Meta.
- Первые настоящие пробы на проде — смотреть журнал и стол.

## Поправка времени

Время деплоев в шагах этого дня взято из Coolify, а Coolify показывает его в UTC+1. Здесь и в `0275-013`,
`0276-005`, `0277-004`, `0278-008`, `0279-009` оно пересчитано в UTC. Контроль — `docker inspect`: прод BFF `e7ce1fc`
стартовал в 12:37:09 UTC.

# AURAT-0244-010 — Правки по ревью кода манора (review-backend)

Date: 2026-12-11. Ревью: манор «Ответ Apple на апелляцию (2)», по поручению владельца. Блокеров нет.

## Что исправлено

1. **`deploy/env/bff.env.example`** — секция «Erased phone fingerprints (AURAT-0244)»:
   - `ERASED_PHONE_HMAC_KEY=` и `ERASED_PHONE_HMAC_KEY_VERSION=1`;
   - комментарий: ≥ 32 символов, свой на каждое окружение, fail-open, смена ключа = новая версия;
   - «Set by: the owner … SSM only».

   README:
   - абзац «The phone fingerprint (AURAT-0244)» в разделе удаления аккаунта;
   - строка в «Develop» об env: эта пара переменных — исключение, без значения сервис стартует.
2. **Порядок миграций с `AURAT-0241`.** На 2026-12-11 в `origin/develop` её миграции нет (последняя —
   `20261207120100_ad_attribution`). Наша `20261211130000_erased_phones` идёт по имени после
   `20261211120000_client_platform`, так что первой мёржится 0241. Если 0244 окажется готовой к мёржу раньше —
   перед мёржем переименовать миграцию в метку позже последней в develop.
3. `erased-phone.query.ts` → **`erased-phone.record.ts`** (и spec): `.query` в этом репозитории — предикат, а это
   запись.
4. `MONTH_MS` → **`RETURNS_WINDOW_DAYS = 30`** (экспорт из `erased-phones.service.ts`). Подпись на странице
   «Удалённые аккаунты» берёт число из неё; поле `returnedLastMonth` → `returnedRecently`.

## Проверка

`lint`, `typecheck`, `build` — чисто; `jest` — 218 наборов, 3381 тест, все зелёные. Всё в индексе.

## Дальше

Коммит в ветку — после «да» владельца. Мёрж в develop — отдельным «да», после того как владелец положит ключ в
Coolify bff-dev и (по п. 2) после мёржа 0241.

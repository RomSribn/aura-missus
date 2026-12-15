# AURAT-0280-011 — Веб: ревью кода манором, мелочи

Date: 2026-12-15 · slave-1.

Манор (aura-app `manor-1d`) провёл ревью кода `010`:
- блокеров нет;
- lint, typecheck и затронутые тесты (145/145, в том числе под `TZ=America/New_York`) у него чистые;
- логика совпадает с `006` + `008` и с опубликованной Privacy (`009`).

Слово владельца (дословно, передано манором): «Мелочи, потом в develop (Recommended)».

## Мелочи и что сделано

1. `applyAdConsent` пишет first touch при старте и для «accepted» со старым (> 90 дней) — оставить, записать как
   намеренное. → Записано в `010`, «Отличие от спеки».
2. `ad-consent.test.ts` — один тест на три случая CompleteRegistration («нет», GPC, Европа). → `test.each`, по одному
   случаю на тест.
3. `ad-region.test.ts` — `sendsGpc` true / false / сигнала нет. → `test.each`.
4. Неровный перенос комментариев. Выровнено:
   - по указанию манора: `use-cookie-settings-link.ts`, `cookie-banner.tsx`, `use-send-ad-attribution.ts`;
   - найдено при сверке: `use-cookie-consent.ts`, `meta-pixel.ts`.

## Проверки

- `npm run lint`, `npm run typecheck` — чисто.
- `npm test` — 181 файл, 2951 тест.
- Тесты рекламы и входа под `TZ=America/New_York` — 636/636.
- prettier — только на изменённые файлы.

## Дальше

Коммит кода в ветку → доклад манору с SHA → мёрж в develop через манора (по слову владельца).
Missus коммитится один раз при закрытии задачи.

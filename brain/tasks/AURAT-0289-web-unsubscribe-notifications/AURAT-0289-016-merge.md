# AURAT-0289-016 — merge: часть 2 в develop

Дата: 2026-12-16. `wts-finish slave-2` запустил мэнор `manor-1d` по одобрению владельца «Влить в
develop (Recommended)».

## Что влито

- Ветка `feature/AURAT-0289-web-unsubscribe-notifications`, коммит `4f82742`: запись согласия на
  рассылку и блок «Email me this offer» в конце пробы.
- Трейл 012–015 — коммит `cfd03ee`.

## Результат

- develop = `3725c1b` (Merge feature/AURAT-0289-web-unsubscribe-notifications), запушен в origin.
- missus master = `ee903a6`.
- Слот остаётся на ветке. develop и master подтянуты в ветку fast-forward.

## Где работает

Только develop / web-dev. На прод — после двух условий:
- BFF `AURAT-0292`: письмо сразу после согласия `trial_end` без часа тишины, шаги 2–3 считаются от
  конца пробы. Спека одобрена, код пишется в слоте BFF.
- Включены письма.

## Дальше

- Проверку на web-dev делает мэнор с владельцем, результат придёт от мэнора.
- Часть 3 (уведомления в браузере) — когда готовы контракты и BFF `AURAT-0290`.

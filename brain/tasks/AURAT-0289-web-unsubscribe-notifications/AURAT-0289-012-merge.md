# AURAT-0289-012 — merge: часть 1 в develop

Дата: 2026-12-16. `wts-finish slave-2` запустил манор `manor-1d`, по одобрению владельца «Влить в develop
(Recommended)».

- Ветка `feature/AURAT-0289-web-unsubscribe-notifications`; коммиты `e0157a8` (`@aura/contracts` v0.48.0) и
  `9faaa9d` (страница `/email/unsubscribe`).
- develop = `b73c0b3` (Merge feature/AURAT-0289-web-unsubscribe-notifications), push в origin.
- missus master = `7c23584`; трейл 001–011 — `910e76b`.
- Это web-dev, не прод.
- Слот остаётся на ветке, develop подтянут в ветку fast-forward.

Живую проверку на web-dev делает манор с владельцем: ссылка из письма №10 → «You're unsubscribed», отзыв
согласия в dev-базе. Результат придёт от манора.

Дальше — часть 2 (согласие на рассылку, 2a + 2b).

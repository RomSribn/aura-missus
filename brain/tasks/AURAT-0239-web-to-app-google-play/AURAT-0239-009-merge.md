# AURAT-0239-009 — Merge

Date: 2026-12-10

- Владелец: «Да, мёрж в develop» (AskUserQuestion в сессии манора и повторно в этой сессии слота).
- Коммиты ветки `feature/AURAT-0239-web-to-app-google-play`: aura-web `7b7323a`, aura-missus `39400f5`.
- `wts-finish slave-2`: aura-web develop `5d04dd2..d29e547` (merge `d29e547`), push в origin ✓;
  aura-missus master `38ebadd` (merge шагов 002–008 и `AURAF-0020-055`), с origin в синхроне.
- Слот остаётся на ветке. Прод (main) не трогали — на него нужно отдельное «да» владельца.

## Дальше

Манор проверяет web-dev: карточка на 390 и на десктопе с эмуляцией Android, ссылка на Play с `referrer`;
по возможности — реальный Android (Chrome, Instagram / Facebook). Затем «Принято» → `approved`,
`wts-release slave-2` — по «да» владельца.

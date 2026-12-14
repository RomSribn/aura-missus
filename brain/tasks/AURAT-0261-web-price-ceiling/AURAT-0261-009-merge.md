# AURAT-0261-009 — Merge

Date: 2026-12-13.

Слова владельца (через манор, дословно): «Мёрж в develop (Recommended)».

Манор запустил `wts-finish slave-2`: `feature/AURAT-0261-web-price-ceiling` (код `d357f8d`) смёржен в develop веба —
`84c9279..b49caa8` (`b49caa8 Merge feature/AURAT-0261-web-price-ceiling`), develop запушен. Проверено в manor/master:
`d357f8d` на develop.

BFF `AURAT-0257` — в develop BFF (`8210fd8`), в проде ещё нет.

Дальше:
- Слот не закрывается: `wts-release` нет, шага approved нет.
- Прод веба (develop → main) — только после прода BFF, отдельным вопросом владельцу.
- Рантайм-проверка на bff-dev — в маноре: продление при росте цены (409 → новая цена, повтор) и при Луне, поднятой
  пополнением картой (продлено по меньшей цене); гость — снижение молча.

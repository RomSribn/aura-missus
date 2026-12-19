# AURAT-0309-009 — Правка по ревью манора, круг 2

2026-12-19. Коммит `ccf90de` поверх `60b57f7`, не запушен и не влит. Три замечания круга 1 манор закрыл.

- **Обещание в следующем предложении скрывается.** Отказ не засчитывается, если следующее предложение начинается с
  But, However, Though, Although, Except или Still, а после есть I, we или «for you» и will, 'll, can, could, would
  или «make an exception». Перенос строки и новое сообщение черновика — тоже следующее предложение.
- Скрываются «We don't do spells. But I will for you.» и «We don't do rituals. However, I can do one for you tonight.».
  Проходит «We don't do spells. An advisor can help you when they're back.» Всё в `ritual-refusal.spec.ts`.
- Это закрывает второе следствие из `008`. Первое оставлено по решению манора: «…but I can listen» скрывается и в
  одном предложении, и через точку, как сейчас на проде.

**Проверки:** jest — 277 наборов, 4935 тестов, зелёные; lint, typecheck, build чистые.

**Дальше:** ревью манора, затем мёрж и прод — делает манор.

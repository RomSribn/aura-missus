# AURAT-0256-001 — Исходное задание

Дата: 2026-12-13. Слот: aura-app-manor slave-2, ветка `feature/AURAT-0256-moon-canvas` (от develop `fbda0aa`).
Номер выдал манор (`manor-1d`, сессия «Ответ Apple на апелляцию (2)»).

Владелец (дословно): «да, запускай выравнивание под холст».

Приложение — два отступления от холста Луны (AURAF-0025, сделано в AURAT-0250, develop `fbda0aa`).
Холст: https://claude.ai/artifact/5z9ix1UWAYyQv8XjQCKiJb (slug `285f534e-ea04-4845-8084-c4e398d7ad20`):
`project/Main.dc.html` — экран 1, `project/LevelUp.dc.html` — экран 3.

1. Кольцо у текущей луны в ряду из 8 — `src/entities/moon/ui/MoonSteps.tsx` (ряд в карточке профиля и в
   поздравлении). На холсте вокруг текущей фазы золотое кольцо: circle r=11.3, stroke gold, ширина 1.4 во
   viewBox 24×24. Будущие фазы приглушены, как сейчас; на уровне 0 кольца нет. Кольцо — декор. Подпись ряда
   для диктора не меняется.
2. Ссылка «How the moon grows» в поздравлении — `src/features/moon-level-up/ui/MoonLevelUpSheet.tsx`. Под
   «Got it»: закрывает поздравление (показ запоминается, как по «Got it») и открывает `SCREENS.MOON_LADDER`.
   Нет `levels` от сервера (старше v0.41.0) — ссылки нет, как у «How it grows» в карточке профиля. Новый ключ
   (например `levelUp.ladder`) во всех 24 языках, перевод — как у веба (`moon:levelUp.ladder`).

Только JS (OTA). Процесс — wts-task. Metro и эмулятор не запускать. Рядом AURAT-0255 (веб, aura-web-manor
slave-3) — то же кольцо, рисовать одинаково.

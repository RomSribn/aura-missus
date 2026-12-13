# AURAT-0250-010 — Правки по ревью манора

Дата: 2026-12-13. Ревью кода манором (review-slave). Владелец: «Да, все». Отступления 1–5 из `009` манор принял.
Правки внесены в индекс slave-1, коммита нет: сначала перепроверка манора, потом слово владельца. Мёрж (`wts-finish`)
делает манор.

## Что изменилось

1. **Продление на сервере без `extension-pricing`** (прод-BFF на контрактах `v0.38.0`, маршрута нет).
   - `features/paid-session/model/use-paid-session.ts`, `readPricing`: если цены продления идущей сессии отвечают
     404 (`NO_EXTENSION_PRICING_STATUS` в `config/constants.ts`), берутся цены брони советника
     (`fetchPricing(advisorId)`) — как было до задачи. Так же сделано на вебе (`withoutExtensionPricing`, AURAT-0251).
   - `expectedCostMinor` по-прежнему уходит с продлением; старый сервер его отбрасывает (`ExtendSessionRequest`
     `v0.38.0` не strict).
   - Если 404 ответят и цены советника, это по-прежнему `notBookable`. Прочие ошибки — `failed`, как раньше.
   - Тест `use-paid-session.test.tsx`: 404 цен продления → цены брони, шторка без ошибки, продление уходит, исход
     `done`.
   - Почему это важно: без этой правки любое обновление по воздуху после мёржа в develop, до прод-релиза BFF,
     сломало бы продление на проде.
2. **Заголовок экрана «How the moon grows»** — общий `StackHeader size="large"` (правило 3, AURAT-0223) вместо
   своей копии из `BackButton` и display-заголовка. Стили `header` / `title` убраны. Теперь заголовок переносится и
   растёт только до `fontScale.chrome`.
3. **`entities/moon/model/moon-level.ts`, `moonKeyOf`:** вместо лишней `isLevelKey` —
   `LOYALTY_LEVEL_KEYS[level - 1] ?? null`. Комментарий теперь говорит о номере уровня: неизвестный — выше тех,
   что знает сборка.

## Проверки

`npx tsc --noEmit` — 0; `npm run lint` (`--max-warnings 0`) — 0; `jest --no-watchman` — 305 наборов, 3890 тестов,
все зелёные.

# AURAT-0263-001 — Initial

Дата: 2026-12-13. Слот: aura-web-manor slave-3, ветка `feature/AURAT-0263-web-moon-no-spent`
(master от develop `84c9279`, missus от `8b05fee`). ID выдал манор (`manor-1d`, счётчик в
aura-app-manor/active-work.md, Reserved IDs).

Владелец (дословно): «так же я бы убрал вообще плашку "spent in the last 30 days, т.к. это может
психологически плохо влиять на пользователя, если он будет думать что потратил очень много. У нас и
так есть на этом же экране инфа за topped up in the 30 days».

От манора: убрать строку «Spent in the last 30 days» с карточки Луны в вебе
(`entities/moon/ui/moon-card.tsx`, `spent30dMinor` в `lib/moon-view.ts`, ключ `card.spent` в 24
языках); «Topped up in the last 30 days» остаётся. Поле `spent30dMinor` в контракте и BFF остаётся —
клиенты просто не показывают. Пара приложения — `AURAT-0262` (aura-app-manor slave-3), формулировки
одинаковые. Правило уровня Луны владелец оставил (2026-12-13): уровень считают пополнения, оплата
сессии картой — тоже пополнение. Если холст показывает строку — записать отступление по решению
владельца.

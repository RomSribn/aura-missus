# AURAT-0304-004 — Контекст

Источники: бриф `001`; BFF `AURAT-0303-005` §1, §4, §10; JSDoc `SessionTrial` / `TRIAL_WAITING_FOR` /
`SESSION_TRIAL_OUTCOMES` в `aura-contracts@v0.51.0 src/session.ts`; код веба develop `1a13d95`.

## Где веб читает ожидание пробы (`clockStartedAt === null`)

- `entities/session/lib/live-session.ts` — `liveSessionFor` → `trial: { minutes, waiting }`; `liveMinutesByAdvisor`
  (пилюля списка чатов) — в ожидании `trial.minutes`, не `endsAt`. ✓ для `you` без правок.
- `entities/session/ui/session-banner.tsx` — плашка ожидания: «Your N free minutes start with ‹name›’s first
  reply» + «Joining…» справа, `aria-label` `banner.trial.label` («waiting for the first reply»).
- `widgets/chat-thread/model/use-chat-thread.ts` — `running` исключает ожидание → в ожидании нет полосы
  продления, подсказки, цены продления. ✓ для `you` без правок (ожидание = `clockStartedAt === null`).
- `features/finish-session` — открывается только из шторки продления → в ожидании недоступен. ✓

## Где веб считает время от `endsAt` и в ожидании ошибётся

- `widgets/session-detail/ui/session-detail.tsx` — `minsLeft(session, now)`: «In progress · N min left» и
  «Open session chat · N min left». В ожидании советника — минуты окна ожидания (≤ 25), в `you` будет ~1440.
- `pages/home/ui/next-session-card.tsx` — `formatTimeRange(startsAt, endsAt)` для идущей сессии: в `you`
  «10:02 – 10:02» (потолок через 24 ч).

## Исход

- `entities/session/lib/trial.ts` `trialAfterFor` — `unanswered` → `again`, всё прочее → `ended`. Значит `away`
  сейчас = «ended» (карточка −50%, если оффер ждёт) — неверно: проба вернулась.
- Карточка `TrialAfterCard` + таблица `config/trial-after.ts`; текст `after.again.text` — «‹name› couldn’t reply in
  time…» (извинение) — для `away` нужен свой текст.
- Кошелёк: `session-cache.ts` сбрасывает `Wallet`/`Pricing` на любом конце пробы — `away` покрыт. ✓
- Пуш «ждёт человека» — тип B, веб уже показывает (`AnnouncementWebPushData`). ✓

## Строки

`session` namespace, 24 файла; плюралы по правилам языка (pl `_few/_many`, ga `_two/_few/_many` …), как у
`waiting_*`.

Противоречий между брифом, спекой BFF и JSDoc нет.

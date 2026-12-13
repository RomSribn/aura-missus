# AURAT-0250-004 — Context

Date: 2026-12-13

## Источники

- Фича `AURAF-0025` (approved), бриф `001`, трейл `AURAT-0248` (`005` спека, `016`–`017`), спека лестницы
  `AURAT-0249-004`, холст `5z9ix1UWAYyQv8XjQCKiJb` (экраны 1–7 прочитаны: Main, Book, LevelUp, AfterOffer, Extend,
  Ladder, Waning).
- Контракты `v0.38.0 → v0.40.0` (diff): `loyalty.ts` (`WalletLoyalty`, `LoyaltyStepDown`, `LoyaltyNextLevel`,
  `WalletChangedPushData`, `LOYALTY_LEVEL_KEYS`), `SESSION_DISCOUNT_KINDS += 'loyalty'`,
  `SessionPriceDiscount.loyaltyLevel`, `SessionPricing.blocks[].extensionDiscount` / `extensionLadderPct`,
  `ExtendSessionRequest.expectedCostMinor`; `v0.39.0` — `AnnouncementPushData`, `PUSH_TAP_ACTIONS` (приложению
  ничего не ломает).
- BFF develop `c6acfaa`: `GET /v1/sessions/:sessionId/extension-pricing`; 409 `SESSION_PRICE_CHANGED` при
  несовпадении `expectedCostMinor`.

## Код приложения (develop `9c9502c`)

- Кошелёк — `entities/wallet/model/wallet-store.ts` (модульный стор; `load` — при входе и после денег; на возврат в
  приложение не перечитывается).
- Скидка брони — `features/booking/lib/block-discount.ts` (`offer` / `campaign` / `credit` / `other`; `loyalty`
  сейчас падает в `other` → «Discount» без процента). Экран брони: `CouponTicket` только для оффера, строка итога
  `book.campaignSave` / `book.save`; `BookedScreen` — `savedOffer` / `savedCampaign`; `QuickBookSheet` в чате.
- Шторка продления — `features/paid-session` (`SessionBlockSheet`, `use-paid-session`): цены из
  `GET /advisors/:id/sessions/pricing` (цены брони), без скидки в карточках; 409 → «сессия кончилась».
- Пуши — `features/push`: фон `background-message-handler.ts` (только `message.new`), каналы `messages` /
  `announcements`, тапы `tapTargetFromData`. Триггеров notifee в коде нет.
- notifee core aar уже несёт `RECEIVE_BOOT_COMPLETED` и `RebootBroadcastReceiver`; триггер без `alarmManager`
  идёт через WorkManager — переживает перезагрузку без правки манифеста. Нативного не нужно → OTA.
- Тема: `goldLight`, `goldInk`, `inkStruck`, `inkDecor`, `plum` есть (`AURAT-0247`).
- Голосовое: `AttachmentVoice.tsx:122` — `const accent = isMe ? white : teal` идёт и в `ProgressRing`, и в дорожку;
  в `AttachmentFile` кольцо — `tealInk`.
- Глоссарий `scripts/i18n/glossary.json` v4: терминов Луны нет. Веб `AURAT-0251` — на шаге 003, переводов Луны
  ещё нет нигде.

## Расхождения

1. **Экран 6 «Как растёт Луна» требует все 8 порогов и процентов, а на проводе их нет**: кошелёк даёт только
   текущий уровень и `next`; doc контрактов — «a client never keeps its own copy of the ladder». Решение — у
   владельца (спека `005`, вопрос 1).
2. **«После оффер-сессии»:** у `Session` нет вида скидки — по сессии не узнать, что она была по офферу. Условие
   строки берётся из кошелька (спека).
3. **Шторка продления на bff-dev:** лестница продлений там включена, `extension-pricing` отдаёт цену уже с
   лестницей. 0250 показывает итог с сервера и чип базы (фаза / кампания); строка лестницы — `AURAT-0252`.

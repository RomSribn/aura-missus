# AURAT-0263-005 — Spec

Тип: задача (без новой фичи), по `AURAF-0025`. Status: draft — ждёт ревью манора и одобрения владельца.

## Что

С `/me` уходит белая карточка «Spent in the last 30 days — $X» под карточкой Луны. Карточка Луны
(фаза, скидка, 8 лун, «$N topped up in the last 30 days», «$N more to …», «holds until …» / убывание,
«How it grows») — без изменений.

## Код (master)

1. `entities/moon/ui/moon-card.tsx` — `MoonCard` теряет обёртку и карточку «Spent»: им становится
   нынешний `MoonState` (уровень 0 / убывает / держится, ранние `return`). JSDoc — без «spent».
   `useTranslation` и `formatUsdMinor` в нём больше не нужны (остальные части файла их держат).
2. `entities/moon/ui/moon-card.module.css` — удалить `.root`, `.spent`, `.spentAmount`.
3. `entities/moon/lib/moon-view.ts` — удалить `MoonView.spent30dMinor` (46) и его заполнение (92).
4. `entities/moon/config/locales/*.ts` (24 файла: en + 23) — удалить ключ `card.spent`.
   `en.ts` JSDoc — та же фраза, что у приложения (`AURAT-0262`), без «sessions are "spent"»: «…the
   level follows what was **topped up** in the last 30 days (as the Top Up button); a session paid by
   card or through the store is a top-up too; a step down is only "wane".»
5. Тесты: `moon-card.test.tsx` — фикстура без `spent30dMinor`, вместо `$41.20` — проверка, что строки
   «Spent in the last 30 days» нет; `moon-view.test.ts` — без `spent30dMinor` (19, 44).
   Фикстуры `WalletLoyalty` в других слайсах не трогаются — поле в контракте.

Не трогается: `@aura/contracts` (`WalletLoyalty.spent30dMinor` остаётся), BFF, правило уровня
(пополнения; оплата сессии картой — тоже пополнение, владелец 2026-12-13).

## Brain (missus)

`AURAF-0025` эта задача не правит. Все правки про «spent» (Профиль, Термины, `spent30dMinor`, строка
отступления от холста в §Дизайн — «`AURAT-0262` приложение, `AURAT-0263` веб») делает `AURAT-0262`
одним изменением — так в missus нет конфликта при любом порядке мёржа (манор, 2026-12-13).

## Проверка

Слот: `npm run lint`, `typecheck`, `test`, `build`. Манор после мёржа: `/me` на bff-dev — под
карточкой Луны нет «Spent…», «topped up in the last 30 days» на месте; на узком так же.

## Ревью манора (2026-12-13)

Пройдено, замечаний нет. ~~По `AURAF-0025`: общий пункт «Профиль: … «Потрачено за последние 30 дней: $X»»
правит эта задача, один раз, со ссылкой на обе (`AURAT-0262` / `AURAT-0263`); приложение (0262) его не
трогает.~~ (отменено поправкой ниже) Ждёт одобрения владельца — манор запросит вместе со спекой 0262.

Поправка манора (2026-12-13, после спеки 0262): `AURAF-0025` не правит эта задача — всё делает 0262
(раздел «Brain» выше переписан); JSDoc `en.ts` — фраза приложения (п.4).

# AURAT-0262-005 — Спека: убрать «Spent in the last 30 days» из Профиля

Date: 2026-12-13. Status: **ревью манора пройдено 2026-12-13 (без замечаний); одобрено владельцем 2026-12-13 (`006`)**. Тип: задача (без новой фичи; правит `AURAF-0025`).
Только JS (`src/`) — годится для OTA; публикации в задаче нет. Контракт тот же, BFF не меняется.

## 1. Профиль

- `screens/profile/ui/ProfileScreen.tsx`: убрать плашку `<View style={styles.spent}>…</View>` и стили `spent`,
  `spentLabel`, `spentAmount`. Обёртка `styles.moon` остаётся ради `marginTop: 14`, `gap: 14` уходит (детей один).
  Импорт `Text` / `fontFace` — оставить, если ими пользуется остальной экран (проверю линтом).
- `screens/profile/model/use-profile.ts`: из `moon` убрать `spentLabel`; комментарий — «The moon level
  (`AURAF-0025`): its card. "How it grows" only when …». `language` в зависимостях `useMemo` уходит (линт
  `exhaustive-deps`), если больше не нужен.

## 2. Переводы

- `entities/moon/config/locales/{en + 23}.ts`: удалить `card.spent` с JSDoc. Тест переводов сверяет ключи с `en` —
  все 24 файла в одном изменении.
- JSDoc namespace в `en.ts`, «Terms (glossary)»: вместо «the level follows what was **topped up** in the last 30
  days (as the Top Up button); money paid for sessions is **spent**» —
  > the level follows what was **topped up** in the last 30 days (as the Top Up button); a session paid by card or
  > through the store is a top-up too.

  И из списка поверхностей ничего не убирать — «the profile card» остаётся. Ту же фразу передаю вебу (`AURAT-0263`)
  через манор, чтобы JSDoc обоих `en` совпали.

## 3. Комментарий в `use-booking-confirm.ts` (`AURAT-0260`)

Было: «…and it moves what the moon card shows: the 30-day spend always, the level after a store payment (a
top-up).» Станет:
> Every booking re-reads the wallet: it may have spent the offer — even one the price shown did not carry, when the
> server booked at its own lower price (`AURAT-0257`) — and a store payment is a top-up, which may raise the moon. The
> offer's invitations and the moon card read the wallet, or the list goes on offering half price to someone who just
> used it.

Поведение (`walletStore.load()` после каждой брони) не меняется.

## 4. Глоссарий — не трогаю (вопрос манору)

Термин `moon-spent` остаётся в `glossary.json` v5. Причины: глоссарий — словарь терминов, а не список строк (слово
«spent» про оплату сессий ещё может понадобиться, напр. в Terms или пушах); правка = `version` 6 → BFF обязан
перекопировать файл для машинного перевода, а задачи BFF нет. Ссылка `web: moon:card.spent` после `AURAT-0263`
поведёт на удалённый ключ — тестов на неё нет, `translate.mjs scan` её только читает. Если манор за чистоту — удаляю
термин, `version` 6, и строка в `AURAF-0023-glossary.md` «v6 — `AURAT-0262`: убран `moon-spent`; BFF перекопирует
при следующей своей задаче».

## 5. Тест

`screens/profile/ui/__tests__/ProfileScreen.test.tsx`: кошелёк с `loyalty` (`spent30dMinor` > 0) → карточка Луны есть
(«… topped up in the last 30 days»), текста «Spent in the last 30 days» и суммы трат нет. Сейчас Луну на Профиле не
проверяет ни один тест — заодно закрывает это.

## 6. Брейн

- `AURAF-0025`, «aura-app и aura-web» → «Профиль»: пункт «Потрачено за последние 30 дней: $X» → зачеркнуть со ссылкой
  «убрано по решению владельца 2026-12-13 (`AURAT-0262` / `AURAT-0263`): сумма трат может давить, а для Луны важно
  пополненное — оно на карточке». §«Термины»: «траты на сессии — «spent»» → удалить; правило: оплата сессии картой
  или через стор — тоже пополнение. Контракт: у `spent30dMinor` пометка «клиенты не показывают (`AURAT-0262`)».
- Отступление от холста: в `AURAF-0025` §«Дизайн» строка «Экран 1 (профиль): белой плашки «Spent in the last 30 days»
  под карточкой Луны нет — решение владельца 2026-12-13 (`AURAT-0262` приложение, `AURAT-0263` веб).» Холст сам не
  правлю (он публичный и общий с вебом) — если манор хочет убрать плашку и с холста, сделаю отдельным шагом по слову.
  С вебом договориться, кто пишет строку в `AURAF-0025` (предлагаю — я, веб ссылается).

## 7. Проверка в слоте

`npm run lint`, `npm run typecheck`, Jest: `ProfileScreen`, `translations`, `glossary`, `moon`, `booking`. Живая
проверка — в маноре после мёржа (Профиль с Луной: под карточкой сразу меню).

## Решения манора (ревью 2026-12-13)

1. Глоссарий не трогаю — v5 остаётся (§4, первый вариант).
2. `AURAF-0025` правлю только я, все пункты про «spent» сразу: Профиль, Термины, `spent30dMinor`, строка-отступление
   в §Дизайн с обеими задачами (`AURAT-0262` приложение, `AURAT-0263` веб). Веб `AURAF-0025` не трогает.
3. Холст не правлю.
4. Фразу JSDoc манор передаёт вебу дословно.

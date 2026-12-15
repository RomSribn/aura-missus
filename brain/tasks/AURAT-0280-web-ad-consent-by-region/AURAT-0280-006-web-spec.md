# AURAT-0280-006 — Веб, фаза 1: спека

Date: 2026-12-15 · slave-1 · Status: **draft, ждёт одобрения владельца**.

Основа: решение `001` и раздел «Что должно быть правдой в коде» из `002`. Фаза 2 (контракты, BFF) сюда не входит.

## 1. Три состояния измерения вместо одного выбора

Сейчас всё решает одно: есть ли «accepted». Будет одно состояние на странице, `adMeasurement()` / `useAdMeasurement()`
в `shared/model/ad-consent.ts`:

| Состояние | Когда | Что происходит |
|---|---|---|
| `on` | выбор «accepted» в силе — **или** выбора нет, регион «opt-out» и нет GPC | пиксель, PageView, first touch, cookies Meta |
| `off` | выбор «rejected» в силе — **или** выбора нет, регион «opt-out» и браузер шлёт GPC | ничего не хранится, пиксель не грузится |
| `ask` | выбора нет и регион «спросить сначала» | баннер; до выбора ничего не хранится (как сейчас) |

Порядок: выбор в силе → регион → GPC. Сделанный выбор сильнее и региона, и сигнала («Accept» = `on` и при GPC).

Дополнительно поле «основание»: `consent` (есть выбор) или `default` (выбора нет). Оно нужно для CompleteRegistration
(п. 6) и для фазы 2.

## 2. Регион — по часовому поясу

- Пояс: `Intl.DateTimeFormat().resolvedOptions().timeZone`. Без запросов и без IP, читается один раз на загрузку.
- Списки — в `shared/config/ad-region.ts`, это единственный источник. Чистая функция `asksFirst(timeZone)` лежит в
  `shared/lib`. Списки дословно из `001`:
  - **префиксы:** `Europe/`, `Atlantic/`, `Etc/`;
  - **пояса:** `Africa/Ceuta`, `Asia/Nicosia`, `Asia/Famagusta`, `Arctic/Longyearbyen`, `Indian/Reunion`,
    `Indian/Mayotte`, `America/Guadeloupe`, `America/Martinique`, `America/Cayenne`, `America/Marigot`;
  - **устаревшие псевдонимы:** `GB`, `GB-Eire`, `Eire`, `WET`, `CET`, `MET`, `EET`, `Iceland`, `Poland`, `Portugal`,
    `Turkey`, `W-SU`;
  - **неясный пояс:** `UTC`, `UCT`, `GMT`, `Universal`, `Zulu`, `Greenwich`, пустой пояс, ошибка `Intl`.
- Любой другой пояс — регион «opt-out»: США, Канада, Латинская Америка, Азия и остальные.
- Тест проверяет таблицу: пояса Европы, части ЕС вне Европы, псевдонимы и неясные пояса дают «спросить»;
  `America/New_York`, `America/Los_Angeles`, `America/Toronto`, `Asia/Tokyo`, `Australia/Sydney` дают «opt-out».

## 3. GPC

`navigator.globalPrivacyControl === true` (тип объявлен у нас: в `lib.dom` его нет). Сигнал работает как
выключение **без записи выбора**. Сигнал пропал — снова `on`. Проверяется только при отсутствии выбора.

## 4. Что меняется в поведении

- **Старт страницы (`startAdMeasurement`):**
  - `on`: пиксель стартует. Для `default` first touch пишется сразу, если его ещё нет (90 дней). Click cookie
    из `fbclid` — как сейчас.
  - `off` или `ask`: first touch и cookies Meta стираются. Это идемпотентно и закрывает два случая: браузер
    включил GPC; человек из США приехал в Европу без выбора. Так верна фраза «until you choose, nothing is stored».
- **PageView** (`useAdPageViews`) — при `on`, а не только при «accepted».
- **Баннер** — только при `ask`. Вне Европы его нет.
- **«Cookie settings»:**
  - тумблер показывает действующее состояние: вне Европы без выбора — «вкл.», при GPC — «выкл.»;
  - «Save choices» с выключенным тумблером — это «rejected», последствия как сейчас: `revokePixel`, стирание first
    touch и cookies Meta, вошедшему — отправка на сервер;
  - «Save choices» с включённым тумблером записывает «accepted», **кроме одного случая**: выбора нет и включено
    по умолчанию. Тогда ничего не пишется, человек остаётся в `default`. Так нажатие Save без изменений не превращается
    в «согласие» и не запускает регистрацию на сервере (п. 6, остаточный риск);
  - включение при GPC — это «accepted», явный выбор сильнее сигнала.
- **Срок выбора (`isCurrent`):**
  - в регионе «спросить» — как сейчас: 12 месяцев или до новой версии текста;
  - в регионе «opt-out» «rejected» не истекает и не сбрасывается сменой версии; «accepted» — как сейчас (по
    истечении он и так становится `default` = вкл.).
- **Сервер** в фазе 1 не меняется: `adAttribution()` без выбора отдаёт null. Вход и старт оплаты картой без выбора
  ничего в BFF не несут. «Rejected» уходит как сейчас.
- **InitiateCheckout / Purchase** из браузера уходят при `on`, `eventId = paymentId`. Код уже работает так:
  `trackPixel` молчит, пока пиксель не запущен. Серверной копии в `default` нет, поэтому дубля нет.

## 5. Тексты

Новых строк нет, баннер и шторка (`ads-v1`) не меняются, пины не трогаются. Обновляются только комментарии в коде:
сейчас там «banner for everyone, nothing before Accept».

## 6. CompleteRegistration в фазе 1 — ответ координатору

**Да, можно, и это просто.** Нужно около 20 строк, сервер и контракт не меняются.

- **Как:**
  - `confirmSignInCode` возвращает `{ newAccount }` по `getAdditionalUserInfo(credential)?.isNewUser` из ответа
    Firebase на вход;
  - шаг кода (`use-code-step`) после входа вызывает `adRegistered(newAccount)` из `shared/model/ad-consent`;
  - событие уходит, только если `newAccount`, состояние `on` и основание `default`:
    `trackPixel('CompleteRegistration', { eventId: crypto.randomUUID() })`;
  - при «accepted» путь прежний: `eventId` от BFF. Браузер свой не шлёт.
- **Почему дубля с CAPI нет:**
  - в `default` веб ничего не шлёт в `POST /v1/me/ad-attribution` (`adAttribution()` = null);
  - BFF засчитывает регистрацию только в `record()` при `accepted`, а `deliver()` любого CAPI-события требует
    последнее решение `ACCEPTED`. Серверной копии нет.
- **Оговорки:**
  1. «Новый» — это новый аккаунт Firebase. BFF считает иначе: пользователь BFF создан не больше часа назад. Расходятся
     они только в одном случае: аккаунт создан в приложении меньше часа назад и потом вошли на вебе. Тогда браузер
     регистрацию не шлёт. Это пренебрежимо.
  2. **Остаточный риск двойного счёта.** Человек вне Европы зарегистрировался в `default` (событие X из браузера), а
     в течение часа выключил измерение и снова включил («accepted»). BFF засчитает регистрацию ещё раз (Y): у Meta
     будут X и Y с разными id. Это редкий путь из двух явных действий; п. 4 («Save» без изменений ничего не
     пишет) закрывает частый вариант. Мы принимаем этот риск.
  3. У браузерного события нет серверной пары: IP, хеш телефона и UA с сервера не придут, качество совпадения ниже.
     Это лучше, чем ничего до фазы 2.
  4. **Фаза 2:** BFF сам засчитывает регистрацию в `default` и отдаёт свой `eventId`. Браузерный путь со своим id
     удаляется. Запишу это в `007`/`execute` как условие фазы 2.

## 7. Файлы (план)

- `shared/config/ad-region.ts` (новый) — списки.
- `shared/lib/browser/ad-region.ts` (новый) — `asksFirst`, чтение пояса и GPC.
- `shared/model/ad-consent.ts` — состояние, основание, старт, срок выбора, `adRegistered`.
- `shared/api/firebase.ts` — `confirmSignInCode` возвращает `{ newAccount }`.
- `app/ad-measurement/start-ad-measurement.ts`, `use-ad-page-views.ts`.
- `features/cookie-consent/model/use-cookie-consent.ts` и комментарии в `ui/`.
- `features/auth-by-phone/model/use-code-step.ts`.
- Тесты:
  - новые: таблица регионов; состояния × GPC × выбор; старт в `default` пишет first touch; `off`/`ask` стирают;
    «rejected» вне Европы не истекает; Save без изменений ничего не пишет; CompleteRegistration — только `default` и
    новый аккаунт;
  - старые получают регион «Европа» явно.
- Проверка: `npm run lint`, `typecheck`, `test`, `build`.

## 8. Проверка в маноре после мёржа (не в слоте)

- На web-dev с поясом `America/New_York` баннера нет, `fbevents.js` грузится, на Home уходит PageView, в
  `localStorage` есть `aura.first-touch`.
- С `Europe/Berlin` баннер есть, до выбора нет ни пикселя, ни записей.
- С GPC (Brave или флаг) пикселя нет.
- Выключение в «Cookie settings» вне Европы: пиксель стоп, cookies и first touch стёрты.

Merge в develop и прод — только через координатора и после публикации Privacy (`002`).

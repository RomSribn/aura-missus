# AURAT-0280-010 — Веб, фаза 1: код

Date: 2026-12-15 · slave-1 · ветка `feature/AURAT-0280-web-ad-consent-by-region` (от develop `110a668`).
Не закоммичено — застейджено на ревью владельца.

## Что сделано (по `006` с правкой `008`)

- **Регион.**
  - `shared/config/ad-region.ts` (новый) — списки из `001`:
    - префиксы `Europe/`, `Atlantic/`, `Etc/`;
    - пояса частей ЕС вне Европы;
    - старые псевдонимы;
    - неясные пояса `UTC`, `UCT`, `GMT`, `Universal`, `Zulu`, `Greenwich`.
  - `shared/lib/browser/ad-region.ts` (новый):
    - `asksFirst(timeZone)`: пустой или неизвестный пояс — «спросить»;
    - `sendsGpc()`: `navigator.globalPrivacyControl === true`, тип объявлен у нас.
  - Пояс берётся из готового `deviceTimeZone()` (`shared/lib/time/time-zone.ts`).
- **`shared/model/ad-consent.ts`:**
  - `useAdMeasurement()` → `on` / `off` / `ask`. Порядок: выбор в силе → регион → GPC.
  - `isCurrent`: «rejected» вне региона «спросить» не истекает и не сбрасывается версией. В Европе — как было.
  - `applyAdConsent()`:
    - при `on` пишет landing как first touch (если нет живого), ставит click cookie, стартует пиксель;
    - при `off` / `ask` стирает first touch и cookies Meta.
  - `decideAdConsent('rejected')` → `revokePixel` + стирание (как было).
  - `adRegistered(newAccount)` — CompleteRegistration из браузера. Условия: новый аккаунт и `on` без выбора;
    id — `randomUuid()` (правка манора).
  - `adAttribution()` не менялся: без выбора — null, сервер в фазе 1 ничего не узнаёт.
- **`shared/api/firebase.ts`:** `confirmSignInCode` → `{ newAccount }` по
  `getAdditionalUserInfo(credential)?.isNewUser`. Шаг кода (`features/auth-by-phone/model/use-code-step.ts`) зовёт
  `adRegistered(newAccount)` после входа.
- **Баннер и шторка (`features/cookie-consent/model/use-cookie-consent.ts`):**
  - баннер показывается только при `ask`;
  - тумблер показывает действующее состояние;
  - Save с выключенным тумблером — «rejected»;
  - Save с включённым тумблером в `default` без выбора ничего не пишет.
- **PageView (`app/ad-measurement/use-ad-page-views.ts`)** — при `on`.
- **Комментарии обновлены:** start, cookie-settings-link, баннер, шторка, `ad-events`, `meta-pixel`,
  `use-send-ad-attribution`.
- **Строк нет**, `ads-v1` и пины не тронуты.

## Отличие от спеки

- «Основание» (`consent` / `default`) не стало экспортируемым полем. Это внутренний `onByDefault()`, нужен только
  `adRegistered`. В фазе 2 он станет полем, когда появится в контракте.
- **Намеренно** (замечание манора, `011`): `applyAdConsent()` пишет first touch при старте страницы при любом `on` —
  и при «accepted», если прежний first touch старше 90 дней (раньше — только в момент «Accept»). Безвредно и сходится
  с Privacy («keeps where your first visit came from … for 90 days»).

## Тесты

- **Новые:**
  - `shared/lib/__tests__/ad-region.test.ts` — таблица поясов и GPC;
  - в `shared/model/__tests__/ad-consent.test.ts` — вне Европы:
    - старт пишет first touch и стартует пиксель, `adAttribution()` = null;
    - первый first touch не перезаписывается;
    - GPC стирает и не стартует;
    - «Accept» сильнее GPC;
    - выключение = «rejected» со стиранием;
    - «rejected» не истекает (в Европе истекает);
    - Европа без выбора стирает оставшееся;
    - CompleteRegistration: новый аккаунт в `default` — свой UUID; старый, «accepted», GPC, «rejected», Европа —
      ничего;
  - в `app/__tests__/ad-measurement.test.tsx` — вне Европы:
    - баннера нет, PageView с первого визита;
    - тумблер «вкл.», Save без изменений ничего не пишет;
    - выключение → «rejected», дальше без PageView;
    - GPC → тумблер «выкл.», без PageView;
  - `auth-dialog.test.tsx` — вход передаёт `newAccount` в `adRegistered`;
  - `firebase-sign-in.test.ts` — `{ newAccount }` из `isNewUser`.
- **Старые тесты** получили регион явно (Европа), моки `confirmSignInCode` — `{ newAccount: false }`.

## Проверки

- `npm run lint` — чисто.
- `npm run typecheck` — чисто.
- `npm test` — 181 файл, 2947 тестов. Прогнано также под `TZ=America/New_York` и `TZ=UTC`: тот же результат,
  от пояса машины ничего не зависит.
- `npm run build` — ок.

## Не в слоте (манор после мёржа, `006` §8 + `008`)

- web-dev с поясом `America/New_York`, `Europe/Berlin` и GPC — через CDP.
- Events Manager: «Automatic advanced matching» выключен, в Test events у PageView нет полей формы.

## Дальше

Privacy под W2 опубликована и сверена манором (`009-privacy-published`, missus master `01747da`) — зависимость
выкатки от публикации снята. Остаётся: ревью владельца в IDE → коммит в ветку → ревью манора → слово владельца на
merge (через манора).

# AURAT-0242-007 — Spec v2: заголовок `X-Aura-Platform` в каждом HTTP-запросе к BFF

Date: 2026-12-11 · Status: **draft** — манор одобрил (`006`), ждёт владельца · Заменяет `005` целиком.

## 1. Контракт

`@aura/contracts` `v0.35.0` → **`v0.38.0`** (`package.json` + `package-lock.json`). Имя и значения — только из
контракта: `APP_PLATFORM_HEADER`, `AppPlatform`.

**0.36–0.38 приложение не задевают** (README контрактов + `git diff v0.35.0 v0.38.0 -- src`): новые
`ad-attribution.ts` и `ConversationSummary` / `ConversationsResponse` (0.37) приложение не использует;
`card-top-up` получил только необязательное поле **запроса** `adAttribution`; `device.ts` — наш заголовок.
Ни одна схема ответа, которую парсит приложение, не изменилась.

## 2. Одно место, которое знает заголовки BFF — `shared/api/bff/bff-headers.ts`

```ts
// Проверяется один раз, при загрузке модуля.
const platform = AppPlatform.safeParse(Platform.OS);
if (!platform.success && __DEV__) {
  console.warn('…платформа вне контракта, заголовок не ставится');
}
const PLATFORM_HEADERS = platform.success ? { [APP_PLATFORM_HEADER]: platform.data } : {};

/** Заголовки каждого запроса к BFF: платформа (если она из контракта), токен — если есть. */
export const bffHeaders = (token: string | null): Record<string, string> => ({
  ...PLATFORM_HEADERS,
  ...(token ? { Authorization: `Bearer ${token}` } : {}),
});
```

- `safeParse`: заголовок — справка для поддержки и аналитики. Платформа вне контракта → запрос уходит **без**
  заголовка (для BFF это «неизвестно», штатный путь) и не падает. Платформа в логе не персональна.
- Экспорт из `@/shared` — только `bffHeaders` (нужен `ProfileAvatar`).

## 3. Все пути к BFF (grep `BFF_HTTP_URL` / `BFF_WS_URL` / `fetch(` / `uri` / `Linking` / WebView по `src/`)

| Путь | Где | Решение |
|---|---|---|
| JSON — `bffRequest`, `bffPublicRequest`, все `*-api.ts` (RTK Query нет) | `shared/api/bff/http-client.ts` `performRequest` | **ставим** |
| Загрузка файла (вложения, аватар) | `shared/api/bff/upload.ts` | **ставим** |
| Скачивание вложения в кэш | `shared/api/bff/attachment-cache.ts` | **ставим** |
| Аватар профиля `<Image headers>` (`/v1/avatars/:id`) | `entities/user/ui/ProfileAvatar.tsx` | **ставим** — вместо `Authorization`, собранного в ui (правило 4) |
| Сокет `/ws` | `shared/api/bff/ws-client.ts` | не нужно — BFF на сокете платформу не читает («Не входит» `0241`) |
| Картинки, видео, голос вложений в треде | `AttachmentImage` / `ImageViewer` / `AttachmentVideo` / `AttachmentVoice` | не нужно — локальный файл из кэша, скачанный путём выше |
| Портреты советников `advisor.avatarUrl` (`Avatar`, ~12 экранов) | — | не нужно — адрес хранилища (`ADVISOR_ASSETS_BASE_URL`), не BFF |
| Сезонные картинки, глифы билета (`Image.prefetch`, `TicketShell`) | `entities/campaign` | не нужно — `CAMPAIGN_ASSETS_BASE_URL`, не BFF |
| `Linking.openURL` | `shared/lib/open-url.ts` (условия, приватность), `features/push/lib/store-review.ts` (стор) | не нужно — браузер и стор, не BFF |
| WebView, FastImage, другие `fetch` | — | нет в `src/` |
| OTA-сервер, Firebase | — | не BFF, не трогаем |

## 4. Тесты

- `bff-headers.test.ts`: `ios` и `android` → заголовок с этим значением; платформа вне контракта (`web`) →
  заголовка нет, функция не бросает; `Authorization` — только с токеном.
- Тесты путей (`http-client` — и публичный запрос без токена, `upload`, `attachment-cache`): заголовок уходит.
- Гейт слота: `lint`, `typecheck`, **полный** `jest`.

## 5. Выкатка

- OTA Android (`npm run ota:<target>` после мёржа, с коммита на `origin/develop`) — без сборки для стора: `src/`
  + JS-пакет без нативного кода; `fingerprint.json` и `nativeVersion` не меняются. iOS — со следующей сборкой.
- Порядок с BFF не важен: старый BFF заголовок игнорирует, новый понимает сборки без него.

## Не входит

Версия приложения и другие заголовки (решение `0241`) · платформа на сокете `/ws` · веб.

# AURAT-0242-005 — Spec: заголовок `X-Aura-Platform` в каждом HTTP-запросе к BFF

Date: 2026-12-11 · Status: **draft** — манору, потом владельцу · Тип: задача (фича не нужна).

## 1. Контракт

`@aura/contracts` `v0.35.0` → **`v0.38.0`** (`package.json` + `package-lock.json`, `npm install` пакета).
Изменения 0.36–0.38 аддитивные. Имя и значения — только из контракта: `APP_PLATFORM_HEADER`, `AppPlatform`.

## 2. Одно место, которое знает заголовки BFF

Новый файл `shared/api/bff/bff-headers.ts`:

```ts
/** Платформа этой сборки — `Platform.OS` как есть (AURAT-0241 §1). Проверена контрактом при старте. */
const APP_PLATFORM: AppPlatform = AppPlatform.parse(Platform.OS);

/** Заголовки каждого запроса к BFF: платформа всегда, токен — если есть. */
export const bffHeaders = (token: string | null): Record<string, string> => ({
  [APP_PLATFORM_HEADER]: APP_PLATFORM,
  ...(token ? { Authorization: `Bearer ${token}` } : {}),
});
```

- `parse`, а не приведение типа: `Platform.OS` в типах RN — ещё `web` / `windows` / `macos`; на телефоне всегда
  `android` / `ios`. Другая платформа упадёт сразу и громко, а не пошлёт мусор, который BFF молча отбросит.
- Экспорт из `@/shared` — только `bffHeaders` (для `ProfileAvatar`).

## 3. Кто им пользуется

| Путь | Правка |
|---|---|
| `http-client.ts` `performRequest` (все JSON, публичные тоже) | `headers: { Accept, ...bffHeaders(token), Content-Type? }` |
| `upload.ts` `send` | `{ Accept, ...bffHeaders(token) }` |
| `attachment-cache.ts` скачивание | `headers: bffHeaders(token)` |
| `ProfileAvatar.tsx` `<Image>` | `headers: bffHeaders(token)` вместо собранного в ui `Authorization` |
| `ws-client.ts` `/ws` | **не трогаем**: BFF платформу на сокете не читает («Не входит» `0241`) |

## 4. Тесты

- `bff-headers.test.ts`: платформа есть всегда (`ios` под Jest и `android` при подменённом `Platform.OS`),
  `Authorization` — только с токеном.
- Существующие тесты путей (`http-client`, `upload`, `attachment-cache`) — проверка, что заголовок уходит
  (публичный запрос без токена — тоже).
- Гейт слота: `lint`, `typecheck`, `jest`.

## 5. Выкатка

- OTA Android (`npm run ota:<target>` после мёржа, с коммита на `origin/develop`) — без сборки для стора: `src/`
  + JS-пакет без нативного кода; `fingerprint.json` и `nativeVersion` не меняются. iOS — со следующей сборкой.
- Порядок с BFF не важен: старый BFF заголовок игнорирует, новый понимает сборки без него.

## Не входит

- Версия приложения и другие заголовки (решение `0241`).
- Платформа на сокете `/ws`.
- Веб.

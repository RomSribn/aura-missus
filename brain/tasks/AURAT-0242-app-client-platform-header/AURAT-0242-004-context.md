# AURAT-0242-004 — Context

Date: 2026-12-11.

## Спека BFF (`AURAT-0241-007` §1, §2, «Не входит»)

- Заголовок читает `FirebaseAuthGuard` (глобальный) → `AuthUser.platform`; значит, его видит **любой** HTTP-маршрут
  BFF, в том числе загрузки, скачивание вложений и аватар. Регистр значения не важен; мусор → «неизвестно».
- Веб заголовок не шлёт (узнаётся по `Origin`). CORS не меняется.
- «Не входит»: платформа на сокете `/ws` — BFF её там не читает.

## Контракты

- `v0.38.0` опубликован (`AURAT-0241-015`). Приложение на `v0.35.0`. Между ними только аддитивное:
  `ad-attribution.ts` (0.36, веб), `card-top-up.ts` (0.36), `chat.ts` (0.37, список разговоров), `device.ts`
  (0.38, наш заголовок). Перепин ничего не ломает; пакет без нативного кода → OTA.

## Пути приложения к BFF (код, `slave-2`)

| Путь | Где | Как шлёт заголовки |
|---|---|---|
| JSON (`bffRequest`, `bffPublicRequest`, все `*-api.ts`) | `shared/api/bff/http-client.ts` `performRequest` | `fetch`, свой объект `headers` |
| Загрузка файла (вложения, аватар) | `shared/api/bff/upload.ts` `send` | `ReactNativeBlobUtil.fetch`, свой объект |
| Скачивание вложения | `shared/api/bff/attachment-cache.ts` | `downloadFile` (react-native-fs), свой объект |
| Аватар профиля | `entities/user/ui/ProfileAvatar.tsx` | `<Image source={{ uri, headers }}>` — Authorization собран прямо в ui |
| Сокет `/ws` | `shared/api/bff/ws-client.ts` | `new WebSocket(url?token=…)`, заголовков нет |

RTK Query в приложении нет — все JSON-запросы идут через `performRequest`. Портреты советников и сезонные
картинки (`Image.prefetch`) — публичные адреса из ответов BFF, не маршруты BFF с гардом. Firebase и OTA-сервер —
не BFF.

## Правила

- OTA (aura-build-rules): изменение под `src/` + JS-зависимость без нативного кода → OTA; fingerprint не трогается.
  Правило данных не задето (ничего не хранится).
- Translations: строк для людей нет.
- Hard rule 3/4: Authorization в `ProfileAvatar` собран в ui — заодно уходит в shared-хелпер.

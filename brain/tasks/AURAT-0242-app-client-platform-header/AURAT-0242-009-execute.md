# AURAT-0242-009 — Execute

Date: 2026-12-11 · `slave-2`, ветка `feature/AURAT-0242-app-client-platform-header`. Код по `007`, застейджен,
**не закоммичен** (ждёт ревью манора и «да» владельца).

## Файлы

| Файл | Что |
|---|---|
| `package.json`, `package-lock.json` | `@aura/contracts` `v0.35.0` → `v0.38.0` |
| `src/shared/api/bff/bff-headers.ts` (новый) | `bffHeaders(token)`: `AppPlatform.safeParse(Platform.OS)` один раз при загрузке; вне контракта — без заголовка + один `console.warn` в `__DEV__`; `Authorization` — только с токеном |
| `src/shared/api/bff/http-client.ts` | `performRequest` → `...bffHeaders(token)` (все JSON, публичные тоже) |
| `src/shared/api/bff/upload.ts` | `...bffHeaders(token)` |
| `src/shared/api/bff/attachment-cache.ts` | `headers: bffHeaders(token)` |
| `src/shared/api/bff/index.ts`, `src/shared/index.ts` | экспорт `bffHeaders` |
| `src/entities/user/ui/ProfileAvatar.tsx` | `headers: bffHeaders(token)` вместо `Authorization`, собранного в ui; вложенный тернарник `source` разобран на два плоских (правило 6 — строку задача трогает); prettier переформатировал `style` у `View` |
| `__tests__/bff-headers.test.ts` (новый) | `android` / `ios` как есть; токен только когда есть; `web` → без заголовка, не бросает, предупреждение одно |
| `__tests__/http-client.test.ts` | заголовок на обычном и публичном (без токена) запросе |
| `__tests__/upload.test.ts`, `__tests__/attachment-cache.test.ts`, `entities/user/ui/__tests__/ProfileAvatar.test.tsx` | заголовок уходит |

## Гейт

- `tsc --noEmit` — чисто; `npm run lint` (`--max-warnings 0`) — чисто; prettier по изменённым — чисто.
- **Полный jest**: 291 набор / 3697 тестов — всё зелёное.
- `npx hot-updater fingerprint create` → «fingerprint.json is up to date» — native fingerprint не сдвинулся,
  выход **OTA** подтверждён; `nativeVersion` не трогается.

## Решения по ходу

- Тест платформы грузит модуль в `jest.isolateModules` и подменяет `Platform.OS` у той же изолированной копии
  `react-native` (иначе модуль видит общий `ios`).

Дальше: ревью манора → «да» владельца на коммит → `wts-finish` по отдельному «да» → OTA Android.

# AURAT-0324-010 — Шаг 3 сделан: четыре правила в Cloudflare

Дата: 2026-12-27. Слова владельца: «давай те 4 правила» — в ответ на таблицу правил и пояснение, что для bff пропускаются
проверка браузера и готовый набор Cloudflare. Создал манор через Chrome владельца. Облако не включалось.

| № | Тип и название | Для кого | Что стоит |
|---|---|---|---|
| 1 | Configuration Rule «Our server: strict TLS, no rewrites», порядок 1 | `bff`, `bff-dev`, `web`, `web-dev` | SSL — Strict; Automatic HTTPS Rewrites, Browser Integrity Check, Email Obfuscation, Rocket Loader — Off; Disable RUM |
| 2 | Configuration Rule «BFF: never Under Attack», порядок 2 | `bff`, `bff-dev` | I'm Under Attack — Off (в списке показан как Security level) |
| 3 | Cache Rule «Our server: never cache» | `bff`, `bff-dev`, `web`, `web-dev` | Bypass cache; Browser TTL — Respect origin TTL |
| 4 | Custom rule «BFF: skip managed rules», 1 из 5 | `bff`, `bff-dev` | Skip → All managed rules, журнал включён |

Условие — точное имя хоста, например `(http.host in {"bff.aura-app.cc" "bff-dev.aura-app.cc"})`.

## Что показала панель

- Поле Browser TTL при Bypass cache есть; по умолчанию в нём Bypass. Пункт All managed rules на Free есть. Оба сомнения из `009`
  сняты, но `no-cache` на web-dev всё равно проверяем на шаге 4.
- **SSL в новом правиле по умолчанию Off.** Если правило 1 пересоздавать, менять это первым.

## Проверка после

- Правило 1 манор открыл после сохранения ещё раз: всё на месте.
- `bff`, `bff-dev`, `web`, `web-dev` отвечают 200 напрямую, без `cf-ray`, `Cache-Control` прежний. `aura-app.cc` и `assets` — через
  Cloudflare, как и были.
- Как правила работают, не проверено: они начнут действовать только с оранжевым облаком (шаг 4).

## Дальше

- Минимальная версия TLS не менялась: владелец просил только четыре правила.
- Шаг 2 (Traefik) — по отдельному слову владельца, в тихий час. **До него облако не включать:** Traefik ещё не доверяет Cloudflare,
  и все гости попадут в общие счётчики его адресов.

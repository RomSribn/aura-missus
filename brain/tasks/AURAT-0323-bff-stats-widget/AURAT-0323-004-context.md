# AURAT-0323-004 — Контекст

Дата: 2026-12-27. Код — develop `fec31e1`.

- **Подсчёт** — `backoffice/prisma-signups.repository.ts`, `countByDay(since)`: `users` по дню UTC и `signupPlatform`.
  Удалённые аккаунты исключает `NOT EXISTS account_erasures`. Сутки там уже UTC, расхождения с задачей нет.
- **Тестовые номера бэк-офис не исключает.** В коде есть правило `+1 XXX 555-01XX` (`common/phone/test-number.ts`) и
  номер ревью Google Play; их отсекают только отчёт «Почему не оплатили» и рассылка кампаний.
- **Неизвестная платформа:** на 2026-12-11 на проде 793 ANDROID, 2 WEB, 256 без платформы (`AURAT-0241-021`). Это старые
  аккаунты до релиза `0241`.
- **Rate limit** — `@RouteRateLimit(n)` (`AURAT-0272`): свой потолок маршрута, ключ и `429` общие. `errorResponseBuilder` уже
  возвращает `HttpException` (`AURAT-0236`), менять нечего.
- **Кэш в памяти процесса** в проекте принят: BFF — один экземпляр (`TECH-DEBT` №8), образец с одним чтением на всех —
  `working-hours/inbox-roster.ts`.
- **Открытые маршруты** — `@Public()`; образец с `Cache-Control` — `GET /v1/app-config`.
- `SignupsRepository` живёт в `BackofficeModule` и наружу не экспортируется.

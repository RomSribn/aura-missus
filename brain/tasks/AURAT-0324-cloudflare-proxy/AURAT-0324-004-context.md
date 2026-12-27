# AURAT-0324-004 — Что проверено

Дата: 2026-12-27. У слота нет доступа к Cloudflare, Coolify и Hetzner. Настройки зоны Cloudflare не сняты, нужны к шагу 3.

## Код BFF (develop `ea6ed6d`)

- `src/fastify.options.ts` — `trustProxy: 1`. Комментарий там же: поднять, если впереди появится CDN.
- `request.ip` читают пять мест: общий лимит (`common/web/rate-limit.ts`), вход в бэк-офис (10 неудач с адреса — пауза),
  обмен токена стола (так же), согласие на рекламу и начало оплаты картой (адрес уходит в Meta).
- `@fastify/rate-limit` 10.3.0 подсети IPv6 не группирует.
- `/ws`: сервер шлёт ping каждые 30 с. Приложение и веб переподключаются сами, пауза от 1 до 30 с. Origin сверяется с `Host`.
- Вебхуки Stripe, Apple, Google Play, Resend, Chatwoot проверяются подписью или токеном. Привязки к адресам нет, из лимита
  они исключены.
- Вложения — до 25 МБ, аватар — до 8 МБ. Загрузка в Chatwoot ждёт до 120 с. Потоковых ответов (SSE) нет.
- Лог: `authorization`, cookie и подпись Chatwoot вырезаны, остальные заголовки пишутся, в том числе `x-forwarded-for`.
- Закрепления сертификата (pinning) нет: Android, iOS (без Pods) и `src` приложения (iOS проверил манор).

## Снаружи

- `bff`, `bff-dev`, `web`, `web-dev`, `chat`, `ota`, `ota-files`, `coolify` — один и тот же адрес сервера, IPv6 нет, TTL 300 с.
- Сертификат Cloudflare зоны уже покрывает `*.aura-app.cc`.
- Сертификаты сервера (Let's Encrypt) действуют: `bff-dev` до 11.02.2027, `web` до 27.02, `bff` до 18.03.

## Опыт с Traefik (локально, 3.6.2 и 3.8.3, перед Fastify; стек не поднимался)

| Кто подключился к Traefik | `X-Forwarded-For` в BFF | `trustProxy: 1` | `trustProxy: 2` |
|---|---|---|---|
| Кто угодно, `trustedIPs` не задан (как сейчас) | только адрес подключившегося, присланное стёрто | верно | верно |
| Адрес из `trustedIPs` (так придёт Cloudflare) | «подделка, клиент, Cloudflare» | адрес Cloudflare — **неверно** | клиент — верно |
| Чужой адрес при заданном `trustedIPs` | только адрес подключившегося | верно | верно |

- Для WebSocket заголовок такой же.
- `CF-Connecting-IP` Traefik пропускает от кого угодно, в том числе поддельный.
- На сервере Traefik 3.6.25, `trustedIPs` и `insecure` не заданы (манор, 27.12): верна первая строка таблицы. На https включён
  HTTP/3. Лимит по адресу в Traefik есть только у OTA.

## Документация

- WebSocket есть на всех планах; простой закрывается (срок не назван), выкладки Cloudflare рвут соединения; советуют ping —
  [websockets](https://developers.cloudflare.com/network/websockets/).
- Ответ сервера ждут 125 с, на Free не меняется — [limits](https://developers.cloudflare.com/fundamentals/reference/connection-limits/).
- К присланному `X-Forwarded-For` адрес дописывается — [headers](https://developers.cloudflare.com/fundamentals/reference/http-headers/).
- IPv6 у проксируемых имён включён, на Free не отключается — [ipv6](https://developers.cloudflare.com/network/ipv6-compatibility/).
- Bot Fight Mode действует на всю зону, обойти правилами WAF нельзя, может проверять API и приложения —
  [BFM](https://developers.cloudflare.com/bots/get-started/bot-fight-mode/).
- Защита от DDoS уровней 3–7 без лимита есть на Free — [ddos](https://developers.cloudflare.com/ddos-protection/).
- Своё правило лимита на Free одно: по адресу, окно 10 с, условие только по пути (не по хосту) —
  [rate limiting](https://developers.cloudflare.com/waf/rate-limiting-rules/).
- Кэш по умолчанию: по расширению файла; JSON и HTML — нет; `404` без `Cache-Control` — 3 минуты; тело запроса до 100 МБ —
  [cache](https://developers.cloudflare.com/cache/concepts/default-cache-behavior/).
- Скрытие почты включено по умолчанию и переписывает HTML; выключается правилом по хосту —
  [email](https://developers.cloudflare.com/waf/tools/scrape-shield/email-address-obfuscation/).
- Серые записи выдают адрес сервера; туннель и проверка сертификата Cloudflare — «very secure», список адресов — «moderately» —
  [origin](https://developers.cloudflare.com/fundamentals/security/protect-your-origin-server/).
- Hetzner: firewall бесплатный, до 500 правил; базовая защита от DDoS включена всем —
  [firewall](https://docs.hetzner.com/cloud/firewalls/overview/), [ddos](https://www.hetzner.com/unternehmen/ddos-schutz/).
- Не нашёл в документации: доходит ли до сервера проверка Let's Encrypt (HTTP-01) через прокси. Проверяем на dev.

## Испания: операторы блокируют адреса Cloudflare во время футбола

- OONI, январь–июнь 2026: 501 305 сайтов на Cloudflare задеты заодно с пиратскими —
  [отчёт](https://ooni.org/post/2026-laliga-collateral/). Блокируют Movistar, Orange, Vodafone, MásMóvil, Digi.
- Данные [hayahora.futbol](https://hayahora.futbol/) за 28.10–27.12.2026 (посчитано мной): блокировки в 16 дней, почти все
  выходные; в день 244–734 адреса Cloudflare; половина блокировок длиннее 3,8 ч.
- Двух адресов, через которые идёт наша зона, в этих данных нет, хотя 34 соседних есть. Вывод: за два месяца нас не задело.
  Гарантии на будущее нет.
- Доля Испании на проде (манор, 27.12, по коду +34, без удалённых и тестовых): 12 из 1288 аккаунтов (0,9 %). Из 391 регистрации
  за 28 дней, 124 человек с сессией за 30 дней и 31 платившего — 0. Код номера — не место: человек с другим номером не посчитан.

## Противоречия

- `0029-013` считал, что с прокси сертификат не выпустится. Для HTTP-01 это не доказано: запрос идёт по порту 80, и Cloudflare
  должен передать его дальше. Решает проверка на dev, шаг 4 спеки.

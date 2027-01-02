# AURAT-0324-009 — Шаг 1 на проде, шаг 0 выполнен

Дата: 2026-12-27.

## Шаг 1 на проде

С 27.12, 22:31 по Мадриду: PR #33, main `a84cd20`, вместе с AURAT-0325. Манор проверил: у двух разных клиентов отдельные счётчики
лимита, в `X-Forwarded-For` ровно один адрес.

## Шаг 0: настройки зоны

Посмотрел манор через Chrome владельца, ничего не менял. Слова владельца: «да», затем «Зашел в Cloudflare, смотри настройки».
Тариф Free.

| Настройка | Сейчас | Что делаем |
|---|---|---|
| Bot Fight Mode, Rocket Loader, 0-RTT, Early Hints, Speed Brain, Always Online, Pseudo IPv4 | выключены | не трогаем |
| WebSockets; размер загрузки | включены; 100 МБ | не трогаем |
| Свои правила (Configuration, Cache, Page, security), Managed Transforms | нет | создаём правила шага 3 |
| За облаком | `aura-app.cc`, `www`, `assets` | наши четыре имени — шаг 4 |
| SSL/TLS | Full, автоматический режим, проверка 29.12 | правило: Full (strict) |
| Browser Integrity Check, Email Obfuscation, Automatic HTTPS Rewrites, RUM | включены | правило: выключить |
| Cloudflare managed ruleset | включён, выключателя нет | правило Skip для bff |
| Security Level | «always protected» | правило для bff, см. ниже |
| Browser Cache TTL | 4 часа | проверить на dev, см. ниже |
| Bot Preference Sync | включён: Search — allow, Training — disallow, Agents — block on pages with ads | не трогаем |
| Always Use HTTPS, HSTS | выключены | не трогаем |
| Минимальная версия TLS | 1.0 | по желанию владельца поднять до 1.2 |

## Ответы на вопросы манора

**1. Может ли managed ruleset отклонить сообщение или вебхук?** Вряд ли, но может. Набор Free рассчитан на минимум ложных
срабатываний: Log4j в адресе и заголовках, Shellshock, известные дыры WordPress, PHP, IIS, Ruby
([состав](https://developers.cloudflare.com/waf/managed-rules/), [журнал](https://developers.cloudflare.com/waf/change-log/general-updates/)).
Но на Free он читает тело до 1 МБ, а новые правила приходят сами и сразу с действием Block. Потерянный вебхук или сообщение
дороже этой защиты: BFF написан не на этих технологиях. Поэтому для `bff` ставим Custom rule с действием Skip → All managed rules;
на Free оно [доступно](https://developers.cloudflare.com/waf/custom-rules/#availability). Для `web` не нужно: там статические файлы.

**2. Security Level.** Уровней больше нет, и оценка угрозы всегда 0, поэтому сам по себе он проверку браузера не покажет
([док](https://developers.cloudflare.com/waf/tools/security-level/)). Осталась одна опасность: кто-то включит «Under Attack» на всю
зону во время атаки, и приложение перестанет работать. От этого — правило для `bff` с выключенным «I'm Under Attack».
Автоматическая защита от DDoS продолжит работать и сама решает, кого проверять; выключить её правилом нельзя.

**3. Browser Cache TTL.** Подмена настоящая: на нашем сайте файлы, которые Cloudflare кэширует, приходят с `max-age=14400`, даже
ответ 404. Страница, которую он не кэширует (`DYNAMIC`), сохраняет свой заголовок. При Bypass ответ тоже считается
некэшируемым, поэтому подмены быть не должно, но прямо это в документации не сказано. По ней же Browser TTL настраивается только
для «Eligible for cache», то есть в одном правиле с Bypass поля может не быть. Поэтому:
- есть поле в правиле — поставить Respect origin;
- нет — проверить на web-dev, что `/sw.js`, `/favicon.svg` и `/fonts/fonts.css` приходят с `no-cache`;
- пришёл `max-age=14400` — сменить Browser Cache TTL зоны на Respect Existing Headers. Это заденет сайт и `assets`, спросить
  владельца отдельно.

**4. Число сокетов.** Официального числа нет: в старой документации Free — «Low (hobby projects)», разовое превышение не
обрывают, при постоянном могут предложить тариф выше. Пользователь на форуме писал о проблемах около 14 тысяч сокетов, это не
официальные данные. У нас 1288 аккаунтов всего и 124 человека с сессией за 30 дней: хватает с большим запасом.

**5. Роботы Meta.** Политики задевают только роботов Search, Agent и Training. Уже действующий `robots.txt` на `aura-app.cc`
закрывает `meta-externalagent` (обучение ИИ), а `facebookexternalhit` и `meta-externalads` в нём не названы. Запросы с их именами
сайт открывает (200), с именем GPTBot — 403. Это проба по имени, не с адресов Meta. «Block on pages with ads» действует на
страницах, где Cloudflare нашёл рекламу; у нас её нет. Какой именно робот проверяет рекламные страницы, Meta
[не пишет](https://developers.facebook.com/documentation/sharing/webmasters/web-crawlers), поэтому после включения `web` на проде
проверить `/start` в Sharing Debugger и статус объявлений.
- `web` сейчас отвечает на `/robots.txt` своей HTML-страницей с кодом 200. Cloudflare допишет строки перед ней. Роботам это не
  мешает, но правильнее отдавать настоящий файл — мелкая правка в вебе, не блокирует.

**6. HTTPS.** Редиректа Traefik хватает: в режиме Full Cloudflare идёт к серверу по той же схеме, что и посетитель, поэтому http
дойдёт до Traefik и получит `302` на https, цикла нет. HSTS `web` и `bff` отдают сами. Always Use HTTPS включать не нужно: он
действует на всю зону. TLS: сейчас сервер не принимает 1.1 и ниже, а за Cloudflare станет можно с 1.0. Телефоны и браузеры
берут новую версию сами. На Free порог меняется только для всей зоны, `assets` (R2) он не касается.

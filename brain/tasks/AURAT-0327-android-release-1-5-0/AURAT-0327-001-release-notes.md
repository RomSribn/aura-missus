# AURAT-0327-001 — release notes: Android 1.5.0 (42)

Дата: 2026-12-27 · Платформа: Android · Трек: internal testing → production · Статус: собрано, ждёт загрузки владельцем.

## Слова владельца

- Повод: «первая скачанная версия приложения открывается с прошлой версией, без контрастных цветов и прочего, уже только после
  перезахода идет скачивание актуального».
- «Да, готовить (Recommended)» на вопрос «Выпустить новую версию в Google Play (1.5.0)?». В варианте были бамп с push в develop,
  сборка, проверка первого запуска и «Что нового»; загрузка в Play Console — за владельцем.

## Зачем

Первый запуск после установки всегда идёт на JS из сборки магазина, бандл по воздуху включается со второго. В магазине лежала
сборка 41 от 10 декабря. Старый код на первом запуске видел каждый, кто ставил приложение.

> Исправлено 2026-12-28: здесь стояло «13 из 107 новых людей второго запуска не сделали». Это неверно, это удалённые аккаунты
> (`002`).

## Сборка

| | |
|---|---|
| Версия | `versionName` 1.5.0, `versionCode` 42 (было 1.4.0 / 41) |
| Исходник | `develop` приложения `fd5fb78`: бамп, запись сборки, `APP_VERSION` 1.5.0. Код — `6ddea7e`, тот же, что в бандле v12 |
| Команда | `npm run aab:prod` в маноре под Node 22.24.0, после `npm ci`. Гейт `checkOtaRelease` и R8 пройдены |
| Файл | `/private/tmp/claude-501/aura-coord/apk/aura-42-prod.aab` (68,5 МБ), SHA-256 `ceeb6819fc8c306f…` |

- Первая попытка упала на упаковке JS: после `npm ci` watchman держал старый список файлов. Помогли `watch-del` и `watch-project`
  этого корня.
- **`APP_VERSION` в профиле поменян руками** вместе с бампом: иначе в 1.5.0 стояло бы «1.4.0». Следующий бандл покажет 1.5.0 и на
  сборке 41. Версию из натива отдаёт `HotUpdater.getAppVersion()`: отдельная задача, если понадобится.

## Запись сборки (OTA)

- `ota/builds/android-42-prod.json`: env-отпечаток `ac8542bdbd2b`, native fingerprint `62166d4ca2da…` — те же, что у 41. Нативного
  кода с 10 декабря не менялось.
- Один бандл доходит до обеих сборок. Публиковать теперь с `--build 42`: скрипт проверит обе записи.
- Бандлы v1–v12 сборка 42 не берёт: они старше её времени сборки.

## Что внутри с 1.4.0 (людям с OTA это уже знакомо)

- `AURAT-0247` — контраст текста и кнопок.
- `AURAT-0250`, `0256`, `0265` — лунные уровни; `AURAT-0252` — лестница продлений.
- `AURAT-0264`, `0269`, `0270` — таймер сессии в шторке, напоминание за 2 минуты до конца, звук уведомлений.
- `AURAT-0267`, `0271` — тап по уведомлению открывает нужный чат; продление и конец сессии с другого устройства видны сразу.
- `AURAT-0302` — помощник Aura, когда советников нет в сети; `AURAT-0305`, `0307` — проба ждёт человека.
- `AURAT-0313` — один вопрос после неоплаты; `AURAT-0322` — шторка с прокруткой закрывается свайпом по телу.
- `AURAT-0242` — платформа в каждом запросе; `AURAT-0259`, `0260`, `0262` — мелкие тексты и суммы.

## Зависимости и порядок

- Прод-BFF: всё нужное уже на проде (main `a84cd20`). Менять ничего не надо.
- Privacy и Data safety: новых данных нет, те же функции уже работают у людей через OTA.

## Проверено манором

- Внутри файла: версия 1.5.0, строки `0302`, `0313`, `0250`, `0242`, адрес прод-сервера; адресов dev нет.
- Каталог обновлений на проде и код выбора из самого приложения: свежая 42 остаётся на своём коде, свежая 41 берёт v12.
- Чистая установка релизной сборки на эмуляторе (API 36), без сети: первый запуск сразу с контрастными цветами, экран телефона,
  второй запуск, падений нет. Без сети, чтобы Meta не посчитала установку с эмулятора.
- Полный прогон этого же кода на эмуляторе — `AURAT-0322-009`.

**Не проверено:** вход и чат в этой сборке; установка поверх 41 из Google Play.

## Play Console — «What's new» (≤ 500 знаков; самая длинная — 341)

Про луну и названия уведомлений — дословно строки приложения. «New notifications…» и «Text and buttons…» переведены манором по
глоссарию, без отдельной вычитки. ga и mt берут en-US.

```
<en-US>
- Your moon follows what you topped up in the last 30 days. The fuller it is, the bigger the discount on every session and extension.
- New notifications during a session: “Session time” and “Session ending soon”.
- Text and buttons are easier to read.
- Fixes and improvements.
</en-US>
<de-DE>
- Dein Mond richtet sich danach, wie viel du in den letzten 30 Tagen aufgeladen hast. Je voller er ist, desto höher der Rabatt auf jede Sitzung und Verlängerung.
- Neue Benachrichtigungen während einer Sitzung: „Sitzungszeit“ und „Sitzung endet bald“.
- Texte und Schaltflächen sind besser lesbar.
- Fehlerbehebungen und Verbesserungen.
</de-DE>
<fr-FR>
- Votre lune suit ce que vous avez rechargé ces 30 derniers jours. Plus elle est pleine, plus la réduction est grande sur chaque séance et chaque prolongation.
- Nouvelles notifications pendant une séance : « Durée de la séance » et « Fin de séance imminente ».
- Les textes et les boutons sont plus lisibles.
- Corrections et améliorations.
</fr-FR>
<es-ES>
- Tu luna sigue lo que has recargado en los últimos 30 días. Cuanto más llena está, mayor es el descuento en cada sesión y ampliación.
- Nuevas notificaciones durante la sesión: «Tiempo de sesión» y «La sesión termina pronto».
- Los textos y los botones se leen mejor.
- Correcciones y mejoras.
</es-ES>
<pt-PT>
- A sua lua acompanha o que carregou nos últimos 30 dias. Quanto mais cheia, maior o desconto em todas as sessões e prolongamentos.
- Novas notificações durante a sessão: «Tempo da sessão» e «A sessão está a terminar».
- Os textos e os botões leem-se melhor.
- Correções e melhorias.
</pt-PT>
<it-IT>
- La tua luna segue quanto hai ricaricato negli ultimi 30 giorni. Più è piena, più grande è lo sconto su ogni sessione ed estensione.
- Nuove notifiche durante la sessione: «Durata della sessione» e «Sessione in scadenza».
- Testi e pulsanti sono più leggibili.
- Correzioni e miglioramenti.
</it-IT>
<nl-NL>
- Je maan volgt wat je in de afgelopen 30 dagen hebt opgewaardeerd. Hoe voller hij is, hoe groter de korting op elke sessie en verlenging.
- Nieuwe meldingen tijdens een sessie: “Sessietijd” en “Sessie eindigt bijna”.
- Tekst en knoppen zijn beter leesbaar.
- Oplossingen en verbeteringen.
</nl-NL>
<pl-PL>
- Twój księżyc zależy od kwoty doładowań z ostatnich 30 dni. Im jest pełniejszy, tym większa zniżka na każdą sesję i każde przedłużenie.
- Nowe powiadomienia w trakcie sesji: „Czas sesji” i „Sesja wkrótce się kończy”.
- Teksty i przyciski są czytelniejsze.
- Poprawki i ulepszenia.
</pl-PL>
<sv-SE>
- Din måne följer det du har fyllt på de senaste 30 dagarna. Ju fullare den är, desto större rabatt på varje session och förlängning.
- Nya aviseringar under en session: ”Sessionstid” och ”Sessionen slutar snart”.
- Text och knappar är lättare att läsa.
- Felrättningar och förbättringar.
</sv-SE>
<cs-CZ>
- Váš měsíc se řídí tím, kolik jste dobili za posledních 30 dní. Čím je plnější, tím větší slevu máte na každé sezení i prodloužení.
- Nová oznámení během sezení: „Čas sezení“ a „Sezení brzy končí“.
- Texty a tlačítka jsou čitelnější.
- Opravy a vylepšení.
</cs-CZ>
<da-DK>
- Din måne følger, hvad du har indbetalt de seneste 30 dage. Jo fuldere den er, jo større rabat får du på alle sessioner og forlængelser.
- Nye notifikationer under en session: »Sessionstid« og »Session slutter snart«.
- Tekst og knapper er lettere at læse.
- Fejlrettelser og forbedringer.
</da-DK>
<fi-FI>
- Kuutasosi seuraa sitä, paljonko olet lisännyt saldoa viimeisten 30 päivän aikana. Mitä täydempi kuu, sitä suurempi alennus jokaisesta istunnosta ja jatkosta.
- Uusia ilmoituksia istunnon aikana: ”Istunnon aika” ja ”Istunto päättyy pian”.
- Tekstejä ja painikkeita on helpompi lukea.
- Korjauksia ja parannuksia.
</fi-FI>
<el-GR>
- Η Σελήνη σας ακολουθεί όσα προσθέσατε τις τελευταίες 30 ημέρες. Όσο πιο γεμάτη είναι, τόσο μεγαλύτερη η έκπτωση σε κάθε συνεδρία και παράταση.
- Νέες ειδοποιήσεις στη διάρκεια της συνεδρίας: «Χρόνος συνεδρίας» και «Η συνεδρία λήγει σύντομα».
- Τα κείμενα και τα κουμπιά διαβάζονται πιο εύκολα.
- Διορθώσεις και βελτιώσεις.
</el-GR>
<hu-HU>
- A holdad azt követi, mennyit töltöttél fel az elmúlt 30 napban. Minél teljesebb, annál nagyobb a kedvezmény minden konzultációra és hosszabbításra.
- Új értesítések konzultáció közben: „Konzultációs idő” és „Hamarosan véget ér a konzultáció”.
- A szövegek és a gombok könnyebben olvashatók.
- Hibajavítások és fejlesztések.
</hu-HU>
<ro>
- Luna ta urmează cât ai alimentat în ultimele 30 de zile. Cu cât e mai plină, cu atât e mai mare reducerea la fiecare sesiune și prelungire.
- Notificări noi în timpul sesiunii: „Timpul sesiunii” și „Sesiunea se încheie curând”.
- Textele și butoanele sunt mai ușor de citit.
- Remedieri și îmbunătățiri.
</ro>
<sk>
- Váš mesiac sa riadi tým, koľko ste dobili za posledných 30 dní. Čím je plnší, tým väčšia je zľava na každé sedenie a predĺženie.
- Nové upozornenia počas sedenia: „Čas sedenia“ a „Sedenie sa čoskoro končí“.
- Texty a tlačidlá sú čitateľnejšie.
- Opravy a vylepšenia.
</sk>
<sl>
- Vaša luna sledi temu, koliko ste napolnili v zadnjih 30 dneh. Bolj ko je polna, večji je popust na vsako sejo in podaljšanje.
- Nova obvestila med sejo: »Čas seje« in »Seja se kmalu konča«.
- Besedila in gumbi so lažje berljivi.
- Popravki in izboljšave.
</sl>
<hr>
- Vaš Mjesec prati koliko ste nadoplatili u posljednjih 30 dana. Što je puniji, to je veći popust na svaku sesiju i produljenje.
- Nove obavijesti tijekom sesije: „Vrijeme sesije” i „Sesija uskoro završava”.
- Tekstovi i gumbi su čitljiviji.
- Ispravci i poboljšanja.
</hr>
<bg>
- Луната ви следва сумата, която сте заредили през последните 30 дни. Колкото по-пълна е, толкова по-голяма е отстъпката за всяка сесия и удължаване.
- Нови известия по време на сесия: „Време на сесията“ и „Сесията скоро приключва“.
- Текстовете и бутоните се четат по-лесно.
- Корекции и подобрения.
</bg>
<et>
- Sinu kuu järgib seda, kui palju oled viimase 30 päeva jooksul laadinud. Mida täiem see on, seda suurem on soodustus igalt seansilt ja pikenduselt.
- Uued teavitused seansi ajal: „Seansi aeg“ ja „Seanss lõpeb peagi“.
- Tekstid ja nupud on paremini loetavad.
- Parandused ja täiustused.
</et>
<lv>
- Jūsu mēness seko tam, cik esat papildinājuši pēdējās 30 dienās. Jo pilnāks tas ir, jo lielāka atlaide katrai sesijai un pagarinājumam.
- Jauni paziņojumi sesijas laikā: „Sesijas laiks” un „Sesija drīz beigsies”.
- Tekstus un pogas ir vieglāk salasīt.
- Labojumi un uzlabojumi.
</lv>
<lt>
- Jūsų mėnulis seka, kiek papildėte per pastarąsias 30 dienų. Kuo jis pilnesnis, tuo didesnė nuolaida kiekvienam seansui ir pratęsimui.
- Nauji pranešimai seanso metu: „Seanso laikas“ ir „Seansas netrukus baigsis“.
- Tekstus ir mygtukus lengviau įskaityti.
- Pataisymai ir patobulinimai.
</lt>
```

## Проверка в internal testing (до production)

1. Установить 42 поверх 41 из Google Play: вход сохранился, чаты на месте.
2. Удалить и поставить заново: первый запуск сразу с контрастными цветами. В профиле — «1.5.0».
3. Войти, открыть чат и профиль.

## OTA 2026-12-31 → 42 (v13)

- Бандл `01a2cd69-1dad-779e-b816-db3e9af94df8` (label v13), канал prod, выкатка 100% (`--rollout 100`), не срочный.
  Опубликован 18:42:35Z. Отпечаток у сборок 41 и 42 один, поэтому бандл получают обе.
- Источник: `develop` `9c957f0` в маноре, после свежего `npm ci` (контракты v0.57.0).
  - Пробный прогон без `--yes` прошёл все проверки (отпечаток, флаги, чистое дерево, коммит на `origin/develop`).
  - Дерево чистое до и после.
- Владелец, AskUserQuestion 2026-12-31: «Да, после текстов (Recommended)» — сервер, сайт, потом приложение.
- Сервер раньше бандла: aura-bff main `91c0346` (PR #35). Порядок не важен: старое приложение событие не замечает.
- Внутри: `AURAT-0333` — точки «пишет» от имени «Aura's AI assistant», пока ассистент готовит ответ; контракты v0.57.0.
- Хранилище телефона не меняется, откат на v12 безопасен.
- Если с бандлом беда: `npx hot-updater bundle disable 01a2cd69-1dad-779e-b816-db3e9af94df8 --yes`.

What's new (en-US, внутреннее): When Aura's AI assistant is writing an answer, the chat shows it.

## OTA 2027-01-02 → 42 (v14)

- Бандл `01a2d5e6-c3cf-715a-bb56-fd064b118547` (label v14), канал prod, выкатка 100% (`--rollout 100`), не срочный.
  Опубликован 10:16Z. Отпечаток у сборок 41 и 42 один, поэтому бандл получают обе.
- Источник: `develop` `0680ac3` в маноре, зависимости поставлены `npm ci` после мёржа (контракты v0.58.0).
  - Пробный прогон без `--yes` прошёл все проверки.
  - Дерево чистое до и после.
- Владелец, AskUserQuestion 2027-01-02: «Да, все три (Recommended)» — сервер, сайт и обновление приложения.
- Сервер раньше бандла: aura-bff main `e0f5c3c` (PR #38). Порядок здесь важен: прежний сервер отвечал бы 400 на согласие
  `assistant-v2`, и кнопка ассистента пряталась бы.
- Внутри: `AURAT-0336` — карточка «советник занят» с кнопкой ассистента и согласием `assistant-v2`, новый заголовок строки в
  профиле; контракты v0.58.0. На сервере функция выключена, поэтому карточки люди пока не видят.
- Хранилище телефона не меняется, откат на v13 безопасен.
- Если с бандлом беда: `npx hot-updater bundle disable 01a2d5e6-c3cf-715a-bb56-fd064b118547 --yes`.

- Телефоны его берут: с 10:16Z до 13:15Z манифест запросили 13 разных адресов, 10 из них скачали малую разницу, 3 — файлы по одному.
  Источник — журнал хранилища Garage, строки без ключа. Функция на сервере включена с 12:38Z.

What's new (en-US, внутреннее): While an advisor is busy, the chat can offer Aura's AI assistant.

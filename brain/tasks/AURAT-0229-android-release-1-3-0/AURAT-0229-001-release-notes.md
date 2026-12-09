# AURAT-0229-001 — release notes: Android 1.3.0 (40)

Дата: 2026-12-09 · Платформа: Android · Трек: internal testing → production · Status: собрано; до production —
Privacy `AURAT-0209-027`

Владелец: «ну давай тогда новую версию». Версия — «1.3.0 (Recommended)», пуш бампа в develop — «Да, пушить».
Повод — 429 от Android-приложения владельца 2026-12-09 (`AURAT-0209-026`, находка). Исправление `AURAT-0090` лежало
в develop с 26.11, а сборок после 1.2.1 (9.11) не было.

## Сборка

| | |
|---|---|
| Версия | `versionName` 1.3.0, `versionCode` 40 (было 1.2.1 / 39) |
| Исходник | `develop` приложения `acd40ab` (бамп версии; до него `004c151`) |
| Команда | `npm run aab:prod` в маноре после `npm ci`: prod, оплата, языки, атрибуция Meta |
| Файл | `/private/tmp/claude-501/aura-coord/apk/aura-40-prod.aab` (66,5 МБ), SHA-256 `ef15a6104d247185…`; в маноре — `android/app/build/outputs/bundle/release/app-release.aab` (перезапишется следующей сборкой) |
| Тестерам | `npm run apk:staging` → `/private/tmp/claude-501/aura-coord/apk/aura-40-staging.apk` (93,3 МБ), SHA-256 `cb68167b2858401a…` — bff-dev; ставится поверх прежнего стейджинга, не поверх сборки из Play |

## Что внутри (с 1.2.1 / 39)

- `AURAT-0216` — галочка перед каждой бронью, сессией «сейчас» и продлением:
  - согласие уходит вместе с запросом;
  - кнопка оплаты неактивна до отметки, и при оплате через стор тоже;
  - над галочкой брони — условия отмены, под ней — ссылка «Cancellation and withdrawal terms» на Terms §07;
  - тексты галочек закреплены в `@aura/contracts`, есть на 24 языках.
- `AURAT-0090`:
  - активные сессии приходят одним запросом `GET /v1/sessions`, а не отдельным запросом на каждую персону;
  - треды при холодном старте читаются один раз;
  - на Android 13+ уже выданное разрешение на уведомления не запрашивается снова: лишняя пауза переоткрывала
    сокет.
  - Вместе это даёт меньше 429 от лимита BFF (120 запросов в минуту на IP).
- `AURAT-0222` — «Book a session» на крупном шрифте и узком экране:
  - футер в один ряд;
  - тикет и имя советника не режутся;
  - прокрутка с затуханием края;
  - «Pick a time» прокручивает к выбору времени.
- `AURAT-0223` — крупный шрифт, узкий экран и длинные языки на всех экранах:
  - вход и экран кода прокручиваются;
  - у шторок закреплённый footer;
  - онбординг без наложений;
  - ряды «имя + действие» при крупном шрифте встают в столбик.

## Зависимости и порядок

1. **Прод-BFF.** Согласия (`consents`, BFF-часть `AURAT-0216`) на проде с PR #13 (2026-11-18); сейчас main
   `57b374a` (PR #14). Приложению без согласия BFF не отказывает никогда, так что 1.3.0 работает с текущим продом,
   и старые версии — тоже.
2. **Privacy — до production.** Сборка шлёт подтверждение галочки, а BFF хранит запись. Фраза о таких записях
   (§02) и строка §03 одобрены владельцем 2026-11-18 (`AURAT-0209-018`), но в промпты `021` не попали, и на
   странице их нет. Промпт — `AURAT-0209-027`. Опубликовать до выкатки 1.3.0 в production. Это касается и записей
   `CARD_TERMS` при оплате на вебе, которые пишутся с 2026-12-09.
3. **Тексты галочек на 23 языках — юридический текст** (`@sensitive cancellation`). Носитель языка нужен до
   маркетинга в стране (`AURAI-0010`, решение 7). Первая реклама — только US, на английском.

## Play Console — «What's new» (≤ 500 знаков; en-US 340, самый длинный fr-FR 442)

Подписи экрана брони и вкладки чатов взяты из приложения (`config/locales`), остальное — по глоссарию, регистру и
типографике раздела «Translations». Скрипт проверил длину, `- `, NFC, неразрывные пробелы во fr и ș / ț в ro;
нежелательных форм глоссария нет. ga и mt берут en-US. Перевод манора, без отдельной вычитки.

```
<en-US>
- Before you pay for a session, you now confirm it by ticking a box: when you book, start one now or add minutes. Booking also shows the cancellation rules.
- "Book a session" fits small screens and large text better.
- Sign-in, pop-up panels and other screens work better with large text.
- Chats load faster when you come back to the app.
</en-US>
<de-DE>
- Bevor du für eine Sitzung bezahlst, bestätigst du das jetzt mit einem Häkchen: beim Buchen, beim Sofortstart und beim Hinzufügen von Minuten. Bei der Buchung siehst du auch die Stornierungsregeln.
- „Sitzung buchen“ passt jetzt besser auf kleine Bildschirme und zu großer Schrift.
- Anmeldung, Pop-up-Fenster und weitere Bildschirme funktionieren besser mit großer Schrift.
- Chats laden schneller, wenn du zur App zurückkehrst.
</de-DE>
<fr-FR>
- Avant de payer une séance, vous confirmez désormais en cochant une case : pour une réservation, une séance immédiate ou des minutes en plus. La réservation affiche aussi les règles d’annulation.
- « Réserver une séance » s’adapte mieux aux petits écrans et aux grands textes.
- La connexion, les panneaux et les autres écrans s’adaptent mieux aux grands textes.
- Vos discussions se chargent plus vite quand vous revenez dans l’application.
</fr-FR>
<es-ES>
- Antes de pagar una sesión, ahora lo confirmas marcando una casilla: al reservar, al empezar una ahora o al añadir minutos. Al reservar también ves las reglas de cancelación.
- «Reservar una sesión» se adapta mejor a pantallas pequeñas y a textos grandes.
- La pantalla de acceso, los paneles emergentes y otras pantallas funcionan mejor con texto grande.
- Los chats cargan más rápido cuando vuelves a la app.
</es-ES>
<it-IT>
- Prima di pagare una sessione, ora confermi spuntando una casella: quando prenoti, quando ne inizi una subito o quando aggiungi minuti. Durante la prenotazione vedi anche le regole di cancellazione.
- «Prenota una sessione» si adatta meglio agli schermi piccoli e al testo grande.
- Accesso, pannelli a comparsa e altre schermate funzionano meglio con il testo grande.
- Le chat si caricano più velocemente quando torni nell’app.
</it-IT>
<pt-PT>
- Antes de pagar uma sessão, passa a confirmar marcando uma caixa: ao reservar, ao começar uma de imediato ou ao adicionar minutos. Ao reservar, vê também as regras de cancelamento.
- «Reservar sessão» adapta-se melhor a ecrãs pequenos e a texto grande.
- O ecrã de entrada, os painéis pop-up e outros ecrãs funcionam melhor com texto grande.
- As conversas carregam mais depressa quando volta à aplicação.
</pt-PT>
<nl-NL>
- Voordat je een sessie betaalt, bevestig je dat nu met een vinkje: bij het boeken, bij een sessie die meteen start en bij extra minuten. Bij het boeken zie je ook de annuleringsregels.
- “Sessie boeken” past nu beter op kleine schermen en bij grote tekst.
- Inloggen, pop-upvensters en andere schermen werken beter met grote tekst.
- Chats laden sneller wanneer je terugkeert naar de app.
</nl-NL>
<pl-PL>
- Zanim zapłacisz za sesję, potwierdzasz to teraz, zaznaczając pole: przy rezerwacji, przy sesji od razu i przy dokupieniu minut. Podczas rezerwacji widzisz też zasady anulowania.
- „Zarezerwuj sesję” lepiej mieści się na małych ekranach i przy dużej czcionce.
- Logowanie, wyskakujące panele i inne ekrany działają lepiej przy dużej czcionce.
- Czaty ładują się szybciej, gdy wracasz do aplikacji.
</pl-PL>
<sv-SE>
- Innan du betalar för en session bekräftar du nu med en bock i en ruta: när du bokar, startar en direkt eller lägger till minuter. Vid bokning ser du också avbokningsreglerna.
- ”Boka en session” fungerar bättre på små skärmar och med stor text.
- Inloggning, popup-paneler och andra skärmar fungerar bättre med stor text.
- Chattar laddas snabbare när du går tillbaka till appen.
</sv-SE>
<da-DK>
- Før du betaler for en session, bekræfter du nu med et flueben: når du booker, starter en med det samme eller tilføjer minutter. Ved booking ser du også reglerne for afbestilling.
- »Book en session« fungerer bedre på små skærme og med stor tekst.
- Login, pop op-paneler og andre skærme fungerer bedre med stor tekst.
- Chats indlæses hurtigere, når du vender tilbage til appen.
</da-DK>
<fi-FI>
- Ennen kuin maksat istunnon, vahvistat sen nyt rastimalla ruudun: kun varaat ajan, aloitat istunnon heti tai lisäät minuutteja. Varatessasi näet myös peruutusehdot.
- ”Varaa istunto” toimii paremmin pienillä näytöillä ja suurella tekstillä.
- Kirjautuminen, ponnahduspaneelit ja muut näkymät toimivat paremmin suurella tekstillä.
- Keskustelut latautuvat nopeammin, kun palaat sovellukseen.
</fi-FI>
<et>
- Enne seansi eest maksmist kinnitad selle nüüd linnukesega: broneerimisel, kohe algava seansi puhul ja minutite lisamisel. Broneerimisel näed ka tühistamise reegleid.
- „Broneeri seanss“ töötab paremini väikestel ekraanidel ja suure tekstiga.
- Sisselogimine, hüpikpaneelid ja teised ekraanid töötavad paremini suure tekstiga.
- Vestlused laadivad kiiremini, kui naased rakendusse.
</et>
<lv>
- Pirms maksājat par sesiju, tagad to apstiprināt, atzīmējot rūtiņu: rezervējot, sākot sesiju uzreiz un pievienojot minūtes. Rezervējot redzat arī atcelšanas noteikumus.
- „Rezervēt sesiju” labāk darbojas mazos ekrānos un ar lielu tekstu.
- Pieteikšanās, uznirstošie paneļi un citi ekrāni labāk darbojas ar lielu tekstu.
- Sarunas ielādējas ātrāk, kad atgriežaties lietotnē.
</lv>
<lt>
- Prieš mokėdami už seansą, dabar tai patvirtinate pažymėdami langelį: užsisakydami, pradėdami seansą iš karto ir pridėdami minučių. Užsisakydami matote ir atšaukimo taisykles.
- „Užsisakyti seansą“ geriau veikia mažuose ekranuose ir su dideliu šriftu.
- Prisijungimas, iškylantieji skydeliai ir kiti ekranai geriau veikia su dideliu šriftu.
- Pokalbiai įkeliami greičiau, kai grįžtate į programėlę.
</lt>
<cs-CZ>
- Před zaplacením sezení nyní vše potvrdíte zaškrtnutím políčka: při rezervaci, při sezení hned a při přidání minut. Při rezervaci uvidíte také pravidla zrušení.
- „Rezervovat sezení“ funguje lépe na malých obrazovkách a s velkým písmem.
- Přihlášení, vyskakovací panely a další obrazovky fungují lépe s velkým písmem.
- Chaty se načítají rychleji, když se vrátíte do aplikace.
</cs-CZ>
<sk>
- Pred zaplatením sedenia teraz všetko potvrdíte zaškrtnutím políčka: pri rezervácii, pri sedení hneď a pri pridaní minút. Pri rezervácii uvidíte aj pravidlá zrušenia.
- „Rezervovať sedenie“ funguje lepšie na malých obrazovkách a s veľkým písmom.
- Prihlásenie, vyskakovacie panely a ďalšie obrazovky fungujú lepšie s veľkým písmom.
- Čety sa načítajú rýchlejšie, keď sa vrátite do aplikácie.
</sk>
<sl>
- Preden plačate sejo, to zdaj potrdite tako, da označite polje: pri rezervaciji, pri seji takoj in pri dodajanju minut. Pri rezervaciji vidite tudi pravila odpovedi.
- »Rezerviraj sejo« deluje bolje na majhnih zaslonih in z veliko pisavo.
- Prijava, pojavna okna in drugi zasloni delujejo bolje z veliko pisavo.
- Klepeti se naložijo hitreje, ko se vrnete v aplikacijo.
</sl>
<hr>
- Prije plaćanja sesije sada potvrđujete označavanjem kućice: pri rezervaciji, pri sesiji odmah i pri dodavanju minuta. Pri rezervaciji vidite i pravila otkazivanja.
- „Rezerviraj sesiju” bolje radi na malim zaslonima i s velikim slovima.
- Prijava, skočni prozori i ostali zasloni bolje rade s velikim slovima.
- Razgovori se brže učitavaju kad se vratite u aplikaciju.
</hr>
<bg>
- Преди да платите сесия, вече потвърждавате с отметка в поле: при резервация, при сесия веднага и при добавяне на минути. При резервация виждате и правилата за отмяна.
- „Резервирай сесия“ работи по-добре на малки екрани и с едър шрифт.
- Входът, изскачащите панели и другите екрани работят по-добре с едър шрифт.
- Чатовете се зареждат по-бързо, когато се върнете в приложението.
</bg>
<el-GR>
- Πριν πληρώσετε μια συνεδρία, επιβεβαιώνετε πλέον τσεκάροντας ένα πλαίσιο: στην κράτηση, στην άμεση έναρξη και στην προσθήκη λεπτών. Στην κράτηση βλέπετε επίσης τους κανόνες ακύρωσης.
- Η «Κράτηση συνεδρίας» προσαρμόζεται καλύτερα σε μικρές οθόνες και μεγάλο κείμενο.
- Η σύνδεση, τα αναδυόμενα πλαίσια και άλλες οθόνες λειτουργούν καλύτερα με μεγάλο κείμενο.
- Οι συνομιλίες φορτώνουν πιο γρήγορα όταν επιστρέφετε στην εφαρμογή.
</el-GR>
<hu-HU>
- Mielőtt fizetsz egy konzultációért, most egy jelölőnégyzettel erősíted meg: foglaláskor, azonnali kezdéskor és percek hozzáadásakor. Foglaláskor a lemondási szabályokat is látod.
- A „Konzultáció foglalása” képernyő jobban működik kis kijelzőn és nagy betűmérettel.
- A bejelentkezés, a felugró panelek és más képernyők jobban működnek nagy betűmérettel.
- A csevegések gyorsabban töltődnek be, amikor visszatérsz az alkalmazásba.
</hu-HU>
<ro>
- Înainte să plătești o sesiune, confirmi acum bifând o căsuță: la rezervare, la o sesiune începută imediat și la adăugarea de minute. La rezervare vezi și regulile de anulare.
- „Rezervă o sesiune” arată mai bine pe ecrane mici și cu text mare.
- Autentificarea, panourile pop-up și alte ecrane funcționează mai bine cu text mare.
- Conversațiile se încarcă mai repede când revii în aplicație.
</ro>
```

## Перед production — проверить из internal testing

- **Бронь на позже:**
  - над галочкой — условия отмены;
  - «Cancellation and withdrawal terms» открывает Terms §07;
  - «Pay … & book» неактивна до отметки.
  - После брони в `consents` должна появиться запись BOOKING — манор проверит сводкой.
- **«Сейчас» и продление:** своя галочка, кнопка неактивна до неё. Оплата через Google Play — тоже только после
  отметки.
- **Список чатов при возврате в приложение:**
  - один `GET /v1/sessions`, без `/advisors/:id/sessions/active` — манор проверит по логу BFF;
  - нет 429 при частых переключениях.
- **Android 13+:** при выданном разрешении на уведомления системное окно не появляется.
- **Крупный шрифт (×1.3 и больше)** на A50 и на Android 15+: «Book a session», вход и код, шторки.
- Проверять на релизной сборке из Play (internal testing, R8), не на debug.

## Известное

- Профиль показывает «version 1.0.0»: `APP_VERSION` зашит, это бэклог.
- И с `0090` каждый возврат в приложение перечитывает все треды — это догонка после сокета. Лимит BFF 120/мин на
  IP общий для людей за NAT оператора — отдельная задача (`AURAT-0209-026`, находка).

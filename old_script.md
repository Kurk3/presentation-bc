# Snimka 1: Tvorba modernych backendovych rieseni

Temou mojej bakalarskej prace je *Tvorba modernych backendovych rieseni spolocne so skolitelom Michalom Cernanskym*

---

# Snimka 2: Ciele prace

Hlavnym cielom prace bolo preskumat pristupy a technologie k  tvorbe backendovych rieseni to sa tyka jazykov, frameworkov, databaz, komunikacnich stylov, cloud sluzieb a sposobov autentifikacie.

Nasledne na zaklade analyzy vybrat optimalne technologie a postupnosti vyvoja pre dane backendove riesenie

a tretim cielom je otestovat a vyhodnotit backendove riesenie z hladiska vykonnosti, skalovatelnosti a bezpecnosti.

---

# Snimka 3: Rozbor vychodiskoveho stavu

Praca sa zameriava na styri hlavne oblasti:

prva oblast je analyza backend ekosystemu

najdenie slabych a silnych stranok jednotlivych technologii napr u frameworkov su niektore minimalisticke dalsie maju vela build in modulov kde je narocnejsie si nieco dorobit custom

dalsou oblastou je Vhodny vyber technologii pre dane backendove riesenie - na zaklade navrhnuteho pseudo-backendoveho riesenia vybrat optimalny tech-stack pre dany projekt

nasleduje Implementacia na zaklade tych vybranych technologii zhotovit a demostovat backendove riesenie ktore bude dorziavat best practises pre dane technologie ktore sme vybrali

a nakoniec pretestovat bezpecnost, vykonnosti

Vsetko sme prakticky demonstrovali na projekte UCM Connect API

UCM Connect API je rozhranie pre studentsku komunitnu platformu v ktorej si studenti medzi sebou budu vediet zdielat materialy, otazky co boli na zapoctoch, rady k predmetom a hodnotit obsah lajkami

---

# Snimka 4: UCM Connect API

UCM Connect API je backendove riesenie pre studentsku komunitnu platformu.

Platforma umoznuje studentom
Zdielat studijne materialy (PDF, dokumenty)
Zapisovat otazky ktore boli na zapoctoch/skuskach
Diskutovat a radit si navzajom k jednotlivym predmetom
Hodnotit obsah od spoluziakov

Obsahuje entity User, Posts, Comment, Subject, Like, File

CRUD Operacie
Nahravanie suborov
Autentifikacia

---

# Snimka 5: Architektura a pouzite technologie

Ako prve sme na zaklade analyzy backendoveho riesenia z predoslej snimky
urcili styl komunikacie
Na vyber sme mali z niekolkych moznosti  GraphQL, gRPC, REST,  Soap…
GraphQL je zbytocne komplikovany a nemame take velke jsony aby sme potrebovali specifikovat dotazy co je v graphql vyhodou ze netahame vsetko ale len to co potrebujeme
gRPC je v tomto pripade zbytocne pouzivat pretoze sa primarne pouziva na komunikaciu medzi mikroservismi a vyuziva sa pri  frekventovanych dotazoch a ucm connect toto nepotrebuje
SOAP soap uz v dnesnej dobe tolko nepouziva pretoze su lepsie alternativy ako je REST API a navyse soap je na baze XML a je zbytocne komplexny.
Preto sme vybrali REST API

Dalsie na vyber je backendovy framework
vyberali sme z niekolkych alternativ rozmyslali sme nad Laravelom, Django, Flask, Express, Spring Bootom
nakoniec sme vybrali spring boot pretoze aktualne je jeden z najviac robustnych obsahuje dobre moduly ktore sa lahko konfiguruju a hned su v podstate production ready a nedaju sa nejak extra ohybat co je v pripade UCM Connect API optimalne pretoze to ani netreba tym padom sa lahsie dodrzia best practises a nenastanu chyby ako napr pri flasku,expresse kde sa dokaze napr autentifikacia zle nadstavit
Dalsou vyhodou springu je ze je to typovy jazyk a pred spustenim sa builduje to zabezpecuje ze sa lahsie zachytia chyby (co je vyhodne pri agentickom vyvoji kedy mame spusteneho agenta ktory hned vidi ked nieco nefunguje a to je dalsou vyhodou spring bootu)

Dalsie na vyber je styl architektury monolit alebo mikroservisy

v tomto pripade mame len 6 entit a nepotrebujeme mat nezavisle sluzby na likes posts comments a komentare co api rozhranie obsahuje staci nam monoliticka architektura

Typ autentifikacie

Na vyber sme mali z dvoch hlavnych pristupov: session-based alebo token-based autentifikacia
Session-based autentifikacia uklada stav na serveri v session storage - server si pamata kto je prihlaseny.
alebo
Token-based autentifikacia (JWT) je bezstavova - server nevie nic o prihlasenom pouzivatelovi, len validuje token. Token obsahuje vsetky potrebne udaje a je digitalne podpisany. Toto je moderna a skalovatelna moznost, preto sme ju vybrali.
Dalsie rozhodnutie bolo ci pouzit externeho providera alebo si napisat vlastnu autentifikaciu ale to by bolo pre tento projekt zbytocne kedze nebezi niekde lokalne v uzavretej sieti pre to je vhodne pouzit cloud.
Firebase Auth - dobra alternativa od Google, ale viaze projekt na Google Cloud ekosystem
Auth0 - profesionalne riesenie ale  platene (paid tiers)
Keycloak - open-source, self-hosted, ale vyzaduje vlastnu infrastrukturu a udrzbu to nechceme pretoze vyuzivame aws sluzby
AWS Cognito sme vybrali pretoze je zadarmo a kedze vyuzivame aj ostatne technologie od aws bolo by zbytocne mat viacero cloud providerov.
Hotova email verifikacia, reset hesla a multifaktorova autentifikacia
Spring Boot ma navyse nativnu podporu

File Storage

Na vyber sme mali niekolko moznosti pre ukladanie suborov:
Lokalne ulozisko na serveri - jednoduche riesenie, ale neskaluje a subory sa stracaju pri restarte alebo novom nasadeni
Firebase Storage - dobre riesenie, ale viazalo by projekt na Google ekosystem, co nechceme kedze pouzivame AWS
AWS S3 - object storage od AWS
Vybrali sme AWS S3 z nasledovnych dovodov:
Kedze uz pouzivame Cognito a Elastic Beanstalk, je logicke zostat v AWS ekosysteme - jednotna fakturacia, IAM role, jednoduchsia konfiguracia
Podporuje predpodpisane URL (Presigned URLs) - backend negeneruje traffic pri stahovani, len vygeneruje docasny bezpecny odkaz a klient stahuje priamo z S3. Toto znizuje zataz na server.
Prakticky neobmedzena kapacita - nemusime riesit disk space ako pri lokalnom ulozisku
Cena - pay-as-you-go model, pre studentsky projekt prakticky zadarmo (5GB free tier)

Databaza

Na vyber sme mali z dvoch hlavnych typov databaz: relacne (SQL) alebo NoSQL
NoSQL databazy ako MongoDB su vhodne pre nestrukturovane data data a flexibilne schemy,
ale UCM Connect ma jasne definovane entity s relaciami (User → Post → Comment → Like)
a preto relacne databazy su optimalnou volbou
Z relacnych databaz sme vyberali medzi MySQL a PostgreSQL
Vybrali sme PostgreSQL
Lepsia podpora pre komplexne dotazy - hierarchicke komentare vyzaduju rekurzivne CTE, PostgreSQL ich podporuje lepsie ako MySQL
JSON podpora - ak by sme v buducnosti potrebovali flexibilne polia, PostgreSQL ma nativny JSONB typ
Vykon pri citani - optimalne pre studentsku platformu kde prevlada citanie nad zapisom
AWS RDS podpora - managed service, nemusime riesit udrzbu, zalohy a aktualizacie
Open-source a zadarmo - ziadne licencne poplatky
Nativna integracia so Spring Boot - Spring Data JPA ma vynikajucu podporu pre PostgreSQL

Pri navrhu aplikacie sme pouzili vzor MVC, teda Model-View-Controller, ale v modifikovanej verzii pre REST API. V klasickom MVC mame Model pre data, View pre zobrazenie HTML a Controller pre spracovanie poziadaviek.

V kontexte REST API je miesto html vo view casti json serializacia.

potom Model v nasom pripade predstavuju entity ako Post, User, Comment..

nasledne posledna cast Controller prijima HTTP poziadavky a deleguje ich na Service vrstvu.

Tato separacia nam umoznuje menit API endpointy bez zasahu do obchodnej logiky, a tym padom vieme testovat sluzby nezavisle od HTTP vrstvy a udrziavat controllery citatelne.

a celkovo tento MVC model je pre Spring Boot asi najviac rozsireny a je to best practise.

Dobre to by sme mali ako sme postupovali pri vyberani jednotlivych typov architektur a technologii.

---

# Snimka 6: Testovanie vykonnosti

Teraz si ukazeme ako sme realizovali testovanie vykonnosti

na produkcnej instancii uz nasadenej AWS sme si vytvorili testovaciu triedu ktora naplnila databazu datami to su prispevky komentare reakcie.

potom sme si napisali dalsiu testovaciu triedu ktora nam otestuje realnu zataz 10, 50 az 100 subeznych uzivateloch a tym si overime dostatocnost daneho cloud tieru

Tato trieda nam robila to ze sa v jednoduchosti pytala na backend a simulovala realnu prevadzku klikajucich uzivatelov ze otvoria si aplikaciu a zacnu prezerat prispevky,komentare a stahovat a podobne  teda subezne v intervaloch volala tieto endpointy a zistovala za aku dobu a ako rychlo dokaze dana cloud instancia odpovedat …

Zistili sme ze pri urcitej velkosti nam api spomaluje ale nie na tolko ze aplikacia zacne crashovat alebo timeoutovat …

Hlavny problem ktory ovplivnoval performance bol N+1 problem (su to v podstate zbytocne sql dopyty sposobene orm)

1 dopyt — nacita 20 prispevkov
20 dopytov — pre kazdy prispevok sa pyta "kto je autor?"
20 dopytov — pre kazdy prispevok sa pyta "aky je predmet?"
= 41 dopytov namiesto jedneho

a tuto je prehladova tabulka vlastne co bolo take klucove pre optimalizaciu a ze o kolko sme sa v priemere zlepsili

(tabulka)

tuto mozme vidiet ze rozdiel pri malom pocte uzivatelov naraz je minimalny ale pri vacsom pocte naraz je rozdiel znacne vacsi

---

# Snimka 7: Bezpecnostna analyza a testovanie bezpecnosti

Na bezpecnost sme mysleli od samotneho zaciatku — preto sme vybrali AWS Cognito kde hesla nikdy neprechadzaju cez nas server a vsetko je riadene touto sluzbou ci je to resetovanie hesla, verifikacia emailu a podobne. A Spring Security s konfiguraciou DENY-BY-DEFAULT kde je kazdy novy endpoint automaticky chraneny.

Po implementacii vsetkych funkcionalit sme chceli overit ci v kode nemame zranitelnosti ktore sme pri vyvoji prehliadli. Pouzili sme tri nastroje:

Claude Code s funkciou security review — moderny nastroj od spolocnosti Anthropic, je to AI analyza kodu na mozne zranitelnosti s ohladom na OWASP Top 10 rizika
SpotBugs s rozsirenim Find Security Bugs od OWASP — klasicka staticka analyza
Kontrola vsetkych 134 kniznic ci nemaju znamu zranitelnost

Identifikovali sme desat oblasti na zlepsenie a vsetky sme opravili priamo v zdrojovom kode.

Napriklad sme nemali rate limiting na prihlasovacom endpointe co znamena ze utocnik mohol skusat tisice hesiel za sekundu. Pridali sme filter ktory po desiatich pokusoch za minutu z jednej IP adresy vrati HTTP 429 — too many requests, aby to bolo odolne voci utokom hrubou silou.

Dalej sme pridali HTML sanitizaciu aby nikto nemohol vlozit skodlivy kod do komentarov.

A tiez validaciu nahranych suborov cez magic bytes — server kontroluje skutocny obsah suboru nie len priponu takze sa neda nahrat exe subor premenovany na PDF.

Po opravach sme analyzu spustili znova a overili ze tie riesenia su funkcne. Potom tam boli este nejake stredne zavazne nalezy ale tie neboli kriticke — boli to falosne pozitivne nalezy, napriklad nastroj hlasil ze mame vypnutu CSRF ochranu ale to je zamerne rozhodnutie pretoze pouzivame JWT tokeny a nie cookies.

A tu je tabulka s vysledkami overenia.

(tabulka)

---

# Snimka 8: Skalovatelnost

Skalovatelnost platformy je v podstate neobmedzena kedze cela platforma je postavena na cloudovej infrastrukture a na cloudovych sluzbach ako su AWS Cognito, S3 Bucket a RDS databaza.

Jedine cim sme si overili tuto skalovatelnost je ze sme si pretestovali ocakavany vysielany trafik v pesimistickom ponimani pricom sme si predstavili ze tam bude sto uzivatelov naraz. A aj tak nam ta infrastruktura postacila.

Staci jednoduchy AWS Free Tier. Akonahle by tam bolo viac uzivatelov nie je problem len zvysit kapacitu na AWS sluzbach a aplikacia zase bude zvladat ci uz to je tisic beznych uzivatelov alebo desattisic subeznych uzivatelov. Stale bude aplikacia dostatocna a stale bude skalovatelna. V tomto ponimani je to jeden z prvkov preco sme si vybrali AWS teda cloud miesto lokalneho nasadenia.

---

# Snimka 9: Ukazka systemu

Takze teraz si ukazeme dokumentaciu

Ukazeme swagger UI dokumentaciu

Zaregistrujeme uzivatela nas ucm email

Prihlasime sa ako ten novy uzivatel

Nahrame pdf subor

Pridame komentar

vytvorime prispevok

odhlasime sa

---

# Snimka 10: Dosiahnute vysledky - Databaza a API

PostgreSQL databaza nasadena na AWS RDS
Kompletne REST API
Autentifikacia (AWS Cognito, JWT tokeny, DENY-BY-DEFAULT)
Subory (AWS S3, validacia suborov)
Dokumentacia OpenAPI / Swagger
Bezpecnostny audit a implementacia (staticka analyza, AI analyza, analyza zavislosti)
Testovanie vykonnosti (zatazove testy)
Nasadenie na produkcnej AWS infrastrukture

---

# Snimka 11: Pouzite vyvojove prostredie

---

# Snimka 12: Zhodnotenie a zaver

Splnene ciele

Preskumali sme moderne backendove technologie ktore sa aktualne pouzivaju
Na zaklade analyzy sme vybrali optimalne technologie pre dany backendovy system
a demonstrovali sme ukazku na UCM Connect API no a samozrejme
sme otestovali riesenie v ramci bezpecnosti vykonnosti a skalovatelnosti

Mozne rozsirenia

Messaging komunikacia
Fulltextove vyhladavanie

---

Dakujeme za pozornost
# Skript na obhajobu — Adamov hovorený text

**Téma:** Tvorba moderných backendových riešení
**Autor:** Adam Kurek · **Vedúci:** doc. Ing. Michal Černanský, PhD.

---

## Snímka 1 — Titulná

> Dobrý deň, vážená skúšobná komisia. Moje meno je **Adam Kurek** a dovoľte mi predstaviť vám našu prácu **Tvorba moderných backendových riešení**, s ktorou mi pomáhal **pán docent Černanský**.

---

## Snímka 2 — Ciele práce

> Práca mala **tri ciele**:
>
> - preskúmať súčasné backend technológie,
> - navrhnúť riešenie, na ktorom sme demonštrovali tento výber,
> - a otestovať riešenie z hľadiska výkonu, bezpečnosti a škálovateľnosti.

---

## Snímka 3 — Rozbor východiskového stavu

> Postupovali sme v **štyroch krokoch**:
>
> - **Analýza ekosystému** — pozreli sme všetky frameworky, databázy, autentifikácie, API štýly, nasadenia.
> - Následne sme na základe tejto analýzy **určili vhodné technológie** pre náš projekt.
> - A na základe tohto výberu sme to **implementovali**.
> - Nakoniec sme toto riešenie **pretestovali** z hľadiska rýchlosti, škálovateľnosti a bezpečnosti.

---

## Snímka 4 — UCM Connect

> Túto analýzu sme konkrétne demonštrovali na projekte **UCM Connect**.
>
> UCM Connect je študentská komunitná platforma **na štýl Redditu** — vlákna sú tam ako predmety a do tých predmetov sa dajú nahrávať súbory, pridávať príspevky a komentáre.
>
> Vychádzali sme z toho, že nám niečo takéto v prvom ročníku chýbalo. Tak sme sa rozhodli, že si to **vytvoríme**.

---

## Snímka 5 — UCM Connect (Backend)

> Tu je teda už **konkrétny abstraktný návrh** toho, čo UCM Connect Backend obsahuje:
>
> - **6 entít**
> - CRUD operácie
> - Autentifikácia
> - Nahrávanie súborov
> - OpenAPI dokumentácia

---

## Snímka 6 — Architektúra systému

> Samotná architektúra sa skladá z **používateľskej** a **backendovej** časti.
>
> Ja som sa na tej frontendovej časti podieľal len s nasadením na Vercel — ostatné riešil kolega **Folta**.
>
> Táto práca sa zameriava na **čisto serverovú časť** tejto platformy.

---

## Snímka 7 — Výber komunikačného štýlu

> Ako prvé teda začneme s výberom komunikačného štýlu.
>
> Máme **štyroch kandidátov**:
> - SOAP
> - gRPC
> - GraphQL
> - REST
>
> Naše kritériá pre výber:
> - **defaultná kompatibilita bez konverzií**
> - **HTTP cachovanie**
> - jednoduchosť ladenia

---

## Snímka 8 — SOAP ✗

> **SOAP** bol pre náš prípad nevhodný, pretože REST rieši v podstate to isté. Hlavný rozdiel je, že SOAP pracuje s **XML** a je ťažkopádnejší — requesty sú väčšie. Tým pádom sme ho eliminovali z výberu.
>
> SOAP sa aktuálne používa v **bankových systémoch** alebo pri rozširovaní starších systémov, kde nemigrujú na REST.

---

## Snímka 9 — gRPC ✗

> **gRPC** komunikuje v **binárnej forme**. Bolo by ho dobré použiť, keby sme mali mikroslužby. Keďže mikroslužby nemáme — REST API je monolit — nebolo to pre nás vhodné riešenie a museli by sme navyše riešiť konverziu.
>
> Preto sme tento štýl **eliminovali**.

---

## Snímka 10 — GraphQL ✗

> **GraphQL** je dopytovací jazyk — funguje tak, že si presne špecifikujeme, čo chceme, a nevracia sa nám explicitne celý JSON, ale len časť, ktorú potrebujeme.
>
> Môže to znieť dobre, ale pri GraphQL by bolo zložité implementovať **caching**. Preto sme ho **eliminovali**.

---

## Snímka 11 — REST API ✓

> Nakoniec **zvolené REST API** — podporuje naše kritériá: **caching**, jednoduché ladenie.

---

## Snímka 12 — Architektúra systému (po výbere)

> Tu je nová architektúra s **updated komunikačným štýlom**.

---

## Snímka 13 — Výber backendového frameworku

> Ďalší v poradí bol **výber backend frameworku**.
>
> Naše kritériá boli:
> - **Staticky typovaný** — aby sa to dalo kompilovať
> - **Jednoduchá cloud integrácia**
> - **Široký ekosystém**
> - **Dobrá podpora AI nástrojov**

---

## Snímka 14 — Minimalistické frameworky ✗

> **Eliminácia minimalistických frameworkov.**
>
> Vylúčili sme ich, pretože nemajú by-default podporu napríklad autentifikácie — a všetko treba robiť ručne.

---

## Snímka 15 — Dynamicky typované jazyky ✗

> Ďalšia eliminácia boli **dynamické jazyky** ako Laravel, Symfony...
>
> To porušuje podmienku, že sme chceli **typový jazyk** pre zachytenie syntaktických alebo logických chýb.

---

## Snímka 16 — Staticky typovaná užšia voľba ✗

> Následne **eliminácia už samotných typových jazykov**:
>
> - **Nest.js** sme vylúčili kvôli tomu, že je **single-threaded**.
> - **Quarkus**, pretože je novší ako Spring a nemá taký rozsiahly ekosystém.
> - **ASP.NET** je úzko viazaný na Microsoft ekosystém — preto sme ho tiež eliminovali.

---

## Snímka 17 — Spring Boot ✓

> Nakoniec nám ostal **Spring**, ktorý sme vybrali, pretože spĺňal nami definované podmienky pre framework.

---

## Snímka 18 — Architektúra systému (po výbere)

> **Updated graf.**

---

## Snímka 19 — Výber architektonického vzoru

> Ďalej v poradí výber **architektonického vzoru** — ako bude organizovaný kód v API službe.
>
> Máme **štyroch kandidátov**:
> - Vrstvená (MVC)
> - Hexagonálna
> - Čistá architektúra
> - Mikroslužby
>
> Kritériá:
> - **konvencia v Spring Boot ekosystéme**
> - **primeranosť k rozsahu** (6 entít)
> - podpora AI nástrojov

---

## Snímka 20 — Mikroslužby ✗

> **Mikroslužby** — rozdelili by sme 6 entít do samostatných služieb. Service discovery, API gateway, distribuované transakcie.
>
> Vhodné pre **veľké tímy s nezávislým nasadzovaním**, ale pre 1 vývojára a 6 entít je to zbytočný overhead.

---

## Snímka 23 — Čistá architektúra ✗

> **Čistá architektúra** — koncentrické vrstvy s prísnou závislosťou dovnútra.
>
> Pre každú entitu **doménový objekt + DB objekt + DTO + mapper**. Pre 6 entít by **boilerplate prevýšil biznis logiku**.

---

## Snímka 24 — Hexagonálna architektúra ✗

> **Hexagonálna architektúra** — doménové jadro oddelené od infraštruktúry cez ports & adapters.
>
> Užitočná keď reálne plánujeme **vymeniť DB alebo framework**. To nie je náš prípad — Spring Boot + PostgreSQL sú **pevne stanovené**.

---

## Snímka 23 — Vrstvená architektúra ✓

> Zvolili sme **vrstvenú architektúru** — tri horizontálne vrstvy:
>
> - **Controller** — prezentačná vrstva (`@RestController`)
> - **Service** — biznis logika (`@Service`)
> - **Repository** — dátová vrstva (`JpaRepository`)
>
> Jednosmerný tok závislostí. **Štandard v Spring Boot ekosystéme** — nájdené tutoriály a komunitné riešenia priamo zapadnú do našej štruktúry.

---

## Snímka 24 — Výber databázového systému

> **Výber databázového systému.**
>
> Naše kritériá boli:
> - **ACID transakcie**
> - **Open-source**
> - **Aktívna komunita a rast ekosystému**
> - **Podpora pokročilých dátových typov**

---

## Snímka 25 — NoSQL databázy ✗

> **NoSQL databázy** sme eliminovali, pretože naše dáta sú v podobe **štruktúrovaných entít** — a NoSQL nie je štruktúrovaný. Museli by sme to riešiť na **aplikačnej úrovni**.

---

## Snímka 26 — Ostatné relačné databázy ✗

> - **MySQL** sme eliminovali, pretože ekosystém už rastie pomalšie a nemá už aktuálny bezpečnostný štandard.
> - **MariaDB** — eliminovali sme pre menšiu komunitu ako ostatní kandidáti.
> - **MS SQL Server** — eliminovali sme, pretože je primárne určený na Microsoft ekosystém.

---

## Snímka 27 — PostgreSQL ✓

> **PostgreSQL** — najrýchlejšie rastúca a aktuálne najpopulárnejšia databáza. Takmer každá cloud inštancia ju podporuje by-default.

---

## Snímka 28 — Architektúra systému (po výbere)

> Ďalší update v grafe *(alebo ticho)*.

---

## Snímka 29 — Výber úložiska súborov

> **Výber úložiska súborov.**
>
> Naše kritériá:
> - **Predpodpísané URL**
> - **Automatické škálovanie kapacity**

---

## Snímka 30 — Eliminované možnosti ✗

> - **Lokálny FS** sme eliminovali, pretože nemá by-default predpodpísané URL — museli by sme si všetko implementovať ručne, čo by zvýšilo chybovosť.
> - **MinIO** — všetko treba ručne nakonfigurovať a treba to mať lokálne nasadené. Preto sme túto možnosť tiež eliminovali.
> - **Google Cloud Storage**, **Azure Blob** — technicky kvalitné, ale chceme držať infraštruktúru u **jedného poskytovateľa**, aby sme nemali multi-cloud overhead.

---

## Snímka 31 — Amazon S3 ✓

> Vybrali sme **Amazon S3** — má predpodpísané URL, služba handluje všetko za nás, jednoduchá správa cez **IAM privileges**.

---

## Snímka 32 — Architektúra systému (po výbere)

> Ticho *(graf)*.

---

## Snímka 33 — Výber autentifikácie

> Naše kritériá boli:
> - **Nedržať heslá lokálne**
> - **Oddelená služba od aplikácie**
> - **Dobrá Spring Security integrácia**

---

## Snímka 34 — Eliminované možnosti ✗

> **Vlastné JWT** sme eliminovali, pretože celá zodpovednosť by bola na nás — vrátane resetu hesla, key rotation a podobne. **Vysoká pravdepodobnosť implementačnej chybovosti.**
>
> **Keycloak** — funkčné riešenie, rieši veľa vecí za nás (key rotation, reset hesla na email, registráciu) — ale stále je to **lokálne nasadenie** a to sme nechceli.
>
> **Auth0** — nie je free, má **B2B pricing** a je mimo náš zatiaľ AWS ekosystém.

---

## Snímka 35 — Amazon Cognito ✓

> Nakoniec zvolené **Cognito** — má všetko, je to oddelená vrstva, na aplikačnej strane nedrží heslá.

---

## Snímka 36 — Architektúra systému (po výbere)

> Takmer **kompletná architektúra**.

---

## Snímka 37 — Výber cloudovej platformy

> **Nasadenie.**
>
> Primárnym cieľom bola:
> - **architektonická kohézia s AWS**
> - **jednoduché nasadenie**

---

## Snímka 38 — Eliminované možnosti ✗

> Eliminovali sme preto:
> - **VPS** — lokálne
> - **Microsoft Azure** — pretože už primárne používame AWS
> - **Google Cloud** — to isté ako Microsoft, už sme na AWS

---

## Snímka 39 — Amazon Web Services ✓

> A tu je náš **finalista — Amazon Web Services**. Nasadenie je teda riešené na **Docker + Elastic Beanstalk** od Amazonu.

---

## Snímka 40 — Architektúra systému (finálna)

> Takto vyzerala **finálna architektúra**.

---

## Snímka 41 — Testovanie výkonnosti

> Po nasadení a spustení sme spustili **.sh skript** ako záťažový test, ktorý simuloval reálnu prevádzku — **10 / 50 / 100 používateľov**.
>
> Tam sme identifikovali **N+1 problém** a následne sme implementovali **JOIN FETCH** a zvýšili sme počet **HikariCP connection pool**.
>
> A tak sme sa zbavili zbytočných SQL dopytov a znížili celkovú latenciu.

---

## Snímka 42 — Záťažový test (live)

> Takto vyzeral **ten záťažový test**.

---

## Snímka 43 — Bezpečnostná analýza

> Vykonávali sme primárne **statickú analýzu** pomocou:
> - **Claude Code**
> - **SpotBugs**
> - **OWASP Dependency-Check**
>
> To nám zistilo niekoľko problémov — hlavne že sme neimplementovali **rate limiter**, niektoré vstupy neboli **sanitizované** a chýbali nám **bezpečnostné hlavičky**, ktoré sme následne pridali.

---

## Snímka 44 — Bezpečnostná analýza (live)

> Takto vyzerali tie **jednotlivé analýzy**.

---

## Snímka 45 — Škálovateľnosť

> Z pohľadu **škálovateľnosti** je to riešenie pomocou **cloud služby**. V prípade veľkej prevádzky by sme len zmenili stroj na cloude, prípadne zväčšili kapacitu na file storage — **nebolo by treba manuálne zasahovať do kódu**.

---

## Snímka 46 — Ukážka systému

> Tu je **ukážka aplikácie**. Ukážeme si primárny flow — príde študent a bude si chcieť pozrieť nejaký predmet, či niekto napríklad nenahral poznámky z grafiky.

---

## Snímka 47 — Použité nástroje

> Ako vývojové prostredie **Visual Studio Code** + **Claude Code**.
>
> Vytvorili sme si **abstraktný subagent** — `modern-backend-engineering` — ktorý replikuje **metodológiu eliminácie** z tejto práce.
>
> **Idea agenta:** vstupom je popis projektu („chcem postaviť taký a taký systém"). Výstupom je **systematicky odôvodnený technologický stack** — pre každú zo 7 oblastí (framework, architektúra, DB, API štýl, auth, storage, cloud) prejde kandidátov, definuje kritériá a eliminuje s odôvodnením.
>
> Vľavo vidíte celú štruktúru — agent v `agents/`, slash command `/design-stack` ako entry point, skill `/security-review` na audit, rules definujú konvencie kódu.
>
> **Reusable naprieč backend projektmi** — v podstate compounding leverage z metodiky, ktorú sme tu predviedli. *(Kliknite v ľavom paneli pre detail.)*

---

## Snímka 48 — Zhodnotenie a záver

> **Dosiahnuté výsledky:**
>
> - Analyzovali sme backend ekosystém.
> - Implementovali sme backend na základe danej analýzy.
> - Otestovali sme riešenie z hľadiska bezpečnosti, výkonnosti a škálovateľnosti.
> - A produkčne sme nasadili a integrovali backend s frontendom.

---

## Snímka 49 — Otázky a pripomienky k práci

> **Otázka:** Aké sú hlavné výhody a riziká AWS Cognito oproti vlastnej správe?
>
> Ako som už skôr spomenul, **AWS Cognito handluje všetko za nás** — na našej strane nie sú uložené heslá.
>
> Hlavný problém by mohol nastať pri **výpadku služby** — vtedy by sa nedalo prihlásiť. A to by bolo zároveň výhodou tej lokálnej správy používateľov. Alebo nejaká **zmena pricingu**.
>
> V podstate je to hlavne o tej **kontrole**.
>
> Ale z môjho pohľadu je pre tento typ projektov **cloud lepší**, pretože sa ľahšie udržuje — a keď je správne nastavený, prevádzkové náklady sú veľmi nízke. **2–5 eur mesačne** pre takýto typ aplikácie.

---

## Snímka 50 — Ďakujem za pozornosť

> *(Ďakujem za pozornosť a teším sa na vaše otázky.)*

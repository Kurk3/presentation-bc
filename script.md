# Skript na obhajobu bakalárskej práce

**Téma:** Tvorba moderných backendových riešení
**Autor:** Adam Kurek
**Vedúci:** doc. Ing. Michal Černanský, PhD.
**FPV – UCM, Aplikovaná Informatika**

**45 snímok · ~13–15 min · hovorovo, 1–2 vety na snímku**
**Tempo:** rýchle, plynulé, bez pauz medzi snímkami toho istého výberu

---

## Snímka 1 — Titulná

> Dobrý deň, vážená skúšobná komisia. Volám sa **Adam Kurek** a predstavíme vám svoju bakalársku prácu **„Tvorba moderných backendových riešení"** pod vedením **doc. Ing. Michala Černanského, PhD.**

---

## Snímka 2 — Ciele práce

> Práca mala **tri ciele** — preskúmať súčasné backend technológie, navrhnúť a implementovať serverovú časť platformy UCM Connect, a otestovať ju z hľadiska výkonu, bezpečnosti a škálovateľnosti.

---

## Snímka 3 — Rozbor východiskového stavu

> Postupovali sme v **štyroch krokoch** — analýza ekosystému, výber technológií, implementácia podľa best-practices a testovanie. Každé rozhodnutie sme zdôvodnili kritériami a porovnaním alternatív.

---

## Snímka 4 — UCM Connect

> **UCM Connect** je študentská komunitná platforma katedry informatiky. Vznikla z toho, že nám ako prvákom chýbal kontakt so staršími ročníkmi — študenti tam zdieľajú materiály, otázky zo skúšok, diskutujú a hodnotia obsah.

---

## Snímka 5 — UCM Connect (Backend)

> Predmet našej práce je **serverová časť** — rozhranie, ktoré poskytuje funkcionalitu klientskej Vue aplikácii. Dátový model má **šesť entít** a API pokrýva CRUD operácie, autentifikáciu, nahrávanie súborov, stránkovanie a OpenAPI dokumentáciu.

---

## Snímka 6 — Architektúra systému

> Toto je **abstraktný východiskový pohľad** — Vue klient komunikuje s API, ktoré spravuje databázu, úložisko súborov a autentifikáciu. Konkrétne technológie pre každý komponent budeme teraz postupne vyberať.

---

## Snímka 7 — Výber komunikačného štýlu

> Prvé rozhodnutie — **ako bude server komunikovať s prehliadačom**. Analyzovali sme štyri paradigmy: SOAP, gRPC, GraphQL a REST.

---

## Snímka 8 — SOAP ✗

> **SOAP** je ťažkopádny XML protokol pre enterprise B2B integrácie. Pre študentskú platformu zbytočná prenosová réžia — **eliminovaný**.

---

## Snímka 9 — gRPC ✗

> **gRPC** je vynikajúce pre mikroservisnú komunikáciu medzi backendmi, ale prehliadače ho natívne nepodporujú a binárny formát sa zle ladí. **Eliminovaný**.

---

## Snímka 10 — GraphQL ✗

> **GraphQL** bol najsilnejší konkurent — vhodný pre mobilné apky alebo komplexné prepojené entity. Pre nás však **stráca HTTP cachovanie** (všetko ide cez POST) a šesť entít túto komplexnosť nevyžaduje.

---

## Snímka 11 — REST API ✓

> Zvolili sme **REST** — natívna podpora v prehliadači, **HTTP cachovanie cez GET**, ľudsky čitateľný JSON pre jednoduché ladenie, a Spring Boot ho podporuje out-of-the-box s **automatickou OpenAPI dokumentáciou**.

---

## Snímka 12 — Architektúra systému (po výbere)

> Abstraktnú **„komunikáciu"** medzi Vue a API teraz nahrádza konkrétny **REST kontrakt**.

---

## Snímka 13 — Výber backendového frameworku

> Ďalšie rozhodnutie — **aký framework použijeme pre samotnú API službu**. Analyzovali sme **12 kandidátov v 6 jazykoch** podľa kritérií ako typová bezpečnosť, AWS integrácia a kvalita ORM.

---

## Snímka 14 — Minimalistické frameworky ✗

> **Express, Fastify, Koa, Flask** poskytujú len HTTP routing — všetko ostatné si treba poskladať z knižníc tretích strán. **Vysoké riziko nekonzistencie**, eliminované.

---

## Snímka 15 — Dynamicky typované jazyky ✗

> **Django, Laravel, Symfony, Rails** sú robustné, ale typové chyby sa odhalia až **za behu** a AI nástroje generujú menej presný kód bez statického kontextu.

---

## Snímka 16 — Staticky typovaná užšia voľba ✗

> Z užšej voľby každý mali svoju prekážku — **Nest.js** má single-threaded runtime, **Quarkus** je mladá platforma, **ASP.NET Core** je orientovaný na Azure.

---

## Snímka 17 — Spring Boot ✓

> Zvolili sme **Spring Boot** — statický typing Javy, kompletný ekosystém modulov (Security, Data JPA, Cloud AWS, OpenAPI), natívna AWS integrácia a naše **predchádzajúce skúsenosti s Java ekosystémom**.

---

## Snímka 18 — Architektúra systému (po výbere)

> API teraz konkrétne beží na **Spring Boot**.

---

## Snímka 19 — Výber databázového systému

> Tretia voľba — **kam ukladať dáta**. Porovnávali sme sedem databáz: tri NoSQL a štyri relačné.

---

## Snímka 20 — NoSQL databázy ✗

> **MongoDB, Redis, Cassandra** nemajú natívnu podporu cudzích kľúčov. Pri šiestich prepojených entitách by sme museli integritu kontrolovať v aplikačnom kóde — **zbytočná komplexnosť**.

---

## Snímka 21 — Ostatné relačné databázy ✗

> **MySQL** má licenčné nejasnosti od Oraclu, **MariaDB** výrazne menšiu komunitu, **MS SQL Server** licenčné náklady a Windows orientáciu. Eliminované.

---

## Snímka 22 — PostgreSQL ✓

> Zvolili sme **PostgreSQL** — natívne cudzie kľúče, **JSONB pre flexibilné typy**, najrýchlejšie rastúca open-source databáza, prvotriedna podpora v Spring Data JPA a spravovaná verzia cez **AWS RDS**.

---

## Snímka 23 — Architektúra systému (po výbere)

> Databáza je teraz konkretizovaná na **PostgreSQL**.

---

## Snímka 24 — Výber úložiska súborov

> Štvrtá voľba — **kde ukladať PDF, obrázky a archívy** s maximom 50 MB na súbor. Päť kandidátov: lokálny FS, MinIO, Google Cloud, Azure Blob a Amazon S3.

---

## Snímka 25 — Eliminované možnosti ✗

> **Lokálny disk** nemá predpodpísané URL ani redundanciu, **MinIO** vyžaduje vlastnú infraštruktúru, **Google a Azure** by rozbili AWS stack — miešanie cloudov znamená dva systémy prístupov.

---

## Snímka 26 — Amazon S3 ✓

> Zvolili sme **Amazon S3** — natívne **predpodpísané URL** (klient sťahuje rovno zo S3, mimo náš server), automatické škálovanie bez limitu a **jednotná správa cez IAM** spolu s ostatnými AWS službami.

---

## Snímka 27 — Architektúra systému (po výbere)

> Úložisko súborov je teraz **Amazon S3**.

---

## Snímka 28 — Výber autentifikácie

> Piata voľba — **ako spravovať registráciu a prihlasovanie**. Heslá sú najcitlivejšie dáta, ktoré sme nechceli mať na vlastnej zodpovednosti.

---

## Snímka 29 — Eliminované možnosti ✗

> **Vlastné JWT** znamená kompletnú zodpovednosť za hashing a brute-force ochranu. **Keycloak** vyžaduje vlastný server a databázu. **Auth0** má B2B pricing mimo AWS ekosystém.

---

## Snímka 30 — Amazon Cognito ✓

> Zvolili sme **Amazon Cognito** — heslá nikdy nezíde z Cognita, **Spring Security automaticky validuje JWT cez JWKS endpoint**, free tier pokrýva **50 000 mesačných používateľov** a jednotné IAM s S3.

---

## Snímka 31 — Architektúra systému (po výbere)

> Autentifikácia je teraz **Amazon Cognito**.

---

## Snímka 32 — Výber cloudovej platformy

> Posledná voľba — **kde to celé spustíme**. Lokálne na vlastnom serveri, alebo cloud? A ak cloud, ktorý poskytovateľ?

---

## Snímka 33 — Eliminované možnosti ✗

> **VPS** znamená sysadmin prácu a žiadnu integráciu s Cognito a S3. **Azure a Google Cloud** by rozbili AWS stack a vznikla by **dvojnásobná správa prístupov**.

---

## Snímka 34 — Amazon Web Services ✓

> Zvolili sme **AWS** — **RDS** pre spravovanú PostgreSQL, **Elastic Beanstalk** pre nasadenie a kľúčová výhoda — **jednotná IAM politika** reguluje prístup k S3, Cognito aj RDS zároveň.

---

## Snímka 35 — Architektúra systému (finálna)

> Tu je **výsledok všetkých rozhodnutí** — Vue beží na Vercel a kompletný backend stack je na AWS, prepojený jednotným IAM.

---

## Snímka 36 — Testovanie výkonnosti

> Spravili sme **záťažové testovanie priamo na produkčnej AWS inštancii**. Identifikovali sme **N+1 problém** — 41 SQL dopytov na zobrazenie 20 príspevkov. Po **JOIN FETCH optimalizácii** počet dopytov kleslo na 1 a priepustnosť stúpla o **28 percent**.

---

## Snímka 37 — Záťažový test (live)

> Takto vyzeral **živý výstup** našej testovacej Java triedy počas 60-sekundového bombardovania API. Vidíte sto súbežných používateľov, mix GET a POST requestov, **cache-hits v zelenej** a jeden 429 rate-limit blok.

*(Nechaj log scrollovať ~5 sekúnd, audience si to pozrie.)*

---

## Snímka 38 — Bezpečnostná analýza

> Bezpečnosť sme riešili **trojúrovňovo** — AI sémantická analýza cez **Claude Code**, klasická statická **SpotBugs** a kontrola závislostí cez **OWASP Dependency-Check**. Žiadny kritický nález, **8 vyriešených, 2 vedome akceptovaných**.

---

## Snímka 39 — Bezpečnostná analýza (live)

> Tu vidíte **tri nástroje bežiace paralelne**. Vľavo Claude Code prechádza controllery, v strede SpotBugs skenuje bytecode, vpravo Dependency-Check porovnáva knižnice voči **NVD databáze 235 tisíc CVE záznamov**.

*(Pauza, nechaj nástroje "bežať" pred publikom ~5 sekúnd.)*

---

## Snímka 40 — Škálovateľnosť

> Architektúra je **bezstavová cez JWT**, takže horizontálne škálovanie nevyžaduje zmenu kódu. Aktuálny **AWS Free Tier postačuje** pre stovky študentov, pri raste stačí pridať inštancie za load balancer.

---

## Snímka 41 — Ukážka systému

> A toto je **živá produkčná inštancia** platformy. Bežne ňou používajú študenti našej katedry.

*(Krátko poklikať — login, predmety, príspevok. ~30 sekúnd demo.)*

---

## Snímka 42 — Dosiahnuté výsledky

> Stručný **checklist** toho, čo bolo reálne dodané — kompletný REST backend, autentifikácia, file upload, OpenAPI dokumentácia, bezpečnostný audit, záťažové testy a produkčné nasadenie na AWS.

---

## Snímka 43 — Zhodnotenie a záver

> **Všetky tri ciele sú splnené** — analyzovaný ekosystém, implementovaný funkčný backend, otestovaná výkonnosť, bezpečnosť aj škálovateľnosť. **Prínos práce** je praktická demonštrácia moderných technológií na reálnom projekte, ktorý dnes používajú študenti katedry.

---

## Snímka 44 — Otázky a pripomienky k práci

> Anticipovali sme otázku ohľadom **AWS Cognito vs vlastná správa používateľov**.
>
> **Hlavné výhody** — delegovaná bezpečnosť (hashing, brute-force, JWT s automatickou rotáciou), 50 000 MAU zdarma, jednotná správa cez IAM, natívna integrácia so Spring Security.
>
> **Hlavné riziká** — vendor lock-in, závislosť na dostupnosti AWS, obmedzená customizácia pre špeciálne autentifikačné flow a možný skok v nákladoch po prekročení free tier.
>
> Pre aktuálny rozsah projektu **výhody jednoznačne prevažujú**.

---

## Snímka 45 — Ďakujem za pozornosť

> **Ďakujem za pozornosť** a teším sa na vaše otázky.

---

## Možné dodatočné otázky komisie

**Otázka: Prečo monolit a nie mikroslužby?**
> Pri šiestich entitách a jednom vývojárovi by mikroslužby priniesli zásadnú réžiu — service discovery, API gateway, distribuované transakcie. Architektúra nemá byť komplexnejšia ako kód, ktorý zastrešuje.

**Otázka: Ako rieši systém N+1 problém?**
> Cez explicitné JPQL dopyty s `JOIN FETCH` — lazy loading sme nahradili vlastnými dopytmi, ktoré načítajú hlavnú entitu aj jej vzťahy v jednom SQL dopyte.

**Otázka: Ako by ste platformu rozšírili na celú univerzitu?**
> Rozšíril by sme dátový model o hierarchiu univerzita – fakulta – katedra – predmet, doplnil RBAC pre moderátorov katedier a presunul cache z Caffeine na zdieľaný Redis. Architektúra je na to pripravená vďaka bezstavovosti.

**Otázka: Čo by ste urobili inak?**
> Diagnostické logovanie Hibernate by sme zaviedoli od začiatku — N+1 by sme odhalili pri implementácii, nie až pri záťažovom testovaní. A integračné testy s reálnym Cognito mockom by sme pridali skôr.

**Otázka: Prečo PostgreSQL a nie MongoDB?**
> Dátový model má cudzie kľúče medzi šiestimi entitami. NoSQL by integritu presunul do aplikačnej vrstvy bez prínosu. PostgreSQL navyše ponúka JSONB pre flexibilné dáta a je najrýchlejšie rastúca open-source databáza.

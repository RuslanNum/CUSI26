# Semestrální práce: Architektonická zpráva projektu (AutoPoint)

> **Předmět:** Úvod do softwarového inženýrství (CUSI 2026/2027)
>
> **Autor:** Ruslan Naumov
>
> **Repozitář projektu:** https://github.com/RuslanNum/CUSI26
>
> **Nástroj pro správu požadavků (GitHub Projects / Kanban / Roadmap):** https://github.com/users/RuslanNum/projects/3
>
> **Verze dokumentu:** 1.1 (finální syntéza LAB 1 – LAB 3, sjednoceno k 30. 12. 2026)

## Kapitola 1: Úvod, Business Case a vstupní kontext

### 1.1 Shrnutí Business Case

**AutoPoint** je webová platforma určená pro správu online rezervací autoservisu a pneuservisu a pro průběžné sledování stavu oprav. Systém řeší typické problémy menších a středních servisů: neefektivní telefonické objednávání, riziko dvojitých rezervací v kalendáři dílny, ztrátu přehledu o historii oprav jednotlivých vozidel a nejasnost ohledně aktuálního stavu zakázky pro zákazníka.

**Hlavní uživatelé a přínos:**

* **Zákazník (řidič):** může si kdykoli online zaregistrovat vozidlo, vybrat volný termín podle reálné kapacity dílny, zaplatit zálohu online a sledovat průběh opravy v reálném čase včetně historie servisních úkonů.

* **Mechanik:** získává přehledný seznam přidělených zakázek, může snadno měnit jejich stav a evidovat potřebné díly bez ručního předávání papírových lístků.

* **Administrátor / servis:** snižuje administrativní zátěž na recepci, minimalizuje prostoje díky jasnému plánování a uchovává strukturovaná data o zákaznících i vozidlech.

### 1.2 Byznysové a systémové požadavky (vazba na cíle)

| Typ cíle | Popis | Vazba na řešení v AutoPoint | 
| ----- | ----- | ----- | 
| **Byznysový cíl 1** | Zjednodušení a zrychlení objednávání do servisu. | Samoobslužná online rezervace s kontrolou volných slotů 24/7. | 
| **Byznysový cíl 2** | Snížení počtu nedorozumění a telefonátů ohledně stavu opravy. | Automatické e-mailové notifikace a přehled stavů zakázky (`Nová` → `Hotovo`). | 
| **Byznysový cíl 3** | Budování dlouhodobé historie péče o vozidlo. | Centralizovaná evidence vozidel a dokončených objednávek v databázi. | 
| **Systémový cíl 1** | Snadná údržba a rozšiřitelnost aplikace. | Modulární architektura (FastAPI + PostgreSQL) a kontejnerizace (Docker). | 
| **Systémový cíl 2** | Bezpečnost uživatelských účtů a osobních dat. | Autentizace pomocí JWT, hashování hesel (`bcrypt`) a komunikace přes HTTPS. | 

### 1.3 Technologický a organizační rámec

* **Zvolený tech stack:**

  * **Backend:** Python 3.11+ s frameworkem **FastAPI** (vysoký výkon, automatická generace OpenAPI/Swagger dokumentace na `/docs`).

  * **Databáze:** Relační databáze **PostgreSQL** s ORM **SQLAlchemy** pro konzistentní práci s daty.

  * **Frontend:** Webové rozhraní (HTML/CSS/JS s možností rozšíření na React), které komunikuje s backendem přes REST API (JSON).

  * **Nasazení a nástroje:** Git, GitHub (Issues, Projects, Pull Requests), Docker a Docker Compose.

* **Způsob dokumentování:** Dokumentace je vedena přímo v repozitáři ve formátu **Markdown (`.md`)** a veškeré diagramy jsou vytvářeny jako kód (**Mermaid / *Diagrams as Code***). Tím je zajištěno snadné verzování změn spolu se zdrojovým kódem.

* **Způsob práce (Scrum / iterativní přístup):** Projekt je řízen iterativně v logických cyklech (Analýza → Návrh → Backend → Frontend → Testování). Průběh je sledován na veřejné Kanban tabuli a Roadmapě v GitHub Projects.

### 1.4 Onboardingový kontext (Iterace 0)

Pro rychlou orientaci nového člena týmu:

1. **Zdrojový kód a dokumentace:** vše se nachází v hlavním repozitáři [`RuslanNum/CUSI26`](https://github.com/RuslanNum/CUSI26).

2. **Struktura dokumentace:** dílčí výstupy jsou uloženy v repozitáři ve složce `docs/` (`lab2.md`, `lab3.md`, tato zpráva `semestralni_prace_fixed.md`).

3. **Správa práce:** aktuální úkoly, priority a časový plán jsou na tabuli [`AutoPoint – LAB2/LAB3`](https://github.com/users/RuslanNum/projects/3).

4. **Základní pojmy domény:** `User` (zákazník), `Car` (vozidlo), `ServiceType` (katalog úkonů), `ServiceOrder` (objednávka servisu), `Mechanic` (mechanik).

## Kapitola 2: Plán realizace a doménový základ

### 2.1 Přístup k realizaci a roadmapa

Práce je rozdělena do **5 logických cyklů (`Cycle`)**: `1. Analýza`, `2. Návrh`, `3. Backend`, `4. Frontend` a `5. Testování`.

* **Srovnání s lineárním (Waterfall) přístupem:** Na rozdíl od striktního waterfallu, kde nelze začít s vývojem bez kompletní finální specifikace všech detailů, umožňuje iterativní přístup v GitHub Projects postupné doručování a ověřování funkčních částí (např. nejprve autentizace a správa vozidel, poté rezervace a nakonec webové rozhraní a notifikace).

* **Roadmapa:** Všechny úkoly mají v GitHub Projects definované plánované `Start date` a `Target date` (říjen – listopad 2026). Úkoly `#3`–`#7` byly v tomto plánu dokončeny, zatímco zbývající implementační položky `#8`–`#12` zůstávají evidovány v `Backlogu` jako otevřené úkoly pro navazující dopracování po odevzdání architektonické zprávy.

### 2.2 Přehled úkolů (Kanban – 10 položek z LAB 2)

| ID | Název úkolu | Cyklus (Cycle) | Cílová komponenta | Stav v Kanbanu | Plánované období (Roadmap) | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| **#3** | Specifikace požadavků a návrh architektury | 1\. Analýza | Dokumentace | Done | 05.10 – 12.10.2026 | 
| **#4** | Návrh databázového schématu a UML diagramů tříd | 2\. Návrh | Databáze, UML | Done | 13.10 – 20.10.2026 | 
| **#5** | Inicializace repozitáře a nastavení FastAPI projektu | 3\. Backend | Backend API | Done | 21.10 – 27.10.2026 | 
| **#6** | Implementace registrace a přihlášení uživatele (JWT) | 3\. Backend | Auth Service | Done | 28.10 – 04.11.2026 | 
| **#7** | CRUD API pro správu vozidel uživatele (`Car`) | 3\. Backend | Backend API, DB | Done | 05.11 – 10.11.2026 | 
| **#8** | API pro vytvoření a správu objednávek servisu (`ServiceOrder`) | 3\. Backend | Backend API, DB | Backlog | 25.11 – 26.11.2026 | 
| **#9** | Logika kontroly volných termínů v servisu | 3\. Backend | Backend API | Backlog | 25.11 – 26.11.2026 | 
| **#10** | Tvorba základního webového rozhraní pro rezervaci | 4\. Frontend | Frontend Web App | Backlog | 26.11 – 27.11.2026 | 
| **#11** | Přehled stavu opravy pro zákazníka a mechanika | 4\. Frontend | Frontend Web App | Backlog | 26.11 – 27.11.2026 | 
| **#12** | Unit testy pro API objednávek a kontrola chyb | 5\. Testování | Backend API | Backlog | 27.11.2026 | 

### 2.3 Doménový model a klíčové třídy (UML Class Diagram)

Doménový model tvoří **5 hlavních tříd** (požadavek `> 3` splněn) a celkem **11 metod** (požadavek `> 4` splněn):

* `User` (2): `register()`, `login()`

* `Car` (2): `add_car()`, `get_service_history()`

* `ServiceType` (1): `get_available_slots()`

* `ServiceOrder` (4): `create_order()`, `change_status()`, `cancel_order()`, `calculate_price()`

* `Mechanic` (2): `assign_order()`, `complete_repair()`

```mermaid
classDiagram
    direction TB
    class User {
        +int id
        +string full_name
        +string email
        +string phone
        +string role
        +register() bool
        +login() string
    }

    class Car {
        +int id
        +string license_plate
        +string brand
        +string model
        +int year
        +add_car() bool
        +get_service_history() list
    }

    class ServiceType {
        +int id
        +string title
        +float base_price
        +int duration_minutes
        +get_available_slots(date) list
    }

    class ServiceOrder {
        +int id
        +datetime scheduled_date
        +string status
        +float total_price
        +create_order() bool
        +change_status(new_status) void
        +cancel_order() bool
        +calculate_price() float
    }

    class Mechanic {
        +int id
        +string name
        +string specialization
        +assign_order(order_id) void
        +complete_repair(order_id) void
    }

    User "1" --> "0..*" Car : vlastní
    Car "1" --> "0..*" ServiceOrder : má objednávky
    ServiceType "1" --> "0..*" ServiceOrder : definuje úkon
    Mechanic "1" --> "0..*" ServiceOrder : vyřizuje
```

**Hlavní funkcionality doménového modelu:**

1. **`register()` / `login()` (`User`)** – registrace zákazníka a ověření identity pro přístup do systému.

2. **`add_car()` / `get_service_history()` (`Car`)** – správa vozidel podle SPZ a zobrazení minulých oprav.

3. **`get_available_slots()` (`ServiceType`)** – výpočet volných časových oken podle délky úkonu a kapacity dílny.

4. **`create_order()` / `calculate_price()` / `change_status()` / `cancel_order()` (`ServiceOrder`)** – kompletní správa rezervace a výpočet ceny.

5. **`assign_order()` / `complete_repair()` (`Mechanic`)** – převzetí zakázky mechanikem a posun jejího stavu.

### 2.4 Základní workflow interakce (UML Sequence Diagram)

```mermaid
sequenceDiagram
    actor Zákazník as User
    participant Systém as ServiceOrder
    participant Služba as ServiceType
    actor Mechanik as Mechanic

    Zákazník->>Systém: login()
    Zákazník->>Služba: get_available_slots(datum)
    Služba-->>Zákazník: seznam volných termínů
    Zákazník->>Systém: create_order(auto, služba, termín)
    Systém->>Systém: calculate_price()
    Systém-->>Zákazník: potvrzení objednávky (stav: Nová)

    Mechanik->>Systém: assign_order(order_id)
    Systém->>Systém: change_status("V opravě")
    Mechanik->>Systém: complete_repair(order_id)
    Systém->>Systém: change_status("Hotovo")
    Systém-->>Zákazník: notifikace o dokončení opravy
```

## Kapitola 3: Návrh architektury systému

### 3.1 Workflow – behaviorální pohled na procesy (UML Activity Diagram)

```mermaid
flowchart TD
    subgraph Zakaznik [Zákazník]
        A([Start]) --> B[Přihlášení / Registrace]
        B --> C[Výběr vozidla a typu služby]
        C --> D[Výběr data a času]
        G[Zadání platby zálohy]
        M[Převzetí vozidla]
        Z([Konec])
    end

    subgraph System [Systém AutoPoint]
        E{Je termín volný?}
        F[Vytvoření objednávky: stav Nová]
        H{Platba úspěšná?}
        I[Stav: Potvrzeno + e-mail]
        I2[Stav: Čeká na platbu]
        L[Notifikace e-mailem o dokončení]
    end

    subgraph Mechanik [Mechanik]
        J[Převzetí zakázky: stav V opravě]
        K[Dokončení opravy: stav Hotovo]
    end

    D --> E
    E -- Ne --> D
    E -- Ano --> F
    F --> G
    G --> H
    H -- Ne --> I2
    I2 --> G
    H -- Ano --> I
    I --> J
    J --> K
    K --> L
    L --> M
    M --> Z
```

**Komentář:** Diagram zachycuje hlavní byznys proces napříč rolemi (**Zákazník**, **Systém**, **Mechanik**). Rozhodovací uzly (`Je termín volný?` a `Platba úspěšná?`) zabraňují dvojitým rezervacím a zajišťují, že zakázka postoupí do dílny až po validním potvrzení.

### 3.2 Action – změny stavů entity (UML State Machine Diagram)

```mermaid
stateDiagram-v2
    [*] --> Nova : create_order()
    Nova --> Potvrzeno : webhook platby OK / assign_slot()
    Nova --> Zruseno : cancel_order() [timeout 30 min / zákazník]
    Potvrzeno --> V_oprave : assign_order() [mechanik]
    Potvrzeno --> Zruseno : cancel_order() [> 24h před termínem]
    V_oprave --> Ceka_na_dily : request_parts() [mechanik]
    Ceka_na_dily --> V_oprave : parts_delivered()
    V_oprave --> Hotovo : complete_repair()
    Hotovo --> Vydano : handover_car() [předání + doplatek]
    Vydano --> [*]
    Zruseno --> [*]
```

**Komentář:** Stavový diagram definuje přesná pravidla životního cyklu entity `ServiceOrder`. Vizuálně zobrazený mezikrok `Čeká na platbu` z Activity diagramu je v tomto stavovém stroji chápán jako podstav stavu `Nova` (do doby příchodu webhooku z platební brány nebo vypršení 30minutového timeoutu). Každý přechod je řízen konkrétní událostí nebo oprávněnou akcí role a omezuje nežádoucí stavy (např. objednávku nelze zrušit poté, co už je ve stavu `V_oprave`).

### 3.3 Komponentová architektura (strukturální pohled)

```mermaid
flowchart LR
    FE["Frontend Web App<br/>(HTML/CSS/JS / React)"]
    API["Backend API<br/>(Python / FastAPI)"]
    AUTH["Auth Service<br/>(JWT / bcrypt)"]
    DB[("Databáze<br/>(PostgreSQL)")]

    FE -- "REST API (HTTPS / JSON)" --> API
    API -- "ověřování tokenů (internal interface)" --> AUTH
    AUTH -- "čtení/zápis uživatelů (SQLAlchemy)" --> DB
    API -- "CRUD operace (SQLAlchemy / SQL)" --> DB
```

| Komponenta | Odpovědnost | Rozhraní (Interfaces) | 
| ----- | ----- | ----- | 
| **Frontend Web App** | Uživatelské rozhraní pro zákazníka (rezervace, auta, historie) i mechanika (správa zakázek). | Konzumuje REST API přes HTTPS/JSON. | 
| **Backend API (FastAPI)** | Obchodní logika: správa vozidel, výpočet volných slotů, objednávky, výpočet ceny, řízení stavů. | OpenAPI/REST endpointy (`/api/cars`, `/api/orders`, `/api/services`). | 
| **Auth Service** | Registrace, přihlášení, hashování hesel (`bcrypt`), vydávání a validace JWT tokenů, kontrola rolí (RBAC). | Interní rozhraní + endpointy `/api/auth/register`, `/api/auth/login`. | 
| **Databáze (PostgreSQL)** | Trvalé a konzistentní uložení všech doménových entit a objednávek. | SQL rozhraní přes ORM SQLAlchemy (port 5432, interní síť). | 

**Komentář:** Oddělení modulu `Auth Service` od aplikační logiky `Backend API` zvyšuje přehlednost kódu, usnadňuje bezpečnostní audit a podporuje budoucí horizontální škálování.

### 3.4 Integrační architektura (okolí systému – C4 Context)

```mermaid
flowchart TB
    U["Zákazník / Mechanik<br/>(Webový prohlížeč)"]
    SYS["AutoPoint System<br/>(Frontend + Backend API + DB)"]
    PAY["Platební brána<br/>(Stripe API)"]
    MAIL["E-mailová služba<br/>(SMTP server)"]
    MAP["Externí registr / API<br/>(Ověření SPZ / VIN)"]

    U -- "HTTPS / JSON (REST API)" --> SYS
    SYS -- "HTTPS / JSON (REST POST platba)" --> PAY
    PAY -- "HTTPS / JSON (Webhook: stav platby)" --> SYS
    SYS -- "SMTP / TLS (HTML/text e-mail)" --> MAIL
    SYS -- "HTTPS / JSON (REST GET údaje vozu)" --> MAP
```

| Externí systém | Směr toku dat | Protokol | Datový formát | Účel integrace | 
| ----- | ----- | ----- | ----- | ----- | 
| **Platební brána (Stripe)** | Obousměrný | HTTPS REST + Webhook | JSON | Zpracování online zálohy a automatické potvrzení platby. | 
| **SMTP server** | Odchozí (Systém → SMTP) | SMTP / TLS | MIME (HTML/Text) | Odesílání potvrzení rezervace a notifikace o dokončení opravy. | 
| **Externí VIN/SPZ API** | Odchozí požadavek + odpověď | HTTPS REST | JSON | Předvyplnění značky, modelu a roku výroby podle SPZ. | 

**Komentář:** Externí integrace jsou navrženy asynchronně (webhook u plateb, fronta pro odesílání e-mailů), aby případný výpadek služby třetí strany nezablokoval jádro systému AutoPoint.

## Kapitola 4: Specifikace a správa požadavků

### 4.1 Nástroj a metodika správy

* **Zvolený nástroj:** **GitHub Issues + GitHub Projects** ([veřejná tabule AutoPoint](https://github.com/users/RuslanNum/projects/3), nastavená s právy pro čtení pro hodnotitele).

* **Zdůvodnění volby:** Přímá integrace s repozitářem `CUSI26`, nulové licenční náklady, podpora Kanbanu i Roadmapy a možnost párování Issues s commity a Pull Requesty.

* **Životní cyklus požadavku:** `Návrh` → `Schváleno` → `V realizaci` → `Otestováno` → `Hotovo`.

* **Evidované atributy:** `ID`, `Název`, `Popis`, `Typ` (User Story / Funkční / Systémový / Nefunkční), `Priorita (MoSCoW)`, `Stav`, `Vazba na komponentu`.

### 4.2 Katalog požadavků (Export tabulek)

#### A. Uživatelské požadavky (User Stories – 5 ks)

| ID | User Story | Akceptační kritéria | Priorita (MoSCoW) | Komponenta | Stav | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| **US-01** | Jako **zákazník** chci se zaregistrovat a přihlásit, abych mohl spravovat svá vozidla a objednávky. | Registrace vyžaduje jméno, e-mail a heslo; po přihlášení vrátí platný JWT token; neplatné údaje vrátí chybu 401. | Must | Auth Service | Hotovo | 
| **US-02** | Jako **zákazník** chci přidat své auto do profilu podle SPZ, abych nemusel údaje vyplňovat při každé rezervaci. | Uložení SPZ, značky, modelu a roku výroby; auto se zobrazí v seznamu vozidel uživatele. | Must | Backend API, DB | V realizaci | 
| **US-03** | Jako **zákazník** chci vidět volné termíny pro vybranou službu, abych si mohl objednat servis bez telefonování. | Kalendář zobrazuje pouze volné sloty respektující délku úkonu; obsazený slot nelze vybrat. | Must | Frontend, Backend API | Návrh | 
| **US-04** | Jako **mechanik** chci změnit stav zakázky na „V opravě“ nebo „Hotovo“, abych informoval zákazníka o průběhu. | Změnu stavu může provést jen role `Mechanik`; změna se uloží do DB a odešle e-mail zákazníkovi. | Must | Frontend, Backend API | Návrh | 
| **US-05** | Jako **zákazník** chci vidět historii oprav svého vozidla, abych měl přehled o provedeném servisu a cenách. | Seznam zobrazuje datum, typ služby, stav a konečnou cenu všech dokončených objednávek daného auta. | Should | Frontend, DB | Návrh | 

#### B. Funkční požadavky (8 ks)

| ID | Popis požadavku | Priorita (MoSCoW) | Komponenta | Stav | 
| ----- | ----- | ----- | ----- | ----- | 
| **FR-01** | Systém musí umožnit registraci nového uživatele s unikátním e-mailem a rolí `Zákazník`. | Must | Auth Service | Hotovo | 
| **FR-02** | Systém musí umožnit autentizaci uživatele a vydání JWT přístupového tokenu. | Must | Auth Service | Hotovo | 
| **FR-03** | Systém musí umožnit operace CRUD (vytvoření, zobrazení, úpravu, smazání) nad vozidly přihlášeného uživatele. | Must | Backend API, DB | V realizaci | 
| **FR-04** | Systém musí umožnit výpočet volných časových slotů podle typu služby (`duration_minutes`) a již existujících objednávek. | Must | Backend API | Schváleno | 
| **FR-05** | Systém musí umožnit vytvoření servisní objednávky (`ServiceOrder`) a automaticky vypočítat orientační cenu. | Must | Backend API, DB | Schváleno | 
| **FR-06** | Systém musí umožnit integraci online platby zálohy přes platební bránu a zpracovat potvrzení přes webhook. | Should | Backend API | Návrh | 
| **FR-07** | Systém musí umožnit mechanikovi měnit stav objednávky podle povolených přechodů (State Machine). | Must | Backend API | Návrh | 
| **FR-08** | Systém musí odeslat automatickou e-mailovou notifikaci zákazníkovi při potvrzení objednávky a při změně stavu na `Hotovo`. | Should | Backend API | Návrh | 

#### C. Systémové požadavky (4 ks)

| ID | Popis požadavku | Priorita (MoSCoW) | Komponenta | Stav | 
| ----- | ----- | ----- | ----- | ----- | 
| **SR-01** | Backend musí běžet v prostředí Python 3.11+ s frameworkem FastAPI a podporovat automatickou OpenAPI/Swagger dokumentaci (`/docs`). | Must | Backend API | Hotovo | 
| **SR-02** | Webové rozhraní musí být responzivní a plně funkční v aktuálních verzích prohlížečů Google Chrome, Mozilla Firefox a Microsoft Edge. | Must | Frontend | Schváleno | 
| **SR-03** | Relační databáze PostgreSQL musí být zálohována automaticky 1× denně s uchováním záloh po dobu alespoň 14 dní. | Should | DB | Návrh | 
| **SR-04** | Aplikace musí být nasaditelná pomocí kontejnerů Docker a Docker Compose pro jednotné lokální i produkční prostředí. | Could | Všechny komponenty | Návrh | 

#### D. Nefunkční požadavky (4 ks)

| ID | Kategorie | Měřitelný popis požadavku | Priorita (MoSCoW) | Komponenta | Stav | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| **NFR-01** | Výkon / Odezva | Odezva 95 % REST API požadavků musí být **do 300 ms** při běžném zatížení do 50 souběžných uživatelů. | Must | Backend API | Schváleno | 
| **NFR-02** | Bezpečnost | Hesla musí být ukládána výhradně jako hash algoritmem **bcrypt (cost ≥ 10)** a veškerá komunikace musí probíhat přes **HTTPS (TLS 1.2+)**. | Must | Auth Service, API | Hotovo | 
| **NFR-03** | Dostupnost | Cílová dostupnost webové aplikace musí být alespoň **99,5 %** měsíčně (mimo plánovanou údržbu). | Should | Všechny komponenty | Návrh | 
| **NFR-04** | Škálovatelnost | Architektura bezstavového API musí umožnit horizontální škálování (spuštění ≥ 2 replik kontejneru za load balancerem) bez ztráty uživatelské session. | Could | Backend API | Návrh | 

## Kapitola 5: Závěr a sebereflexe konzistence

### 5.1 Zhodnocení stavu návrhu

Architektonický návrh projektu **AutoPoint** je v současné fázi konzistentní a plně připravený pro dokončení backendové i frontendové implementace. Všechny požadavky jsou navázány na konkrétní komponenty architektury, doménový model pokrývá klíčové entity a integrační rozhraní jsou navržena tak, aby neblokovala chod jádra systému.

### 5.2 Syntéza a sjednocení nesouladů mezi LAB 1, LAB 2 a LAB 3

Při sjednocování dílčích cvičení do této zprávy byly odhaleny a upraveny následující detaily:

* **Stavy objednávky (`ServiceOrder`):** V LAB 2 se v sekvenčním diagramu používaly pouze 3 základní stavy (`Nová` → `V opravě` → `Hotovo`). V LAB 3 a v této zprávě byly sjednoceny a rozšířeny ve stavovém diagramu o reálné stavy `Potvrzeno`, `Čeká na díly`, `Vydáno` a `Zrušeno` (přičemž `Čeká na platbu` z Activity diagramu je ošetřeno jako podstav stavu `Nová`).

* **Časový plán (Roadmap):** Tabulka zachovává přesné plánované termíny z GitHub Projects (`25.11 – 27.11.2026`). U nedokončených úkolů `#8`–`#12` je explicitně uvedeno, že zůstávají v `Backlogu` jako otevřené položky k realizaci v navazující fázi po odevzdání dokumentace.

* **Terminologie a role:** V tabulkách požadavků byly sjednoceny názvy rolí (`Zákazník`, `Mechanik`), názvy komponent (`Auth Service`, `Backend API`, `Frontend Web App`, `Databáze`) a opraveno formátování matematických symbolů (`≥ 10`, `≥ 2`).

### 5.3 Hlavní rizika a otevřené otázky

| Riziko / Otevřená otázka | Dopad | Navrhované řešení | 
| ----- | ----- | ----- | 
| **Dostupnost externího VIN/SPZ API** | Zákazník nemůže předvyplnit údaje o vozidle. | Ponechat možnost ručního zadání údajů o autě jako záložní scénář. | 
| **Výpadek platební brány nebo e-mailu** | Zpoždění potvrzení rezervace. | Asynchronní zpracování přes frontu / retry mechanismus a možnost dodatečné platby. | 
| **Konflikt rezervací (race condition)** | Dva uživatelé vyberou stejný slot ve stejnou sekundu. | Databázová transakce s unikátním omezením (lock) nad časovým slotem a zvedákem. | 
| **Ochrana osobních údajů (GDPR)** | Právní riziko při uchovávání kontaktů a SPZ. | Minimální rozsah ukládaných dat, šifrovaný přenos (HTTPS) a možnost smazání účtu uživatelem. |
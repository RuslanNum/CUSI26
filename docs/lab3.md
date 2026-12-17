# LAB 3 – Architektura systému a katalog požadavků (AutoPoint)

> **Předmět:** Úvod do softwarového inženýrství (CUSI 2026/2027)  
> **Autor:** Ruslan Naumov  
> **Repozitář:** https://github.com/RuslanNum/CUSI26  
> **Správa požadavků (Kanban & Issues):** https://github.com/users/RuslanNum/projects/3

---

## 1. Kontext (Business Case)

**AutoPoint** je webová platforma pro správu online rezervací autoservisu a pneuservisu. Řeší problém neefektivního telefonického objednávání, ztráty informací o historii oprav a nejasného stavu zakázky pro zákazníka. Systém umožňuje řidičům registrovat svá vozidla, vybrat volný termín podle kapacity dílny, online zaplatit zálohu a sledovat průběh opravy v reálném čase, zatímco mechanici a administrátor mají přehledný nástroj pro řízení zakázek.

---

## 2. Architektura systému

### 2.1 Systémová architektura – Workflow (UML Activity diagram)

Diagram zachycuje hlavní byznys proces vytvoření a vyřízení servisní objednávky napříč rolemi (**Zákazník**, **Systém**, **Mechanik**) včetně kontroly volného termínu a větvení při neúspěšné platbě.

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

**Komentář:** Proces pokrývá celý životní cyklus od rezervace až po předání vozu. Klíčovým rozhodovacím bodem je kontrola dostupnosti slotu (`Je termín volný?`) a ověření platby (`Platba úspěšná?`), čímž se předchází dvojitým rezervacím.

---

### 2.2 Systémová architektura – Action (UML State Machine diagram)

Diagram popisuje detailní změny stavů hlavní entity **`ServiceOrder`** (servisní objednávka) v reakci na akce uživatele, platební brány a mechanika.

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

**Komentář:** Každý přechod stavu je vázán na konkrétní akci/událost (např. webhook z platební brány nebo kliknutí mechanika). Zrušení objednávky je povoleno pouze před zahájením opravy.

---

### 2.3 Komponentová architektura (strukturální pohled)

Systém je rozdělen do 4 logických modulů s jasně oddělenou odpovědností a definovanými rozhraními.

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
|---|---|---|
| **Frontend Web App** | Uživatelské rozhraní pro zákazníka (rezervace, přehled aut, sledování stavu) i mechanika (správa zakázek). | Konzumuje REST API přes HTTPS/JSON. |
| **Backend API (FastAPI)** | Obchodní logika: správa vozidel, výpočet volných slotů, tvorba objednávek, výpočet ceny, řízení stavů. | Exponuje OpenAPI/REST endpointy (`/api/cars`, `/api/orders`, `/api/services`). |
| **Auth Service** | Registrace, přihlášení, hashování hesel (`bcrypt`), vydávání a validace JWT tokenů, kontrola rolí (RBAC). | Interní rozhraní + endpointy `/api/auth/register`, `/api/auth/login`. |
| **Databáze (PostgreSQL)** | Trvalé a konzistentní uložení uživatelů, vozidel, typů služeb, mechaniků a servisních objednávek. | SQL rozhraní přes ORM SQLAlchemy (port 5432, interní síť). |

**Komentář:** Oddělení autentizace (`Auth Service`) od byznys logiky (`Backend API`) usnadňuje bezpečnostní audit a případné budoucí škálování.

---

### 2.4 Integrační architektura (okolí systému – C4 Context)

Diagram znázorňuje zapojení systému **AutoPoint** do okolního prostředí, externí služby třetích stran, směry toku dat, protokoly a formáty.

```mermaid
flowchart TB
    U["Zákazník / Mechanik<br/>(Webový prohlížeč)"]
    SYS["AutoPoint System<br/>(Frontend + Backend API + DB)"]
    PAY["Platební brána<br/>(Stripe API)"]
    MAIL["E-mailová služba<br/>(SMTP server)"]
    MAP["Externí registr / API<br/>(Overení SPZ / VIN)"]

    U -- "HTTPS / JSON (REST API)" --> SYS
    SYS -- "HTTPS / JSON (REST POST platba)" --> PAY
    PAY -- "HTTPS / JSON (Webhook: stav platby)" --> SYS
    SYS -- "SMTP / TLS (HTML/text e-mail)" --> MAIL
    SYS -- "HTTPS / JSON (REST GET údaje vozu)" --> MAP
```

| Externí systém | Směr toku dat | Protokol | Datový formát | Účel integrace |
|---|---|---|---|---|
| **Platební brána (Stripe)** | Obousměrný | HTTPS REST + Webhook | JSON | Zpracování online zálohy a automatické potvrzení platby. |
| **SMTP server** | Odchozí (Systém → SMTP) | SMTP / TLS | MIME (HTML/Text) | Odesílání potvrzení rezervace a notifikace o dokončení opravy. |
| **Externí VIN/SPZ API** | Odchozí požadavek + odpověď | HTTPS REST | JSON | Předvyplnění značky, modelu a roku výroby podle zadané SPZ. |

**Komentář:** Externí integrace jsou navrženy asynchronně (webhook u plateb, fronta pro e-maily), aby výpadek služby třetí strany nezablokoval chod jádra systému.

---

## 3. Specifikace a správa požadavků

### 3.1 Návrh správy požadavků

* **Zvolený nástroj:** **GitHub Issues + GitHub Projects** ([AutoPoint – LAB2/LAB3](https://github.com/users/RuslanNum/projects/3)).
* **Zdůvodnění volby:** Nástroj je přímo integrovaný s repozitářem kódu (`CUSI26`), nevyžaduje externí licence, podporuje Kanban i Roadmapu a umožňuje přímé propojení požadavků (Issues) s commity a Pull Requesty.
* **Životní cyklus požadavku:** `Návrh` → `Schváleno` → `V realizaci` → `Otestováno` → `Hotovo`.
* **Evidované atributy každého požadavku:** `ID`, `Název`, `Popis`, `Typ` (User Story / Funkční / Systémový / Nefunkční), `Priorita (MoSCoW)`, `Stav`, `Vazba na komponentu`.

---

### 3.2 Katalog požadavků (Export tabulky)

#### A. Uživatelské požadavky (User Stories – 5 ks)

| ID | User Story | Akceptační kritéria | Priorita (MoSCoW) | Komponenta | Stav |
|---|---|---|---|---|---|
| **US-01** | Jako **zákazník** chci se zaregistrovat a přihlásit, abych mohl spravovat svá vozidla a objednávky. | Registrace vyžaduje jméno, e-mail a heslo; po přihlášení vrátí platný JWT token; neplatné údaje zobrazí chybu 401. | Must | Auth Service | Hotovo |
| **US-02** | Jako **zákazník** chci přidat své auto do profilu podle SPZ, abych nemusel údaje vyplňovat při každé rezervaci. | Uložení SPZ, značky, modelu a roku výroby; auto se zobrazí v seznamu vozidel uživatele. | Must | Backend API, DB | V realizaci |
| **US-03** | Jako **zákazník** chci vidět volné termíny pro vybranou službu, abych si mohl objednat servis bez telefonování. | Kalendář zobrazuje pouze volné sloty respektující délku úkonu; obsazený slot nelze vybrat. | Must | Frontend, Backend API | Návrh |
| **US-04** | Jako **mechanik** chci změnit stav zakázky na „V opravě“ nebo „Hotovo“, abych informoval zákazníka o průběhu. | Změnu stavu může provést jen role `Mechanic`; změna se uloží do DB a odešle e-mail zákazníkovi. | Must | Frontend, Backend API | Návrh |
| **US-05** | Jako **zákazník** chci vidět historii oprav svého vozidla, abych měl přehled o provedeném servisu a cenách. | Seznam zobrazuje datum, typ služby, stav a konečnou cenu všech dokončených objednávek daného auta. | Should | Frontend, DB | Návrh |

#### B. Funkční požadavky (8 ks)

| ID | Popis požadavku | Priorita (MoSCoW) | Komponenta | Stav |
|---|---|---|---|---|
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
|---|---|---|---|---|
| **SR-01** | Backend musí běžet v prostředí Python 3.11+ s frameworkem FastAPI a podporovat automatickou OpenAPI/Swagger dokumentaci (`/docs`). | Must | Backend API | Hotovo |
| **SR-02** | Webové rozhraní musí být responzivní a plně funkční v aktuálních verzích prohlížečů Google Chrome, Mozilla Firefox a Microsoft Edge. | Must | Frontend | Schváleno |
| **SR-03** | Relační databáze PostgreSQL musí být zálohována automaticky 1× denně s uchováním záloh po dobu alespoň 14 dní. | Should | DB | Návrh |
| **SR-04** | Aplikace musí být nasaditelná pomocí kontejnerů Docker a Docker Compose pro jednotné lokální i produkční prostředí. | Could | Všechny komponenty | Návrh |

#### D. Nefunkční požadavky (4 ks)

| ID | Kategorie | Měřitelný popis požadavku | Priorita (MoSCoW) | Komponenta | Stav |
|---|---|---|---|---|---|
| **NFR-01** | Výkon / Odezva | Odezva 95 % REST API požadavků musí být **do 300 ms** při běžném zatížení do 50 souběžných uživatelů. | Must | Backend API | Schváleno |
| **NFR-02** | Bezpečnost | Hesla musí být ukládána výhradně jako hash algoritmem **bcrypt (cost ≥ 10)** a veškerá komunikace musí probíhat přes **HTTPS (TLS 1.2+)**. | Must | Auth Service, API | Hotovo |
| **NFR-03** | Dostupnost | Cílová dostupnost webové aplikace musí být alespoň **99,5 %** měsíčně (mimo plánovanou údržbu). | Should | Všechny komponenty | Návrh |
| **NFR-04** | Škálovatelnost | Architektura bezstavového API musí umožnit horizontální škálování (spuštění ≥ 2 replik kontejneru za load balancerem) bez ztráty uživatelské session. | Could | Backend API | Návrh |

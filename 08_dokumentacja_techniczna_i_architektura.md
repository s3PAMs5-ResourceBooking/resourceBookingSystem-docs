# 08. Dokumentacja Techniczna i Architektura Systemu

> **Wymaganie zaliczeniowe:** G — Stworzenie dokumentacji technicznej projektu: opis, założenia, diagramy architektoniczne, model bazy danych, sprawy techniczne oraz szczegółowy opis funkcjonowania aplikacji.

---

## 1. Architektura Systemu (Diagramy C4)

Architekturę systemu zaprojektowano zgodnie ze standardem modelowania **C4 (Context, Containers, Components, Code)**, zapewniając przejrzysty podział odpowiedzialności pomiędzy warstwami.

### 1.1. Poziom 1: Diagram Kontekstu Systemu (System Context)

```mermaid
flowchart TB
    subgraph Aktorzy
        USER["<b>Użytkownik (Pracownik/Student)</b><br/>Rezerwuje sale, pojazdy, sprzęt; przegląda kalendarz"]
        ADMIN["<b>Administrator Zasobów</b><br/>Zarządza katalogiem, zatwierdza wnioski, analizuje statystyki"]
    end

    subgraph System
        RBS["<b>Resource Booking System</b><br/>System rezerwacji współdzielonych zasobów i pomieszczeń"]
    end

    subgraph Systemy Zewnętrzne
        GOOGLE["<b>Google OAuth 2.0</b><br/>Logowanie społecznościowe"]
        GITHUB["<b>GitHub OAuth 2.0</b><br/>Logowanie deweloperskie"]
        EXT_CAL["<b>Klient iCalendar</b><br/>Google Calendar, Apple iCal, Outlook"]
    end

    USER -->|HTTPS / Przeglądarka| RBS
    ADMIN -->|HTTPS / Przeglądarka| RBS
    RBS -->|Uwierzytelnianie federacyjne| GOOGLE
    RBS -->|Uwierzytelnianie federacyjne| GITHUB
    EXT_CAL -->|Pobieranie feedu .ics| RBS
```

---

### 1.2. Poziom 2: Diagram Kontenerów (Container Diagram)

Całość środowiska uruchomieniowego tworzy 5 kontenerów połączonych w dedykowanej sieci wirtualnej Docker:

```mermaid
flowchart TB
    subgraph "Przeglądarka Klienta"
        SPA["<b>Frontend SPA</b><br/>React 18 + Vite + MUI<br/>Port: 5173 / 80"]
    end

    subgraph "Infrastruktura Docker (Docker Compose)"
        API["<b>Backend Application</b><br/>Java 21, Spring Boot 3.5+<br/>REST API, OAuth2 Resource Server<br/>Port: 8080"]
        KEYCLOAK["<b>Serwer Tożsamości Keycloak 26</b><br/>IAM, OAuth2, OIDC, Realm Export<br/>Port: 8180"]
        POSTGRES["<b>Baza Danych PostgreSQL 16</b><br/>Relacje, JSONB, btree_gist, Flyway<br/>Port: 5432"]
        MAILPIT["<b>Serwer SMTP Mailpit</b><br/>Przechwytywanie i podgląd e-maili w dev<br/>Port: 1025 (SMTP) / 8025 (Web UI)"]
    end

    SPA -->|1. Autoryzacja PKCE| KEYCLOAK
    SPA -->|2. REST API + Bearer JWT| API
    API -->|3. Weryfikacja podpisu JWKS| KEYCLOAK
    API -->|4. Keycloak Admin API| KEYCLOAK
    API -->|5. SQL (JPA / JDBC)| POSTGRES
    API -->|6. SMTP (Powiadomienia)| MAILPIT
```

---

### 1.3. Poziom 3: Diagram Komponentów Backendu (Component Diagram)

Backend aplikacji został zorganizowany w oparciu o architekturę **modularnego monolitu** (*Modular Monolith*, szczegółowo uzasadnioną w [ADR-003](./adr/ADR-003-styl-architektoniczny-systemu.md)):

```mermaid
flowchart TD
    subgraph "Moduł REST API / Kontrolery"
        CTRL_RES["ResourceController<br/>/api/resources/**"]
        CTRL_RSV["ReservationController<br/>/api/reservations/**"]
        CTRL_WAIT["WaitlistController<br/>/api/waitlist/**"]
        CTRL_ADM["AdminController<br/>/api/admin/**"]
    end

    subgraph "Moduł Logiki Domenowej (Services & Rules)"
        SRV_RSV["ReservationService<br/>Orkiestracja transakcyjna"]
        VAL_POL["ReservationPolicyValidator<br/>Wzorzec Strategy (reguły)"]
        SRV_WAIT["WaitlistService<br/>Obsługa zwolnień (SKIP LOCKED)"]
        SRV_STAT["StatsService<br/>Agregacje SQL utylizacji"]
        RULE_ADV["MinAdvanceRule"]
        RULE_DUR["MaxDurationRule"]
        RULE_WIN["AvailabilityWindowRule"]
        RULE_GRP["GroupAccessRule"]
    end

    subgraph "Moduł Integracji i Zdarzeń"
        EVENT_PUB["ApplicationEventPublisher<br/>SlotReleasedEvent"]
        NOTIF_SRV["NotificationService<br/>Wysyłka e-mail i in-app"]
    end

    subgraph "Warstwa Danych (Spring Data JPA Repositories)"
        REPO_RES["ResourceRepository"]
        REPO_RSV["ReservationRepository<br/>Exclusion Constraint Handler"]
        REPO_WAIT["WaitlistRepository"]
    end

    CTRL_RSV --> SRV_RSV
    SRV_RSV --> VAL_POL
    VAL_POL --> RULE_ADV
    VAL_POL --> RULE_DUR
    VAL_POL --> RULE_WIN
    VAL_POL --> RULE_GRP
    SRV_RSV --> REPO_RSV
    SRV_RSV --> EVENT_PUB
    EVENT_PUB -->|AFTER_COMMIT| SRV_WAIT
    SRV_WAIT --> REPO_WAIT
    SRV_WAIT --> NOTIF_SRV
```

---

## 2. Model Danych (PostgreSQL 16) — Diagram ERD

Baza danych systemu składa się z **11 relacyjnych tabel** zarządzanych przez migracje Flyway (zob. [ADR-008](./adr/ADR-008-wersjonowanie-i-migracje-bazy-danych.md)). Cechy specyficzne dla danego typu zasobu przechowywane są w wydajnym formacie binarnym `JSONB` w modelu hybrydowym (zob. [ADR-004](./adr/ADR-004-model-przechowywania-atrybutow-zasobow.md)).

```mermaid
erDiagram
    app_user ||--o{ reservation : "posiada"
    app_user ||--o{ waitlist_entry : "oczekuje"
    app_user ||--o{ notification : "otrzymuje"
    app_user ||--o{ reservation_series : "tworzy"
    
    resource_type ||--o{ resource : "klasyfikuje"
    
    resource ||--o{ resource_photo : "posiada galerie"
    resource ||--o{ availability_window : "okresla dostepnosc"
    resource ||--o{ resource_allowed_group : "ogranicza dostep"
    resource ||--o{ reservation : "jest rezerwowany"
    resource ||--o{ reservation_series : "jest powtarzany"
    resource ||--o{ waitlist_entry : "kolejkuje"
    
    reservation_series ||--o{ reservation : "generuje instancje"

    app_user {
        bigint id PK
        varchar keycloak_id UK "Claim sub z JWT"
        varchar email
        varchar first_name
        varchar last_name
        boolean blocked
        varchar ical_token UK
        timestamp created_at
    }

    resource_type {
        bigint id PK
        varchar code UK "np. ROOM, CAR, LAPTOP"
        varchar name
        text description
        jsonb attribute_schema "Schemat pol dynamicznych"
        timestamp created_at
    }

    resource {
        bigint id PK
        bigint type_id FK
        varchar name
        text description
        varchar location
        jsonb attributes "Wartosci cech dynamicznych"
        boolean requires_approval
        integer max_duration_min
        integer min_advance_min
        boolean is_active
        integer version "Optimistic Locking"
        timestamp created_at
    }

    resource_photo {
        bigint id PK
        bigint resource_id FK
        varchar storage_path
        varchar content_type
        integer sort_order
    }

    availability_window {
        bigint id PK
        bigint resource_id FK
        smallint day_of_week "1=Pon, 7=Niedz"
        time start_time
        time end_time
    }

    resource_allowed_group {
        bigint id PK
        bigint resource_id FK
        varchar group_path "np. /kadra, /studenci"
    }

    reservation_series {
        bigint id PK
        bigint user_id FK
        bigint resource_id FK
        text rrule "Standard RFC 5545"
        timestamptz first_start_at
        integer duration_min
        timestamp created_at
    }

    reservation {
        bigint id PK
        bigint resource_id FK
        bigint user_id FK
        bigint series_id FK "Nullable"
        timestamptz start_at
        timestamptz end_at
        varchar title
        varchar status "PENDING, APPROVED, REJECTED, CANCELLED"
        integer version "Optimistic Locking"
        timestamp created_at
        timestamp decided_at
        timestamp cancelled_at
    }

    waitlist_entry {
        bigint id PK
        bigint resource_id FK
        bigint user_id FK
        timestamptz start_at
        timestamptz end_at
        varchar status "WAITING, NOTIFIED, FULFILLED, EXPIRED, CANCELLED"
        timestamp notified_at
        timestamp created_at
    }

    notification {
        bigint id PK
        bigint user_id FK
        varchar type "EMAIL, IN_APP"
        varchar title
        text body
        timestamp read_at
        timestamp created_at
    }

    audit_log {
        bigint id PK
        timestamp occurred_at
        varchar actor_id "ID uzytkownika lub SYSTEM"
        varchar action "RESERVATION_CREATED itp."
        varchar entity_type
        varchar entity_id
        jsonb details
    }
```

---

## 3. Szczegółowe Mechanizmy Integralności i Współbieżności

### 3.1. Więzy Wykluczenia PostgreSQL (Exclusion Constraint)
Kluczowy mechanizm eliminacji overbookingu w systemie, szczegółowo opisany w dokumencie architektonicznym [ADR-001](./adr/ADR-001-zapobieganie-konfliktom-rezerwacji.md). Więzy definiowane są bezpośrednio w migracji Flyway:
```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

ALTER TABLE reservation ADD CONSTRAINT reservation_no_overlap
EXCLUDE USING gist (
    resource_id WITH =,
    tstzrange(start_at, end_at) WITH &&
)
WHERE (status IN ('PENDING', 'APPROVED'));
```
- **Zasada działania:** Silnik PostgreSQL traktuje przedział czasowy `(start_at, end_at)` jako typ zakresowy `tstzrange`. Operator `&&` weryfikuje kolizję nakładania się przedziałów, a operator `=` sprawdza tożsamość zasobu.
- Warunek `WHERE (status IN ('PENDING', 'APPROVED'))` gwarantuje, że rezerwacje anulowane (`CANCELLED`) lub odrzucone (`REJECTED`) natychmiast zwalniają slot.
- Rezerwacja w stanie `PENDING` (oczekująca na akceptację administratora) **również blokuje termin**, wykluczając złożenie kolidującego wniosku.

### 3.2. Blokada Wierszy przy Obsłudze Listy Oczekujących (`SKIP LOCKED`)
Gdy rezerwacja zostaje anulowana, asynchroniczny listener wyzwala procedurę powiadomienia pierwszego oczekującego z listy waitlisty. W celu wyeliminowania zakleszczeń (*deadlocks*) i duplikacji powiadomień zastosowano mechanizm opisany w [ADR-006](./adr/ADR-006-mechanizm-kolejki-oczekujacych.md):
```sql
SELECT * FROM waitlist_entry
WHERE resource_id = :resourceId
  AND status = 'WAITING'
  AND start_at >= :startAt AND end_at <= :endAt
ORDER BY created_at ASC
FOR UPDATE SKIP LOCKED
LIMIT 1;
```
Klauzula `FOR UPDATE SKIP LOCKED` pomija wiersze blokowane przez inne wątki, gwarantując atomowość przydzielenia 30-minutowego okna wyłączności jednemu użytkownikowi.

### 3.3. Blokady Optymistyczne (`@Version`)
Pola `version` w tabelach `resource` i `reservation` zabezpieczają przed równoległą edycją i sprzecznymi decyzjami administratorów (np. jednoczesne zatwierdzenie i odrzucenie). Kolizja wersji rzuca wyjątek `OptimisticLockException` tłumaczony na kod HTTP `409 Conflict`.

---

## 4. Wykaz Głównych Endpointów REST API

Wszystkie endpointy udostępniane są pod prefiksem `/api` i zwracają odpowiedzi w formacie JSON ze znacznikami czasu w ISO 8601 UTC.

| Metoda HTTP | Ścieżka URL | Wymagana Rola | Opis Funkcjonalny |
| :---: | :--- | :---: | :--- |
| `GET` | `/api/me` | `USER` | Zwraca profil zalogowanego użytkownika (claimy JWT, role, grupy). |
| `GET` | `/api/resource-types` | Publiczny | Lista dostępnych typów zasobów wraz z ich schematem pól dynamicznych. |
| `GET` | `/api/resources` | Publiczny | Lista zasobów z filtrami (`typeId`, `location`, `q`, `attr.*`) i stronicowaniem. |
| `GET` | `/api/resources/{id}` | Publiczny | Szczegóły wybranego zasobu, okna godzinowe, polityki i galeria zdjęć. |
| `GET` | `/api/resources/{id}/occupancy` | `USER` | Zanonimizowany harmonogram zajętości zasobu (bloki czasowe) dla kalendarza. |
| `GET` | `/api/resources/available` | `USER` | Wyszukiwanie wolnych zasobów w zadanym oknie `from` - `to` z filtrami cech. |
| `POST` | `/api/reservations` | `USER` | Złożenie rezerwacji (tworzy wpis `APPROVED` lub `PENDING`). |
| `GET` | `/api/reservations/me` | `USER` | Pobranie rezerwacji zalogowanego użytkownika (dla widoku FullCalendar). |
| `DELETE` | `/api/reservations/{id}` | `USER` / `ADMIN` | Anulowanie rezerwacji (wyzwala zwolnienie slotu i powiadomienie z listy waitlist). |
| `POST` | `/api/reservations/series/preview` | `USER` | Podgląd terminów i potencjalnych konfliktów dla reguły RRULE. |
| `POST` | `/api/reservations/series` | `USER` | Atomowe utworzenie rezerwacji cyklicznej dla wszystkich wystąpień. |
| `POST` | `/api/waitlist` | `USER` | Zapisanie się na listę oczekujących na zajęty termin. |
| `GET` | `/api/notifications/me` | `USER` | Pobranie powiadomień in-app (z filtrem `unread=true`). |
| `GET` | `/api/calendar/{icalToken}.ics` | Publiczny/Token | Subskrypcja prywatnego kalendarza w formacie iCalendar (RFC 5545). |
| `POST` | `/api/admin/reservations/{id}/approve` | `ADMIN` | Zatwierdzenie rezerwacji w stanie `PENDING`. |
| `POST` | `/api/admin/reservations/{id}/reject` | `ADMIN` | Odrzucenie rezerwacji w stanie `PENDING` z podaniem powodu. |
| `GET` | `/api/admin/stats/utilization` | `ADMIN` | Wskaźnik wykorzystania zasobów (godziny zarezerwowane / godziny w oknach). |
| `GET` | `/api/admin/stats/heatmap` | `ADMIN` | Macierz obłożenia: dzień tygodnia x godzina. |
| `GET` | `/api/admin/audit-logs` | `ADMIN` | Rejestr zdarzeń biznesowych zarejestrowanych przez aspekt `@Audited`. |

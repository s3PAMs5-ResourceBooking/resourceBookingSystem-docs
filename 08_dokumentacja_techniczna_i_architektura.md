---
label: 08. Architektura i dokumentacja techniczna
icon: cpu
order: 20
---

# 08. Dokumentacja Techniczna i Architektura Systemu

> **Wymaganie zaliczeniowe:** G — Stworzenie dokumentacji technicznej projektu: opis, założenia, diagramy architektoniczne, model bazy danych, sprawy techniczne oraz szczegółowy opis funkcjonowania aplikacji. Zawiera również odniesienie do Rejestru Decyzji Architektonicznych (ADR).

---

## 1. Architektura Systemu (Diagramy C4)

Architekturę systemu zaprojektowano zgodnie ze standardem modelowania **C4 (Context, Containers, Components, Code)**, zapewniając przejrzysty podział odpowiedzialności pomiędzy warstwami.

### 1.1. Poziom 1: Diagram Kontekstu Systemu (System Context)

```mermaid
flowchart TB
    subgraph "Aktorzy"
        USER["<b>Użytkownik (Pracownik/Student)</b><br/>Rezerwuje sale, pojazdy, sprzęt; przegląda kalendarz"]
        ADMIN["<b>Administrator Zasobów</b><br/>Zarządza katalogiem, zatwierdza wnioski, analizuje statystyki"]
    end

    subgraph "System"
        RBS["<b>Resource Booking System</b><br/>System rezerwacji współdzielonych zasobów i pomieszczeń"]
    end

    subgraph "Systemy Zewnętrzne"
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

Baza danych `reservations` składa się z **11 relacyjnych tabel** z kluczami głównymi typu **`UUID`** zarządzanych przez migracje Flyway (zob. [ADR-008](./adr/ADR-008-wersjonowanie-i-migracje-bazy-danych.md)). Cechy specyficzne dla danego typu zasobu przechowywane są w formacie `JSONB` z indeksem GIN (zob. [ADR-004](./adr/ADR-004-model-przechowywania-atrybutow-zasobow.md)).

```mermaid
erDiagram
    app_user ||--o{ reservation : "posiada"
    app_user ||--o{ reservation : "decyduje (decided_by)"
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
        uuid id PK
        varchar keycloak_id UK "Claim sub z JWT"
        varchar email
        varchar first_name
        varchar last_name
        boolean blocked
        varchar ical_token UK
        timestamptz created_at
    }

    resource_type {
        uuid id PK
        varchar code UK "np. ROOM, CAR, LAPTOP"
        varchar name
        text description
        jsonb attribute_schema "Schemat pol dynamicznych"
        timestamptz created_at
    }

    resource {
        uuid id PK
        uuid type_id FK
        varchar name
        text description
        varchar location
        varchar timezone "Domyslnie Europe/Warsaw"
        boolean active
        boolean requires_approval
        integer max_duration_min
        integer min_advance_min
        jsonb attributes "Wartosci cech dynamicznych (GIN)"
        bigint version "Optimistic Locking"
        timestamptz created_at
        timestamptz updated_at
    }

    resource_photo {
        uuid id PK
        uuid resource_id FK
        varchar storage_path
        varchar content_type
        integer sort_order
    }

    availability_window {
        uuid id PK
        uuid resource_id FK
        smallint day_of_week "1=Pon, 7=Niedz"
        time start_time
        time end_time
    }

    resource_allowed_group {
        uuid id PK
        uuid resource_id FK
        varchar group_path "np. /kadra, /studenci"
    }

    reservation_series {
        uuid id PK
        uuid user_id FK
        uuid resource_id FK
        text rrule "Standard RFC 5545"
        timestamptz first_start_at
        integer duration_min
        timestamptz created_at
    }

    reservation {
        uuid id PK
        uuid resource_id FK
        uuid user_id FK
        uuid series_id FK "Nullable"
        timestamptz start_at
        timestamptz end_at
        varchar title
        varchar status "PENDING, APPROVED, REJECTED, CANCELLED"
        uuid decided_by FK "Nullable"
        timestamptz decided_at
        text decision_comment
        timestamptz cancelled_at
        bigint version "Optimistic Locking"
        timestamptz created_at
    }

    waitlist_entry {
        uuid id PK
        uuid resource_id FK
        uuid user_id FK
        timestamptz start_at
        timestamptz end_at
        varchar status "WAITING, NOTIFIED, FULFILLED, EXPIRED, CANCELLED"
        timestamptz notified_at
        timestamptz created_at
    }

    notification {
        uuid id PK
        uuid user_id FK
        varchar type "EMAIL, IN_APP"
        varchar title
        text body
        timestamptz read_at
        timestamptz created_at
    }

    audit_log {
        uuid id PK
        timestamptz occurred_at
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
Kluczowy mechanizm eliminacji overbookingu w systemie, szczegółowo opisany w [ADR-001](./adr/ADR-001-zapobieganie-konfliktom-rezerwacji.md). Więzy definiowane są bezpośrednio w migracji Flyway:
```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

ALTER TABLE reservation ADD CONSTRAINT reservation_no_overlap
EXCLUDE USING gist (
    resource_id WITH =,
    tstzrange(start_at, end_at, '[)') WITH &&
)
WHERE (status IN ('PENDING', 'APPROVED'));
```
- **Zasada działania:** Silnik PostgreSQL traktuje przedział czasowy `[start_at, end_at)` jako typ zakresowy `tstzrange` z granicą półotwartą `'[)'` — dzięki temu sąsiadujące rezerwacje (np. `10:00–11:00` i `11:00–12:00`) **nie kolidują** ze sobą.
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
Pola `version` w tabelach `resource` i `reservation` zabezpieczają przed równoległą edycją i sprzecznymi decyzjami administratorów (np. jednoczesne zatwierdzenie i odrzucenie lub anulowanie przez użytkownika w trakcie akceptacji). Kolizja wersji rzuca wyjątek `OptimisticLockException` tłumaczony na kod HTTP `409 Conflict` (`code: STALE_STATE`).

---

## 4. Specyfikacja Głównych Endpointów REST API

Wszystkie endpointy aplikacyjne udostępniane są pod prefiksem `/api`, komunikują się w formacie JSON ze znacznikami czasu w ISO 8601 (UTC / z offsetem) i zwracają błędy w formacie **RFC 9457 (`ProblemDetail`)** z polem `code`.

Domyślna polityka `SecurityFilterChain`: `/api/admin/**` wymaga roli `ROLE_ADMIN`, pozostałe `/api/**` wymagają ważnego tokenu JWT (rola `ROLE_USER`), natomiast publicznie dostępne są `/swagger-ui/**`, `/v3/api-docs/**`, `/actuator/health` oraz `/api/calendar/{icalToken}.ics` (chroniony losowym tokenem).

### 4.1. Endpointy Użytkownika (`USER`)

| Metoda HTTP | Ścieżka URL | Opis Funkcjonalny |
| :---: | :--- | :--- |
| `GET` | `/api/me` | Zwraca profil zalogowanego użytkownika (claimy JWT, role, grupy). |
| `GET` | `/api/resource-types` | Lista dostępnych typów zasobów wraz ze schematem pól dynamicznych. |
| `GET` | `/api/resources` | Lista zasobów z filtrami (`typeId`, `location`, `q`, `attr.*`) i paginacją. |
| `GET` | `/api/resources/{id}` | Szczegóły wybranego zasobu, okna godzinowe, polityki i galeria zdjęć. |
| `GET` | `/api/resources/{id}/photos/{photoId}` | Pobranie pliku zdjęcia zasobu. |
| `GET` | `/api/resources/{id}/occupancy` | Zanonimizowany harmonogram zajętości zasobu (bloki czasowe) dla kalendarza. |
| `GET` | `/api/resources/available` | Wyszukiwanie wolnych zasobów w oknie `from`–`to` z filtrami cech JSONB. |
| `POST` | `/api/reservations` | Złożenie rezerwacji (tworzy wpis `APPROVED` lub `PENDING`). |
| `GET` | `/api/reservations/me` | Pobranie rezerwacji zalogowanego użytkownika (dla widoku FullCalendar). |
| `GET` | `/api/reservations/{id}` | Szczegóły rezerwacji (właściciel lub administrator). |
| `DELETE` | `/api/reservations/{id}` | Anulowanie rezerwacji (wyzwala `SlotReleasedEvent` i kolejkę waitlist). |
| `POST` | `/api/reservations/series/preview` | Podgląd terminów i potencjalnych konfliktów dla reguły RRULE. |
| `POST` | `/api/reservations/series` | Atomowe utworzenie rezerwacji cyklicznej dla wszystkich wystąpień. |
| `DELETE` | `/api/reservations/series/{id}?from=` | Anulowanie serii rezerwacji od wskazanej daty. |
| `POST` / `GET` / `DELETE` | `/api/waitlist` (`/me`, `/{id}`) | Zapis na listę oczekujących, podgląd pozycji w kolejce i wypisanie się. |
| `GET` / `POST` | `/api/notifications/me` (`/{id}/read`) | Pobranie powiadomień in-app (`unread=true`) i oznaczanie jako przeczytane. |
| `GET` | `/api/reservations/me/export.ics` | Jednorazowy eksport rezerwacji użytkownika do pliku iCalendar. |
| `GET` | `/api/calendar/{icalToken}.ics` | Stały link subskrypcji kalendarza iCalendar (bez JWT, autoryzowany tokenem). |

### 4.2. Endpointy Administracyjne (`ADMIN`)

| Metoda HTTP | Ścieżka URL | Opis Funkcjonalny |
| :---: | :--- | :--- |
| `POST` / `PUT` / `DELETE` | `/api/admin/resource-types[/{id}]` | Zarządzanie typami zasobów i schematem atrybutów JSONB. |
| `POST` / `PUT` / `DELETE` | `/api/admin/resources[/{id}]` | Tworzenie, edycja i dezaktywacja zasobów. |
| `PUT` | `/api/admin/resources/{id}/policy` | Konfiguracja polityk (`max_duration_min`, `min_advance_min`, `requires_approval`). |
| `PUT` | `/api/admin/resources/{id}/availability` | Definicja okien dostępności (dni tygodnia i przedziały godzinowe). |
| `PUT` | `/api/admin/resources/{id}/groups` | Przypisanie grup Keycloak uprawnionych do rezerwacji zasobu. |
| `POST` / `DELETE` | `/api/admin/resources/{id}/photos[/{photoId}]` | Upload (`multipart/form-data`, JPG/PNG do 5 MB) i usuwanie zdjęć zasobu. |
| `GET` | `/api/admin/reservations` | Przegląd wszystkich rezerwacji (filtry: `status`, `resourceId`, `from`, `to`). |
| `POST` | `/api/admin/reservations/{id}/approve` | Zatwierdzenie wniosku rezerwacji w stanie `PENDING`. |
| `POST` | `/api/admin/reservations/{id}/reject` | Odrzucenie wniosku w stanie `PENDING` z uzasadnieniem. |
| `GET` / `PATCH` | `/api/admin/users[/{id}]` | Lista użytkowników (Keycloak + lokalne) oraz blokowanie/odblokowanie kont. |
| `PUT` / `DELETE` | `/api/admin/users/{id}/roles/ADMIN` | Nadanie lub odebranie roli `ADMIN` przez Keycloak Admin API. |
| `GET` / `POST` / `PUT` | `/api/admin/groups` & `/users/{id}/groups/{groupId}` | Zarządzanie grupami użytkowników w Keycloak. |
| `GET` | `/api/admin/stats/summary` | Zestawienie liczby rezerwacji, anulowań, odrzuceń i średniego czasu decyzji. |
| `GET` | `/api/admin/stats/utilization` | Wskaźnik wykorzystania zasobów (godziny `APPROVED` / godziny w oknach × 100%). |
| `GET` | `/api/admin/stats/heatmap` | Macierz obłożenia: dzień tygodnia (1–7) × godzina (0–23). |
| `GET` | `/api/admin/audit-logs` | Rejestr zdarzeń biznesowych zapisanych przez aspekt `@Audited`. |
| `GET` | `/api/admin/auth-events` | Zdarzenia logowania, rejestracji i błędnych prób pobrane z Keycloak. |

---

## 5. Architektura Aplikacji Frontendowej (React 18 SPA)

Aplikacja kliencka (`resourceBookingSystem-FE`) działa jako niezależna aplikacja SPA komunikująca się z backendem wyłącznie poprzez REST API:

- **Warstwa autoryzacji (`react-oidc-context`):** Obsługuje przepływ *Authorization Code Flow + PKCE* z serwerem Keycloak (`reservation-frontend`), automatycznie dołącza nagłówek `Authorization: Bearer <token>` przez interceptor Axios oraz wykonuje ciche odświeżanie tokenów.
- **Warstwa danych (`TanStack Query`):** Zarządza cache'owaniem zapytań (`resources`, `reservations`, `notifications`), stanami ładowania/błędów oraz automatyczną inwalidacją cache po mutacjach (utworzenie/anulowanie rezerwacji).
- **Warstwa prezentacji (`Material-UI` + `FullCalendar`):**
  - Widok wyszukiwarki zasobów z dynamicznym generowaniem filtrów na podstawie `attribute_schema` (JSONB).
  - Interaktywny kalendarz rezerwacji (widok dzienny, tygodniowy, miesięczny) oraz formularz rezerwacji pojedynczych i cyklicznych (z podglądem konfliktów `preview`).
  - Panel administratora: zarządzanie typami i zasobami, kolejka wniosków `PENDING`, wykresy statystyk/heatmapy oraz dziennik audytu.

> **Makiety UI i kod aplikacji:** Projekt interfejsu powstał w **Figma**, a kod źródłowy aplikacji klienckiej dostępny jest w repozytorium [resourceBookingSystem-FE](https://github.com/s3PAMs5-ResourceBooking/resourceBookingSystem-FE).

---

## 6. Strategia Zapewnienia Jakości i Piramida Testów

System weryfikowany jest na czterech poziomach testów zintegrowanych w pipeline CI/CD (GitHub Actions):
1. **Testy jednostkowe (`JUnit 5`, `AssertJ`, `Mockito`):** Weryfikacja każdej reguły `ReservationRule`, walidatora `AttributeValidator` oraz generowania serii RRULE (w tym dat zmiany czasu letni/zimowy).
2. **Testy warstwy API (`MockMvc` + `Spring Security Test`):** Weryfikacja kodów HTTP (`200/201/400/401/403/409/422`), ról RBAC i struktury `ProblemDetail`.
3. **Testy integracyjne i współbieżności (`Testcontainers` PostgreSQL & Keycloak + `GreenMail`):** Weryfikacja więzów `EXCLUDE USING gist` (test 20 równoległych wątków `ExecutorService` + `CountDownLatch`), zapytań wyszukiwarki JSONB, statystyk oraz wysyłki e-maili z listy oczekujących.
4. **Testy End-to-End (`Playwright` + `Allure Report`, repozytorium `resourceBookingSystem-tests`):** Weryfikacja pełnych ścieżek użytkownika w przeglądarce wraz z przekierowaniem do Keycloak (zob. [ADR-007](./adr/ADR-007-strategia-i-narzedzie-testow-e2e.md)).

---

## 7. Powiązany Rejestr Decyzji Architektonicznych (ADR)

Zgodnie z wymogiem zaliczeniowym (sekcja B i G), kluczowe decyzje architektoniczne stanowią integralną część niniejszej dokumentacji technicznej. Pełny opis procedury oraz indeks decyzji znajduje się w [03. Rejestr Decyzji Architektonicznych (ADR)](./03_rejestr_decyzji_architektonicznych_adr.md):

- [ADR-001: Zapobieganie konfliktom i kolizjom rezerwacji współbieżnych](./adr/ADR-001-zapobieganie-konfliktom-rezerwacji.md)
- [ADR-002: Strategia uwierzytelniania, autoryzacji i zarządzania tożsamością](./adr/ADR-002-uwierzytelnianie-i-autoryzacja.md)
- [ADR-003: Dobór stylu architektonicznego systemu backendowego](./adr/ADR-003-styl-architektoniczny-systemu.md)
- [ADR-004: Model przechowywania i walidacji dynamicznych atrybutów zasobów](./adr/ADR-004-model-przechowywania-atrybutow-zasobow.md)
- [ADR-005: Architektura silnika reguł i polityk walidacji rezerwacji](./adr/ADR-005-obsluga-regul-i-polityk-rezerwacji.md)
- [ADR-006: Mechanizm obsługi kolejki oczekujących (Waitlist) i powiadomień](./adr/ADR-006-mechanizm-kolejki-oczekujacych.md)
- [ADR-007: Strategia i dobór narzędzia do automatycznych testów E2E](./adr/ADR-007-strategia-i-narzedzie-testow-e2e.md)
- [ADR-008: Strategia wersjonowania i migracji schematu bazy danych](./adr/ADR-008-wersjonowanie-i-migracje-bazy-danych.md)

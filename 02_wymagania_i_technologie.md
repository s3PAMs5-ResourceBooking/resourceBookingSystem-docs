---
label: 02. Wymagania i technologie
icon: stack
order: 80
---

# 02. Wymagania Systemowe i Dobór Technologii

> **Wymaganie zaliczeniowe:** B — Przedstawienie założeń funkcjonalnych danego projektu oraz dobór technologii i narzędzi (krótki opis dlaczego wybór padł na tą technologię / to narzędzie), które pozwolą na zrealizowanie projektu (w formie dokumentu).

---

## 1. Założenia Funkcjonalne Systemu

Projekt **Resource Booking System** odpowiada na złożone potrzeby zarządzania zasobami w nowoczesnej organizacji. Wymagania zostały zdefiniowane w sposób precyzyjny, z przypisaniem ról systemowych (Gość, Użytkownik — `USER`, Administrator — `ADMIN`) oraz powiązań z modułami systemu.

| ID | Nazwa Wymagania | Rola | Opis szczegółowy i kryteria biznesowe |
| :---: | :--- | :---: | :--- |
| **F01** | **Rejestracja i logowanie** | Gość | Bezpieczne logowanie i rejestracja za pośrednictwem serwera tożsamości Keycloak (weryfikacja e-mail, logowanie hasłem oraz protokołem OAuth2 przez dostawców Google i GitHub). |
| **F02** | **Definiowanie typów zasobów** | ADMIN | Możliwość tworzenia dynamicznych szablonów zasobów (sale, rzutniki, laptopy, samochody) z zestawem cech opisanym schematem JSONB (`STRING`, `INTEGER`, `DECIMAL`, `BOOLEAN`, `ENUM`). |
| **F03** | **Zarządzanie zasobami (CRUD)** | ADMIN | Tworzenie i edycja jednostek zasobów: nazwa, opis tekstowy, lokalizacja, okna dostępności godzinowej, galeria zdjęć oraz wartości cech specyficznych dla typu. |
| **F04** | **Wyszukiwanie wolnych zasobów** | USER / ADMIN | Dynamiczne przeszukiwanie zasobów dostępnych w zadanym oknie czasowym z uwzględnieniem filtrów atrybutów dynamicznych (np. `attr.seats.gte=10`, `attr.projector=true`). |
| **F05** | **Tworzenie rezerwacji** | USER | Rezerwacja zasobu na wskazany przedział czasowy z określeniem tytułu rezerwacji. Natychmiastowe potwierdzenie lub przejście w stan oczekiwania na akceptację. |
| **F06** | **Gwarancja braku kolizji** | System | Bezwzględny brak możliwości podwójnej rezerwacji tego samego zasobu w nakładających się przedziałach czasu (egzekwowane na poziomie więzów integralności bazy danych). |
| **F07** | **Obsługa współbieżności** | System | Odporność systemu na wyścigi (race conditions) przy równoległych żądaniach rezerwacji, edycji i zatwierdzania terminów (mechanizmy `EXCLUDE`, `@Version`, `SKIP LOCKED`). |
| **F08** | **Zatwierdzanie rezerwacji** | ADMIN | Obsługa przepływu `requires_approval`: rezerwacja trafia w stan `PENDING`, a administrator ma możliwość jej zatwierdzenia (`APPROVED`) lub odrzucenia (`REJECTED`) z podaniem uzasadnienia. |
| **F09** | **Polityki i ograniczenia** | System | Walidacja reguł rezerwacji w oparciu o wzorzec Strategy: minimalne wyprzedzenie (`min_advance_min`), maksymalny czas trwania (`max_duration_min`), okna dostępności, przynależność do grup uprawnionych. |
| **F10** | **Anulowanie rezerwacji** | USER / ADMIN | Możliwość zwolnienia zarezerwowanego terminu przez właściciela lub administratora. Zmiana statusu na `CANCELLED` i wyemitowanie zdarzenia domenowego zwalniającego slot. |
| **F11** | **Rezerwacje cykliczne (serie)** | USER | Tworzenie rezerwacji powtarzalnych zgodnie ze standardem RFC 5545 (RRULE). Mechanizm podglądu wystąpień i konfliktów (`series/preview`) oraz transakcyjny zapis typu „wszystko albo nic”. |
| **F12** | **Lista oczekujących (Waitlist)** | USER | Zapis na listę oczekujących w przypadku zajętego terminu. W momencie anulowania rezerwacji system automatycznie powiadamia pierwszego użytkownika z kolejki (e-mail + in-app) i daje okno wyłączności. |
| **F13** | **Widok kalendarza rezerwacji** | USER | Dostęp do spersonalizowanego kalendarza własnych rezerwacji użytkownika (`GET /api/reservations/me`) oraz widoku obłożenia zasobów w widoku siatki czasowej. |
| **F14** | **Panel statystyk i analityka** | ADMIN | Wizualizacja wskaźników utylizacji zasobów, heatmapy popularności dni i godzin (agregacja PostgreSQL), podsumowania wskaźnika odrzuceń i średniego czasu decyzji. |
| **F15** | **Zarządzanie użytkownikami** | ADMIN | Przegląd bazy użytkowników, synchronizacja z Keycloak Admin API, blokowanie/odblokowywanie kont oraz przydział do grup uprawnień (np. `/kadra`, `/studenci`). |
| **F16** | **Dziennik zdarzeń i audyt** | ADMIN | Centralny rejestr operacji biznesowych (`audit_log`) rejestrowany za pomocą aspektu Spring AOP (`@Audited`) oraz przegląd zdarzeń logowania z Keycloak. |
| **F17** | **Eksport do iCalendar** | USER | Generowanie plików `.ics` oraz udostępnienie unikalnego linku subskrypcyjnego z tokenem do integracji z zewnętrznymi kalendarzami (Google Calendar, Apple Calendar, Outlook). |

---

## 2. Założenia Niefunkcjonalne (Jakościowe)

1. **NF01 — Bezpieczeństwo i tożsamość:** 
   - Backend nie przechowuje haseł ani danych uwierzytelniających (architektura *Zero-Knowledge Password*).
   - Całość komunikacji zabezpieczona asymetrycznymi tokenami JWT w standardzie OAuth 2.0 / OIDC weryfikowanymi za pomocą JWKS.
   - Ścisła izolacja ról w oparciu o adnotacje bezpieczeństwa metod `@PreAuthorize("hasRole('ADMIN')")`.
2. **NF02 — Niezawodność i integralność danych:**
   - Eliminacja zjawiska overbookingu na poziomie bazy danych z wykorzystaniem rozszerzenia PostgreSQL `btree_gist` i więzów wykluczenia (`EXCLUDE USING gist`).
   - Pełna zgodność transakcyjna ACID.
3. **NF03 — Wydajność i responsywność:**
   - Czas odpowiedzi zapytań o wolne zasoby (`GET /api/resources/available`) poniżej 200 ms przy bazie 10 000 wpisów.
   - Paginacja wszystkich zapytań listujących zasoby, rezerwacje i dzienniki audytu.
4. **NF04 — Architektura API i standaryzacja:**
   - REST API projektowane zgodnie z dojrzałością Richardsona (Level 2/3).
   - Format obsługi błędów zgodny ze standardem **RFC 7807 / RFC 9457 (Problem Details for HTTP APIs)** zawierający unikalny kod błędu domenowego (`code`).
   - Automatycznie generowana dokumentacja OpenAPI 3.0 z interfejsem Swagger UI.
5. **NF05 — Konteneryzacja i powtarzalność wdrożenia:**
   - Cały ekosystem (backend, PostgreSQL, Keycloak, Mailpit, frontend) konfigurowalny i uruchamialny jednym poleceniem `docker compose up`.
6. **NF06 — Testowalność:**
   - Architektura wspierająca piramidę testów: wysokie pokrycie testami jednostkowymi logiki domenowej, testy integracyjne z prawdziwą bazą i tożsamością przy użyciu **Testcontainers**, oraz testy scenariuszowe E2E w **Playwright**.
7. **NF07 — Ergonomia interfejsu (UX/UI):**
   - Interfejs użytkownika w pełni responsywny (RWD), dostosowany do urządzeń mobilnych i desktopowych w oparciu o Material Design.

---

## 3. Dobór Technologii i Narzędzi — Uzasadnienie Inżynierskie

Wybór stosu technologicznego podyktowany był koniecznością spełnienia rygorystycznych wymagań dotyczących współbieżności, bezpieczeństwa enterprise oraz szybkiego tempa dostarczania wartości w zespole projektowym.

```mermaid
flowchart TB
    subgraph "Warstwa Prezentacji (Frontend)"
        FE_REACT["<b>React 18 + Vite</b><br/>Szybki bundler, SPA, wysoka wydajność"]
        FE_MUI["<b>Material-UI (MUI)</b><br/>Spójne komponenty, Design System"]
        FE_QUERY["<b>TanStack Query & Axios</b><br/>Caching, synchronizacja stanu serwera"]
        FE_CAL["<b>FullCalendar</b><br/>Wydajna siatka interaktywna kalendarza"]
        FE_OIDC["<b>react-oidc-context</b><br/>Autoryzacja PKCE z Keycloak"]
    end

    subgraph "Warstwa Logiki i Bezpieczeństwa (Backend)"
        BE_JAVA["<b>Java 21 (LTS) & Spring Boot 3.5+</b><br/>Wydajny ekosystem, Virtual Threads, Typowanie"]
        BE_SEC["<b>Spring Security + OAuth2 Resource Server</b><br/>Weryfikacja JWT, bezstanowość"]
        BE_AOP["<b>Spring AOP & Actuator</b><br/>Audyt @Audited, Metryki i Healthchecks"]
        BE_MAP["<b>MapStruct & Lombok</b><br/>Beznarzutowe mapowanie DTO, Clean Code"]
    end

    subgraph "Warstwa Danych i Tożsamości"
        DB_PG["<b>PostgreSQL 16</b><br/>btree_gist, EXCLUDE constraint, JSONB"]
        DB_FLY["<b>Flyway</b><br/>Wersjonowanie migracji bazy danych"]
        ID_KC["<b>Keycloak 26</b><br/>Scentralizowany IdP, OAuth2, 2FA, Social Login"]
        MAIL_DEV["<b>Mailpit & Thymeleaf</b><br/>Szablony e-mail i lokalny serwer SMTP"]
    end

    subgraph "Zapewnienie Jakości (QA & DevOps)"
        QA_TEST["<b>Playwright (TypeScript)</b><br/>Testy E2E, odporność na asynchroniczność"]
        QA_CONT["<b>Testcontainers</b><br/>Izolowane testy integracyjne PostgreSQL i Keycloak"]
        CI_GHA["<b>GitHub Actions & Docker Compose</b><br/>Automatyzacja weryfikacji PR i konteneryzacja"]
    end

    FE_REACT -->|REST API + Bearer JWT| BE_JAVA
    FE_OIDC -->|Logowanie OIDC / PKCE| ID_KC
    BE_SEC -->|Weryfikacja podpisu JWKS| ID_KC
    BE_JAVA -->|Spring Data JPA + JSONB| DB_PG
    BE_JAVA -->|Zdarzenia i maile| MAIL_DEV
```

### 3.1. Backend i Silnik Aplikacji
- **Java 21 (LTS):** Nowoczesne konstrukcje językowe (Pattern Matching, Records, Virtual Threads), silne typowanie i stabilność środowiska uruchomieniowego.
- **Spring Boot 3.5+ (Spring Framework 6.2, Hibernate 6.6) & Modular Monolith:** Standard klasy enterprise; zastosowano architekturę modularnego monolitu łączącą prostotę operacyjną z czystym podziałem domenowym — szczegóły w [ADR-003](./adr/ADR-003-styl-architektoniczny-systemu.md).
- **Spring Security & OAuth2 Resource Server:** Bezstanowy backend autoryzujący żądania tokenami Bearer JWT z Keycloaka — szczegóły w [ADR-002](./adr/ADR-002-uwierzytelnianie-i-autoryzacja.md).
- **Wzorzec Strategy dla reguł rezerwacji:** Enkapsulacja walidacji polityk (okna dostępności, czas trwania, wyprzedzenie) w niezależne komponenty — szczegóły w [ADR-005](./adr/ADR-005-obsluga-regul-i-polityk-rezerwacji.md).
- **MapStruct & Lombok:** Beznarzutowe mapowanie encji JPA na DTO i redukcja boilerplate code.
- **ical4j:** Parsowanie reguł cykliczności RFC 5545 (RRULE) oraz generowanie feedów iCalendar (`.ics`).

### 3.2. Baza Danych i Model Utrwalania
- **PostgreSQL 16 & Więzy Wykluczenia (`EXCLUDE USING gist`):** Kluczowy fundament integralności systemu; matematyczna eliminacja zjawiska overbookingu na typach zakresowych `tstzrange` — szczegóły w [ADR-001](./adr/ADR-001-zapobieganie-konfliktom-rezerwacji.md).
- **Obsługa JSONB (`@JdbcTypeCode(SqlTypes.JSON)`):** Elastyczne definiowanie atrybutów dynamicznych przez administratora bez modyfikacji schematu relacyjnego — szczegóły w [ADR-004](./adr/ADR-004-model-przechowywania-atrybutow-zasobow.md).
- **Flyway:** Ścisłe wersjonowanie migracji bazy danych w plikach SQL z wyłączeniem automatycznego generowania DDL przez Hibernate — szczegóły w [ADR-008](./adr/ADR-008-wersjonowanie-i-migracje-bazy-danych.md).

### 3.3. Zarządzanie Tożsamością i Dostępem
- **Keycloak 26 (Quarkus runtime):** Scentralizowany serwer IdP z obsługą rejestracji, weryfikacji e-mail, logowania hasłem i federacji (Google/GitHub OAuth2) — szczegóły w [ADR-002](./adr/ADR-002-uwierzytelnianie-i-autoryzacja.md).
- **keycloak-admin-client:** Programowe zarządzanie kontami, uprawnieniami i blokadami użytkowników z poziomu backendu.

### 3.4. Frontend i Warstwa Prezentacji
- **React 18 + Vite:** Błyskawiczny bundler, Virtual DOM i wysoka ergonomia deweloperska aplikacji SPA.
- **Material-UI (MUI):** Spójny system wzorniczy Material Design, wysoka estetyka i dostępność komponentów.
- **TanStack Query & Axios:** Deklaratywne zarządzanie asynchronicznym stanem serwera, cache'owanie i automatyczna unieważnialność danych.
- **FullCalendar:** Płynna wizualizacja rezerwacji w widokach miesięcznych, tygodniowych i agendzie dziennej.
- **react-oidc-context:** Bezpieczna autoryzacja w standardzie Authorization Code Flow z PKCE.

### 3.5. Zapewnienie Jakości (QA) i Środowisko
- **Playwright (TypeScript):** Niezawodne testy automatyczne E2E z mechanizmem auto-waiting i obsługą przekierowań OIDC — szczegóły w [ADR-007](./adr/ADR-007-strategia-i-narzedzie-testow-e2e.md).
- **Testcontainers:** Testy integracyjne z rzeczywistymi instancjami PostgreSQL 16 i Keycloak w kontenerach Docker.
- **Mailpit:** Lokalny serwer SMTP i web-klient do inspekcji powiadomień e-mail w środowisku deweloperskim.
- **Allure Report & Postman:** Raportowanie wyników testów automatycznych oraz weryfikacja kontraktów REST API.

### 3.6. Narzędzia Zarządcze, Współpracy i Dokumentacji
- **GitHub Issues & GitHub Projects:** Scentralizowane zarządzanie backlogiem, kamieniami milowymi (Sprintami) i tablicą Kanban bezpośrednio obok kodu źródłowego, z automatycznym powiązaniem Pull Requestów z zadaniami (`Closes #nr`).
- **Miro:** Wirtualna tablica warsztatowa do przeprowadzenia sesji Event Storming (kolorowe karteczki, równoległa edycja online w zespole).
- **Figma:** Tworzenie interaktywnych makiet UI/UX i spójnego systemu wizualnego przed rozpoczęciem implementacji React SPA.
- **Discord & Google Workspace:** Kanały tekstowe/głosowe do codziennej synchronizacji (Daily Scrum) oraz poczta uczelniana do oficjalnej komunikacji z prowadzącymi.
- **Retype + GitHub Pages:** Statyczny generator stron dokumentacji natywnie wspierający Markdown, diagramy Mermaid oraz pełnotekstowe wyszukiwanie, publikowany automatycznie w chmurze przez GitHub Actions.

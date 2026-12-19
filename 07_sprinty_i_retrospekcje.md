---
label: 07. Sprinty i retrospekcje
icon: iterations
order: 30
---

# 07. Realizacja Sprintów Scrum i Retrospekcje Zespołowe

> **Wymaganie zaliczeniowe:** F — Rozpisanie wszystkich tasków na sprinty np. 1 lub 2-tygodniowe (SCRUM), oraz realizacja sprintów przy użyciu GitHub Issues / Projects. Prowadzenie retrospekcji sprintu (*Sprint Retrospective*) po każdym sprincie.

---

## 1. Harmonogram Sprintów i Rozkład Prac

Projekt realizowany jest w metodyce **Scrum** w ramach 5 sprintów dwutygodniowych w semestrze zimowym roku akademickiego 2026/2027 (Sprint 5 uwzględnia przerwę świąteczno-noworoczną, zachowując 2 tygodnie efektywnej pracy deweloperskiej).

Zespół przyjął strategię **Backend-First / Core-First**: w pierwszej kolejności domknięto krytyczne ryzyka architektoniczne (Docker Compose, Keycloak, Spring Security JWT, CRUD zasobów, silnik rezerwacji z `EXCLUDE USING gist`, akceptację `PENDING`, wyszukiwarkę i test współbieżności 20 wątków), przenosząc część zadań interfejsu użytkownika i funkcji uzupełniających na końcową fazę integracji.

```mermaid
gantt
    title Harmonogram Sprintów Projektowych (Resource Booking System)
    dateFormat  YYYY-MM-DD
    section Sprint 1
    Docker, Keycloak, Spring Security JWT      :done, s1, 2026-10-14, 2026-10-27
    JIT Provisioning & React SPA (kontynuacja) :active, s1b, 2026-10-14, 2026-12-22
    Reorganizacja zespołu (przejęcie roli PM)  :milestone, m1, 2026-10-19, 1d
    section Sprint 2
    CRUD zasobów, Rezerwacje, EXCLUDE, Audyt   :done, s2, 2026-10-28, 2026-11-10
    Typy zasobów JSONB (doprecyzowanie)        :active, s2b, 2026-10-28, 2026-12-22
    section Sprint 3
    Akceptacja PENDING, Wyszukiwarka API       :done, s3, 2026-11-11, 2026-11-24
    Silnik polityk Strategy                    :active, s3b, 2026-11-11, 2026-12-22
    section Sprint 4
    Serie RRULE & Kolejka Waitlist             :active, s4, 2026-11-25, 2027-01-05
    section Sprint 5 (z przerwą świąteczną)
    Testy współbieżności (20 wątków)           :done, s5a, 2026-12-09, 2026-12-18
    Playwright E2E, Dokumentacja SSG, Domknięcie FE :active, s5b, 2026-12-09, 2027-01-10
```

---

## 2. Wykres Spalania (Release Burndown) i Metryki Postępu

Łączny zakres backlogu wynosi **162 Story Points** (26 zadań, zgodnie z [06. Estymacja Zadań](./06_estymacja_zadan.md)). Poniżej zestawiono aktualny stan realizacji na dzień **19.12.2026 r.**, w pełni zsynchronizowany z tablicą **GitHub Projects #3**:

- **Done (Ukończone):** **10 zadań — 68 SP (42%)**
- **In Progress (W trakcie aktywnej realizacji):** **9 zadań — 55 SP (34%)**
- **Todo (Zaplanowane do domknięcia):** **7 zadań — 39 SP (24%)**

| Kamień milowy | Planowany zakres (SP) | Ukończone (`Done`) | W trakcie (`In Progress`) | Do zrobienia (`Todo`) | Pozostało do `Done` (SP) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Start projektu (Sprint 0)** | — | 0 | 0 | 162 | 162 |
| **Sprint 1** (14.10 – 27.10.2026) | 29 | 18 SP | 11 SP | 0 SP | 144 |
| **Sprint 2** (28.10 – 10.11.2026) | 34 | 29 SP | 5 SP | 0 SP | 115 |
| **Sprint 3** (11.11 – 24.11.2026) | 31 | 13 SP | 5 SP | 13 SP | 102 |
| **Sprint 4** (25.11 – 08.12.2026) | 34 | 0 SP | 21 SP | 13 SP | 102 |
| **Sprint 5** (09.12.2026 – 10.01.2027, stan 19.12) | 34 | 8 SP | 13 SP | 13 SP | 94 *(55 SP w trakcie)* |
| **SUMA (Stan na 19.12.2026)** | **162 SP** | **68 SP (10 zadań)** | **55 SP (9 zadań)** | **39 SP (7 zadań)** | **94 SP (cel: 0 SP)** |

```mermaid
xychart-beta
    title "Release Burndown Chart (Pozostałe Story Points do Done)"
    x-axis ["Start", "Sprint 1", "Sprint 2", "Sprint 3", "Sprint 4", "Stan 19.12", "Cel (10.01)"]
    y-axis "Pozostałe Story Points (SP)" 0 --> 170
    line "Linia idealna" [162, 130, 97, 65, 32, 16, 0]
    line "Pozostało do Done (stan faktyczny)" [162, 144, 115, 102, 102, 94, 0]
```

> **Komentarz zarządczy do wykresu Burndown:** Widoczne wypłaszczenie linii w Sprincie 4 wynika z równoległego prowadzenia dużych zadań architektonicznych (`TSK-12`, `TSK-13`, `TSK-14` oraz prac integracyjnych FE/E2E — łącznie **55 SP** znajduje się obecnie w kolumnie `In Progress` blisko ukończenia). Po ich zamknięciu wykres zaliczy gwałtowny spadek w drugiej połowie Sprintu 5.

---

## 3. Tablica Projektowa i Narzędzia Śledzenia Prac

Wszystkie zadania projektowe, ich statusy, przypisanie do sprintów, obszarów oraz wyceny w Story Points są prowadzone publicznie w **GitHub Projects**:

- **Tablica projektu (GitHub Projects #3 — widok Kanban i Sprinty):** [https://github.com/orgs/s3PAMs5-ResourceBooking/projects/3/views/1](https://github.com/orgs/s3PAMs5-ResourceBooking/projects/3/views/1)
- **Organizacja GitHub (wszystkie repozytoria):** [https://github.com/s3PAMs5-ResourceBooking](https://github.com/s3PAMs5-ResourceBooking)
  - Backend: [resourceBookingSystem-BE](https://github.com/s3PAMs5-ResourceBooking/resourceBookingSystem-BE)
  - Frontend: [resourceBookingSystem-FE](https://github.com/s3PAMs5-ResourceBooking/resourceBookingSystem-FE)
  - Testy automatyczne E2E: [resourceBookingSystem-tests](https://github.com/s3PAMs5-ResourceBooking/resourceBookingSystem-tests)
  - Dokumentacja projektowa: [resourceBookingSystem-docs](https://github.com/s3PAMs5-ResourceBooking/resourceBookingSystem-docs)

---

## 4. Raporty z Realizacji Poszczególnych Sprintów

---

### SPRINT 1: Infrastruktura, Bezpieczeństwo i Integracja Tożsamości Keycloak
- **Okres realizacji:** 14.10.2026 – 27.10.2026 (14 dni) | **Rozliczenie:** `18 SP Done`, `11 SP In Progress` (przeniesione do dopracowania)
- **Cel Sprintu (Sprint Goal):** Uruchomienie zintegrowanego środowiska kontenerowego (Docker Compose), skonfigurowanie serwera tożsamości Keycloak z dostawcami OAuth2 oraz zabezpieczenie bezstanowego backendu Spring Boot tokenem JWT.

| ID | Zadanie | Wykonawca | Estymata | Status (GitHub Project #3) |
| :---: | :--- | :---: | :---: | :---: |
| `TSK-01` | Konteneryzacja Docker Compose (PostgreSQL 16, Keycloak 26, Mailpit, backend) | Artur M. | 5 SP | **Done** |
| `TSK-02` | Konfiguracja realmu Keycloak, ról `USER`/`ADMIN` oraz eksport `realm-export.json` | Artur M. | 8 SP | **Done** |
| `TSK-03` | Implementacja Spring Security OAuth2 Resource Server i walidacja JWKS | Artur M. | 5 SP | **Done** |
| `TSK-04` | JIT User Provisioning (tworzenie encji `app_user` przy pierwszym tokenie) | Artur M. | 3 SP | **In Progress** |
| `TSK-20` | Inicjalizacja projektu React 18 SPA (Vite, Material-UI, `react-oidc-context`) | Agnieszka P. | 8 SP | **In Progress** |

- **Inkrement Sprintu:** Działające środowisko kontenerowe (PostgreSQL, Keycloak, Mailpit), skonfigurowany realm i zabezpieczony Resource Server JWT; prace nad synchronizacją `app_user` (`TSK-04`) i integracją PKCE w React (`TSK-20`) przeszły do dalszego dopracowania.

#### Retrospekcja Sprintu 1 (Sprint Retrospective)
- **Technika:** *Mad / Sad / Glad* + Analiza Przyczyn Źródłowych (*Root Cause Analysis*).
- **GLAD (Co poszło świetnie):**
  - Wybór Keycloak zdejmuje z zespołu narzut kryptografii i obsługi haseł.
  - Środowisko Docker Compose uruchamia się powtarzalnie u każdego członka zespołu.
- **SAD / MAD (Wyzwania organizacyjne):**
  - Reorganizacja zespołu w trakcie Sprintu 1 (rezygnacja pierwotnego PM) pochłonęła część pojemności sprintu, przez co `TSK-04` i `TSK-20` nie zostały zamknięte w pierwszym oknie czasowym.
- **Action Items (Wdrożony plan naprawczy):**
  1. **Przemysław Kotwica** objął funkcję Project Managera, Scrum Mastera oraz Proxy Product Ownera, łącząc ją z rolą QA.
  2. Wprowadzono krótkie, regularne synchronizacje (Daily Scrum na Discordzie) w celu natychmiastowego wykrywania blokerów.
  3. Zaktualizowano macierz RACI i nadano priorytet dowiezieniu rdzenia backendowego (rezerwacje + integralność bazy).

---

### SPRINT 2: Katalog Zasobów i Silnik Rezerwacji bez Kolizji
- **Okres realizacji:** 28.10.2026 – 10.11.2026 (14 dni) | **Rozliczenie:** `29 SP Done`, `5 SP In Progress`
- **Cel Sprintu (Sprint Goal):** Zbudowanie katalogu zasobów oraz niezawodnego mechanizmu tworzenia i anulowania rezerwacji chronionego na poziomie bazy danych przed kolizjami, wraz z audytem operacji.

| ID | Zadanie | Wykonawca | Estymata | Status (GitHub Project #3) |
| :---: | :--- | :---: | :---: | :---: |
| `TSK-05` | Definiowanie typów zasobów ze schematem JSONB i walidator `AttributeValidator` | Artur M. | 5 SP | **In Progress** |
| `TSK-06` | CRUD zasobów, galeria zdjęć (`resource_photo`), okna dostępności (`availability_window`) | Artur M. / Agnieszka P. | 8 SP | **Done** |
| `TSK-07` | Kontroler i serwis rezerwacji (`POST /api/reservations`, `DELETE /api/reservations/{id}`) | Artur M. | 5 SP | **Done** |
| `TSK-08` | Rozszerzenie `btree_gist`, więzy `EXCLUDE USING gist` i mapowanie błędu `23P01` | Artur M. | 13 SP | **Done** |
| `TSK-18` | Aspekt audytowy Spring AOP `@Audited` rejestrujący akcje w `audit_log` | Przemysław K. / Artur M. | 3 SP | **Done** |

- **Inkrement Sprintu:** Działający silnik rezerwacji z twardą ochroną przed overbookingiem w PostgreSQL (`409 Conflict`), pełny CRUD zasobów i logowanie zdarzeń biznesowych w `audit_log`. Dopracowanie walidatora schematów `JSONB` (`TSK-05`) pozostaje w fazie końcowych poprawek.

#### Retrospekcja Sprintu 2
- **Technika:** *Start / Stop / Continue*.
- **Co poszło dobrze (Continue):**
  - Zrealizowano najważniejsze ryzyko techniczne projektu (`TSK-08`, 13 SP) — więzy wykluczenia w PostgreSQL działają stabilnie.
  - Nowy podział odpowiedzialności po reorganizacji znacząco poprawił tempo prac backendowych.
- **Co wymagało poprawy (Stop / Fix):**
  - Mapowanie kolumn `JSONB` w Hibernate 6.6 (`@JdbcTypeCode(SqlTypes.JSON)`) i edge-case'y walidacji typów wydłużyły domknięcie `TSK-05`.
- **Action Items (Start):**
  - Wydzielić wspólną bazową klasę testową Testcontainers dla repozytoriów, aby przyspieszyć weryfikację zapytań SQL.

---

### SPRINT 3: Ścieżka Akceptacji, Wyszukiwarka API i Polityki Rezerwacji
- **Okres realizacji:** 11.11.2026 – 24.11.2026 (14 dni) | **Rozliczenie:** `13 SP Done`, `5 SP In Progress`, `13 SP Todo`
- **Cel Sprintu (Sprint Goal):** Implementacja przepływu akceptacji rezerwacji przez admina, wyszukiwarki wolnych zasobów oraz silnika reguł biznesowych (Strategy), przygotowanie podstaw pod widoki frontendowe.

| ID | Zadanie | Wykonawca | Estymata | Status (GitHub Project #3) |
| :---: | :--- | :---: | :---: | :---: |
| `TSK-09` | Silnik reguł `ReservationPolicyValidator` (wzorzec Strategy) | Artur M. | 5 SP | **In Progress** |
| `TSK-10` | Ścieżka akceptacji rezerwacji (`PENDING`, approve/reject, `@Version`) | Artur M. | 5 SP | **Done** |
| `TSK-11` | Dynamiczne wyszukiwanie wolnych zasobów z filtrami cech (`GET /api/resources/available`) | Artur M. | 8 SP | **Done** |
| `TSK-21` | Integracja FullCalendar na frontendzie z widokiem własnych rezerwacji użytkownika | Agnieszka P. | 8 SP | **Todo** |
| `TSK-22` | Frontendowe formularze filtrów wyszukiwarki i kafelki prezentacji zasobów | Agnieszka P. | 5 SP | **Todo** |

- **Inkrement Sprintu:** Gotowe endpointy akceptacji wniosków `PENDING` (z blokadą optymistyczną `@Version`) oraz wyszukiwarka dostępnych zasobów API. Zadania frontendowe (`TSK-21`, `TSK-22`) przesunięto do kolejki `Todo` do czasu pełnego domknięcia integracji OIDC w `TSK-20`.

#### Retrospekcja Sprintu 3
- **Technika:** *4Ls (Liked / Learned / Lacked / Longed for)*.
- **Co poszło dobrze (Liked):**
  - Ścieżka zatwierdzania i wyszukiwarka API zostały dostarczone z jasnym kontraktem OpenAPI.
- **Co sprawiło trudność (Lacked):**
  - Niespójna interpretacja stref czasowych oraz zależność widoków FE (`TSK-21`, `TSK-22`) od niezamkniętej konfiguracji autoryzacji w `TSK-20` zablokowały start prac nad kalendarzem.
- **Action Items:**
  - Egzekwować w całym API format ISO-8601 + UTC (`timestamptz`) z konwersją do strefy zasobu (`Europe/Warsaw`).
  - Odblokować `TSK-20` jako absolutny priorytet frontendowy przed wdrożeniem kolejnych ekranów UI.

---

### SPRINT 4: Rezerwacje Cykliczne RRULE i Kolejka Oczekujących (Waitlist)
- **Okres realizacji:** 25.11.2026 – 08.12.2026 (14 dni) | **Rozliczenie:** `21 SP In Progress`, `13 SP Todo`
- **Cel Sprintu (Sprint Goal):** Rozpoczęcie i zaawansowanie prac nad rezerwacjami powtarzalnymi (RFC 5545) oraz mechanizmem listy oczekujących z obsługą współbieżności (`SKIP LOCKED`).

| ID | Zadanie | Wykonawca | Estymata | Status (GitHub Project #3) |
| :---: | :--- | :---: | :---: | :---: |
| `TSK-12` | Obsługa reguł RRULE przez `ical4j` i endpoint podglądu serii (`series/preview`) | Artur M. | 8 SP | **In Progress** |
| `TSK-13` | Transakcyjny zapis całej serii rezerwacji „wszystko albo nic” z rollbackiem | Artur M. | 5 SP | **In Progress** |
| `TSK-14` | Moduł listy oczekujących (`waitlist_entry`) z blokadą `FOR UPDATE SKIP LOCKED` | Artur M. | 8 SP | **In Progress** |
| `TSK-15` | Integracja Spring Mail + Thymeleaf, wysyłka do Mailpit oraz powiadomienia in-app | Agnieszka P. | 5 SP | **Todo** |
| `TSK-23` | Panel administracyjny UI: podgląd kolejki oczekujących i zarządzanie zasobami | Agnieszka P. | 8 SP | **Todo** |

- **Inkrement Sprintu:** Zaawansowane gałęzie funkcjonalne dla serii RRULE (`TSK-12`, `TSK-13`) oraz kolejki oczekujących (`TSK-14`) oczekujące na finalne testy integracyjne i scalenie; szablony powiadomień (`TSK-15`) i panel admina UI (`TSK-23`) pozostają w kolejce `Todo`.

#### Retrospekcja Sprintu 4
- **Technika:** *Sailboat (Wiatr / Kotwice / Skały)*.
- **Co przyspieszało zespół (Wiatr):**
  - Jasne decyzje architektoniczne zapisane w [ADR-006](./adr/ADR-006-mechanizm-kolejki-oczekujacych.md) (`AFTER_COMMIT` + `SKIP LOCKED`) wyeliminowały spory projektowe.
- **Co spowalniało (Kotwice):**
  - Zbyt duży limit WIP (*Work In Progress*): otwarto jednocześnie 3 duże zadania backendowe bez domykania wcześniejszych PR-ów, co skutkowało brakiem nowych zamkniętych SP w tym sprincie.
- **Action Items:**
  - Wprowadzić twardy limit WIP (maks. 2 otwarte zadania na osobę) i w Sprincie 5 priorytetowo domykać zadania z kolumny `In Progress` przed podejmowaniem nowych z `Todo`.

---

### SPRINT 5: Testy Współbieżności, Automatyzacja E2E, Dokumentacja i Domknięcie Zakresu
- **Okres realizacji:** 09.12.2026 – 10.01.2027 *(2 tygodnie efektywnej pracy z uwzględnieniem przerwy świąteczno-noworocznej)* | **Status:** W trakcie (stan na 19.12.2026)
- **Cel Sprintu (Sprint Goal):** Formalne potwierdzenie odporności na wyścigi (test 20 równoległych wątków), wdrożenie testów E2E w Playwright, publiczne opublikowanie dokumentacji SSG (Retype) oraz domknięcie priorytetowych zadań z kolumn `In Progress` i `Todo`.

| ID | Zadanie | Wykonawca | Estymata | Status (GitHub Project #3) |
| :---: | :--- | :---: | :---: | :---: |
| `TSK-25` | Testy współbieżności (20 równoległych wątków) w Testcontainers | Przemysław K. / Artur M. | 8 SP | **Done** |
| `TSK-24` | Automatyzacja testów Playwright (TypeScript) i integracja z Allure Report | Przemysław K. | 8 SP | **In Progress** |
| `TSK-26` | Dokumentacja techniczna, przegląd OpenAPI / Swagger UI, seed danych i strona SSG (Retype) | Cały zespół | 5 SP | **In Progress** |
| `TSK-16` | Panel administratora: zarządzanie użytkownikami i grupami (Keycloak Admin API) | Artur M. | 5 SP | **Todo** |
| `TSK-17` | Moduł statystyk SQL (utylizacja zasobów, heatmapa godzinowa, podsumowania) | Artur M. | 5 SP | **Todo** |
| `TSK-19` | Eksport do formatu iCalendar (`.ics`) i unikalne tokeny subskrypcji *(Could Have — bufor)* | Artur M. | 3 SP | **Todo** |

- **Postęp na 19.12.2026:** Pomyślnie domknięto kluczowy test współbieżności 20 równoległych wątków (`TSK-25`), uruchomiono publiczną stronę dokumentacji Retype na GitHub Pages (w ramach `TSK-26`) i zintegrowano tablicę Miro oraz GitHub Projects #3.

#### Retrospekcja Sprintu 5 *(przegląd śródokresowy na 19.12.2026 — do finalnego domknięcia 10.01.2027)*
- **Co zadziałało bardzo dobrze:**
  - Potwierdzono testem automatycznym (`TSK-25`) najważniejsze wymaganie biznesowe projektu (brak kolizji przy 20 równoległych żądaniach).
  - Publiczna dokumentacja w Retype i pełna transparentność tablicy GitHub Projects #3 pozwalają precyzyjnie ocenić faktyczny postęp i ryzyka.
- **Największe ryzyko do opanowania przed oddaniem:**
  - Duża liczba zadań w kolumnie `In Progress` (`55 SP`) oraz nieukończone widoki UI (`TSK-21`, `TSK-22`, `TSK-23`). Zgodnie z priorytetyzacją MoSCoW zespół skupia się na domknięciu wszystkich elementów `Must Have`, traktując `TSK-19` (iCalendar, `Could Have`) oraz rozbudowane statystyki jako ewentualny bufor zakresu.
- **Wnioski na przyszłe projekty:**
  - Rygorystyczne pilnowanie limitu WIP (*Stop starting, start finishing*) oraz wcześniejsze równoległe testowanie integracji FE↔BE zapobiega kumulacji zadań `In Progress` pod koniec semestru.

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

```mermaid
gantt
    title Harmonogram Sprintów Projektowych (Resource Booking System)
    dateFormat  YYYY-MM-DD
    section Sprint 1
    Szkielet, Docker, Keycloak, OIDC, JIT      :done, s1, 2026-10-14, 2026-10-27
    Reorganizacja zespołu (przejęcie roli PM)  :milestone, m1, 2026-10-19, 1d
    section Sprint 2
    Typy zasobów JSONB, CRUD, Zdjęcia          :done, s2, 2026-10-28, 2026-11-10
    Rezerwacje, PostgreSQL EXCLUDE, Audyt      :done, s2b, 2026-11-02, 2026-11-10
    section Sprint 3
    Polityki Strategy, Zatwierdzanie PENDING   :done, s3, 2026-11-11, 2026-11-24
    Wyszukiwarka wolnych zasobów, React Cal    :done, s3b, 2026-11-15, 2026-11-24
    section Sprint 4
    Rezerwacje cykliczne RRULE (RFC 5545)      :done, s4, 2026-11-25, 2026-12-08
    Lista oczekujących SKIP LOCKED, E-maile    :done, s4b, 2026-11-28, 2026-12-08
    section Sprint 5 (z przerwą świąteczną)
    Statystyki SQL, Admin API, iCalendar       :active, s5, 2026-12-09, 2026-12-22
    Testy Playwright E2E, Współbieżność, Docs  :active, s5b, 2026-12-14, 2027-01-10
```

---

## 2. Wykres Spalania (Release Burndown) i Metryki Velocity

Łączny zakres backlogu wynosi **162 Story Points** (zgodnie z [06. Estymacja Zadań](./06_estymacja_zadan.md)). Poniżej zestawiono tempo realizacji sprintów (stan na 19.12.2026 r.):

| Kamień milowy | Planowany zakres (SP) | Zrealizowane (SP) | Pozostało w backlogu (SP) | Status |
| :--- | :---: | :---: | :---: | :---: |
| **Start projektu (Sprint 0)** | — | 0 | 162 | Zakończony |
| **Sprint 1** (14.10 – 27.10.2026) | 29 | 29 | 133 | Zakończony |
| **Sprint 2** (28.10 – 10.11.2026) | 34 | 34 | 99 | Zakończony |
| **Sprint 3** (11.11 – 24.11.2026) | 31 | 31 | 68 | Zakończony |
| **Sprint 4** (25.11 – 08.12.2026) | 34 | 34 | 34 | Zakończony |
| **Sprint 5** (09.12.2026 – 10.01.2027) | 34 | *w trakcie (21/34 SP)* | *13 (cel: 0)* | W trakcie |
| **SUMA** | **162 SP** | **149 / 162 SP** | — | — |

```mermaid
xychart-beta
    title "Release Burndown Chart (Pozostałe Story Points)"
    x-axis ["Start", "Sprint 1", "Sprint 2", "Sprint 3", "Sprint 4", "Sprint 5 (stan 19.12)", "Koniec S5 (cel)"]
    y-axis "Pozostałe Story Points (SP)" 0 --> 170
    line "Linia idealna" [162, 130, 97, 65, 32, 16, 0]
    line "Rzeczywiste spalanie" [162, 133, 99, 68, 34, 13, 0]
```

---

## 3. Dowody Realizacji Sprintów (GitHub Projects / Issues)

Prace zespołu są śledzone w narzędziu **GitHub Issues & GitHub Projects** w organizacji [`s3PAMs5-ResourceBooking`](https://github.com/s3PAMs5-ResourceBooking) z podziałem na kamienie milowe (*Milestones*) oraz etykiety (`feat`, `fix`, `test`, `docs`).

> **Do uzupełnienia przed finalnym oddaniem:** Wstaw zrzuty ekranu z tablicy GitHub Projects (widok Kanban / Milestones / zamknięte Issues) do katalogu `assets/sprints/` oraz odkomentuj poniższe odwołania i linki:
> - Link do tablicy projektu: `[TODO: wstawić link do GitHub Projects]`
> - `![Tablica GitHub Projects — Sprinty 1-4](./assets/sprints/github-board-overview.png)`
> - `![Zamknięte Issues i Milestones](./assets/sprints/github-milestones.png)`

---

## 4. Raporty z Realizacji Poszczególnych Sprintów

---

### SPRINT 1: Infrastruktura, Bezpieczeństwo i Integracja Tożsamości Keycloak
- **Okres realizacji:** 14.10.2026 – 27.10.2026 (14 dni) | **Status:** Zakończony
- **Cel Sprintu (Sprint Goal):** Uruchomienie zintegrowanego środowiska kontenerowego (Docker Compose), skonfigurowanie serwera tożsamości Keycloak z dostawcami Google i GitHub oraz zabezpieczenie bezstanowego backendu Spring Boot tokenem JWT.
- **Zadania zrealizowane (29 SP):**

| ID | Zadanie | Wykonawca | Estymata | Status |
| :---: | :--- | :---: | :---: | :---: |
| `TSK-01` | Konteneryzacja Docker Compose (PostgreSQL 16, Keycloak 26, Mailpit, backend) | Artur M. | 5 SP | Done |
| `TSK-02` | Konfiguracja realmu Keycloak, ról `USER`/`ADMIN` oraz eksport `realm-export.json` | Artur M. | 8 SP | Done |
| `TSK-03` | Implementacja Spring Security OAuth2 Resource Server i walidacja JWKS | Artur M. | 5 SP | Done |
| `TSK-04` | JIT User Provisioning (tworzenie encji `app_user` przy pierwszym żądaniu) | Artur M. | 3 SP | Done |
| `TSK-20` | Inicjalizacja projektu React 18 SPA (Vite, Material-UI, `react-oidc-context`) | Agnieszka P. | 8 SP | Done |

- **Inkrement Sprintu:** Działający backend i frontend; użytkownik może zarejestrować się w Keycloak, odebrać e-mail aktywacyjny w Mailpit, zalogować się przez GitHub i odczytać swój profil z `/api/me`.

#### Retrospekcja Sprintu 1 (Sprint Retrospective)
- **Technika:** *Mad / Sad / Glad* + Analiza Przyczyn Źródłowych (*Root Cause Analysis*).
- **GLAD (Co poszło świetnie):**
  - Wybór Keycloak okazał się strzałem w dziesiątkę — zdejmuje narzut związany z kryptografią i obsługą haseł.
  - Środowisko Docker Compose podnosi się powtarzalnie na stacji roboczej każdego członka zespołu.
- **SAD / MAD (Wyzwania organizacyjne):**
  - Reorganizacja zespołu w trakcie Sprintu 1 (rezygnacja pierwotnego PM) wymusiła pilne uporządkowanie tablicy zadań i podziału odpowiedzialności.
  - Krótkotrwałe ryzyko utraty tempa przy przekazywaniu obowiązków koordynacyjnych.
- **Action Items (Wdrożony plan naprawczy):**
  1. **Przemysław Kotwica** objął funkcję Project Managera, Scrum Mastera oraz Proxy Product Ownera, łącząc ją z rolą QA.
  2. Wprowadzono krótkie, regularne synchronizacje (Daily Scrum na Discordzie) w celu natychmiastowego wykrywania blokerów.
  3. Zaktualizowano macierz RACI i uproszczono ścieżkę decyzyjną w zespole.

---

### SPRINT 2: Dynamiczne Cechy Zasobów i Silnik Rezerwacji bez Kolizji
- **Okres realizacji:** 28.10.2026 – 10.11.2026 (14 dni) | **Status:** Zakończony
- **Cel Sprintu (Sprint Goal):** Zaimplementowanie elastycznego katalogu typów zasobów w JSONB oraz zbudowanie niezawodnego mechanizmu tworzenia rezerwacji chronionego na poziomie bazy danych przed kolizjami.
- **Zadania zrealizowane (34 SP):**

| ID | Zadanie | Wykonawca | Estymata | Status |
| :---: | :--- | :---: | :---: | :---: |
| `TSK-05` | Definiowanie typów zasobów ze schematem JSONB i walidator `AttributeValidator` | Artur M. | 5 SP | Done |
| `TSK-06` | CRUD zasobów, galeria zdjęć (`resource_photo`), okna dostępności (`availability_window`) | Artur M. / Agnieszka P. | 8 SP | Done |
| `TSK-07` | Kontroler i serwis rezerwacji (`POST /api/reservations`, `DELETE /api/reservations/{id}`) | Artur M. | 5 SP | Done |
| `TSK-08` | Rozszerzenie `btree_gist`, więzy `EXCLUDE USING gist` i mapowanie błędu `23P01` | Artur M. | 13 SP | Done |
| `TSK-18` | Aspekt audytowy Spring AOP `@Audited` rejestrujący akcje w `audit_log` | Przemysław K. / Artur M. | 3 SP | Done |

- **Inkrement Sprintu:** Administrator tworzy dowolne typy zasobów (np. Sale z liczbą miejsc, Samochody). Użytkownik rezerwuje i anuluje sloty, a baza gwarantuje odrzucenie kolizji kodem HTTP `409 Conflict`.

#### Retrospekcja Sprintu 2
- **Technika:** *Start / Stop / Continue*.
- **Co poszło dobrze (Continue):**
  - Wstępne testy współbieżności potwierdziły skuteczność więzów PostgreSQL (`EXCLUDE USING gist`).
  - Nowa organizacja pracy po zmianie w Sprincie 1 zadziałała bardzo sprawnie — wszystkie zadania domknięto w terminie.
- **Co wymagało poprawy (Stop / Fix):**
  - Mapowanie kolumn `JSONB` w Hibernate 6.6 wymagało jawnego użycia adnotacji `@JdbcTypeCode(SqlTypes.JSON)` — diagnoza zajęła pół dnia.
- **Action Items (Start):**
  - Stworzyć wspólną klasę bazową dla testów integracyjnych Testcontainers, aby przyspieszyć uruchamianie testów repozytoriów w CI.

---

### SPRINT 3: Silnik Polityk Rezerwacji, Ścieżka Akceptacji i Wyszukiwarka
- **Okres realizacji:** 11.11.2026 – 24.11.2026 (14 dni) | **Status:** Zakończony
- **Cel Sprintu (Sprint Goal):** Implementacja wzorca Strategy dla polityk biznesowych (max czas, min wyprzedzenie, grupy), przepływu akceptacji rezerwacji przez admina oraz wyszukiwarki wolnych zasobów i widoku kalendarza.
- **Zadania zrealizowane (31 SP):**

| ID | Zadanie | Wykonawca | Estymata | Status |
| :---: | :--- | :---: | :---: | :---: |
| `TSK-09` | Silnik reguł `ReservationPolicyValidator` (wzorzec Strategy) | Artur M. | 5 SP | Done |
| `TSK-10` | Ścieżka akceptacji rezerwacji (`PENDING`, approve/reject, `@Version`) | Artur M. | 5 SP | Done |
| `TSK-11` | Dynamiczne wyszukiwanie wolnych zasobów z filtrami cech (`GET /api/resources/available`) | Artur M. | 8 SP | Done |
| `TSK-21` | Integracja FullCalendar na frontendzie z widokiem własnych rezerwacji użytkownika | Agnieszka P. | 8 SP | Done |
| `TSK-22` | Frontendowe formularze filtrów wyszukiwarki i kafelki prezentacji zasobów | Agnieszka P. | 5 SP | Done |

- **Inkrement Sprintu:** Wyszukiwarka zwraca wyłącznie wolne zasoby spełniające kryteria JSONB. Zasoby wymagające akceptacji trafiają w stan `PENDING`, a użytkownik widzi swoje rezerwacje w kalendarzu FullCalendar.

#### Retrospekcja Sprintu 3
- **Technika:** *4Ls (Liked / Learned / Lacked / Longed for)*.
- **Co poszło dobrze (Liked):**
  - Wzorzec Strategy pozwolił równolegle dopisywać i testować jednostkowo kolejne reguły bez konfliktów w Git.
  - Interfejs kalendarza FullCalendar płynnie współpracuje z TanStack Query.
- **Co sprawiło trudność (Lacked):**
  - Niespójna interpretacja stref czasowych między przeglądarką a serwerem powodowała przesunięcia na granicy godzin.
- **Action Items:**
  - Egzekwować w całym API format ISO-8601 z offsetem strefy oraz przechowywać czas wyłącznie w UTC (`timestamptz`) z konwersją do strefy zasobu (`Europe/Warsaw`).

---

### SPRINT 4: Rezerwacje Cykliczne RRULE, Kolejka Oczekujących i Powiadomienia
- **Okres realizacji:** 25.11.2026 – 08.12.2026 (14 dni) | **Status:** Zakończony
- **Cel Sprintu (Sprint Goal):** Realizacja rezerwacji powtarzalnych (RFC 5545), zaimplementowanie mechanizmu listy oczekujących (Waitlist) z obsługą współbieżności oraz integracja powiadomień e-mail i panelu administracyjnego.
- **Zadania zrealizowane (34 SP):**

| ID | Zadanie | Wykonawca | Estymata | Status |
| :---: | :--- | :---: | :---: | :---: |
| `TSK-12` | Obsługa reguł RRULE przez `ical4j` i endpoint podglądu serii (`series/preview`) | Artur M. | 8 SP | Done |
| `TSK-13` | Transakcyjny zapis całej serii rezerwacji z gwarancją atomowości | Artur M. | 5 SP | Done |
| `TSK-14` | Moduł listy oczekujących (`waitlist_entry`) z blokadą `FOR UPDATE SKIP LOCKED` | Artur M. | 8 SP | Done |
| `TSK-15` | Integracja Spring Mail + Thymeleaf, wysyłka do Mailpit oraz powiadomienia in-app | Agnieszka P. | 5 SP | Done |
| `TSK-23` | Panel administracyjny UI: podgląd kolejki oczekujących i zarządzanie zasobami | Agnieszka P. | 8 SP | Done |

- **Inkrement Sprintu:** Użytkownik planuje cykliczne spotkania semestralne z podglądem konfliktów. Po zwolnieniu slotu pierwszy oczekujący z kolejki natychmiast otrzymuje e-mail (widoczny w Mailpit) oraz powiadomienie in-app.

#### Retrospekcja Sprintu 4
- **Technika:** *Sailboat (Wiatr / Kotwice / Skały)*.
- **Co przyspieszało zespół (Wiatr):**
  - Zastosowanie `FOR UPDATE SKIP LOCKED` wyeliminowało ryzyko zakleszczeń przy równoległym zwalnianiu terminów.
  - Szablony e-mail w Thymeleaf i podgląd w Mailpit mocno usprawniły weryfikację powiadomień.
- **Co spowalniało (Kotwice):**
  - Generowanie i weryfikacja serii cyklicznych przy zmianie czasu (DST) wymagały dodatkowych testów brzegowych.
- **Action Items:**
  - Domknąć testy integracyjne powiadomień (GreenMail) oraz przenieść pełne scenariusze użytkownika do automatyzacji E2E w Playwright w Sprincie 5.

---

### SPRINT 5: Analityka Biznesowa, Testy Automatyczne E2E i Domknięcie Projektu
- **Okres realizacji:** 09.12.2026 – 10.01.2027 *(2 tygodnie pracy z uwzględnieniem przerwy świąteczno-noworocznej)* | **Status:** W trakcie (stan na 19.12.2026)
- **Cel Sprintu (Sprint Goal):** Implementacja agregacji analitycznych SQL (heatmapa, utylizacja), integracja eksportu iCalendar, pełne testy współbieżności i E2E w Playwright oraz skompletowanie i publiczne opublikowanie dokumentacji końcowej.
- **Zadania zaplanowane (34 SP):**

| ID | Zadanie | Wykonawca | Estymata | Status (19.12) |
| :---: | :--- | :---: | :---: | :---: |
| `TSK-16` | Panel administratora: integracja z Keycloak Admin API (blokowanie kont, grupy) | Artur M. | 5 SP | Done |
| `TSK-17` | Moduł statystyk SQL (utylizacja zasobów, heatmapa godzinowa, podsumowania) | Artur M. | 5 SP | Done |
| `TSK-19` | Eksport do formatu iCalendar (`.ics`) i unikalne tokeny subskrypcji | Artur M. | 3 SP | Done |
| `TSK-25` | Testy współbieżności (20 równoległych wątków) w Testcontainers | Przemysław K. / Artur M. | 8 SP | Done |
| `TSK-24` | Automatyzacja testów Playwright (TypeScript) i raportowanie Allure | Przemysław K. | 8 SP | In Progress |
| `TSK-26` | Dokumentacja końcowa, przegląd OpenAPI, seed danych i publiczna strona SSG | Cały zespół | 5 SP | In Progress |

- **Planowany Inkrement Końcowy:** Kompletny, przetestowany system gotowy do demonstracji końcowej na laboratorium wraz z publicznie dostępną dokumentacją techniczną i onboardingową.

#### Retrospekcja Sprintu 5 i Podsumowanie Projektu *(wersja robocza — do finalnego zatwierdzenia po 10.01.2027)*
- **Co do tej pory zrealizowano wzorowo:**
  - Pokryto kluczowe wymagania z karty modułu i specyfikacji projektu powiązanego.
  - Zespół sprawnie poradził sobie ze zmianą składu osobowego w Sprincie 1, utrzymując jakość kodu i terminowość inkrementów.
  - Zaprojektowano spójną, dobrze udokumentowaną architekturę (modularny monolit, ADR, testy współbieżności).
- **Kwestie do domknięcia w końcówce Sprintu 5:**
  - Pełne uruchomienie pakietu Playwright E2E na środowisku Docker Compose i weryfikacja raportu Allure.
  - Weryfikacja końcowej checklisty oddania (seed danych, Swagger UI, publiczny deploy strony dokumentacji na GitHub Pages).
- **Wnioski na przyszłe projekty:**
  - Warto od Sprintu 0 stosować praktyki cross-trainingu i współdzielenia dokumentacji operacyjnej, aby zmniejszyć tzw. *bus factor* w małych zespołach.

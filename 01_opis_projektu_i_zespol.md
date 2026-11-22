# 01. Opis Projektu, Organizacja i Zespół Projektowy

> **Wymaganie zaliczeniowe:** A — Dostarczenie tematu oraz opisu projektu, przedstawienie grupy projektowej oraz ról jakie pełnią osoby w zespole (przydzielenie roli każdej osobie w zespole).

---

## 1. Metryka i Geneza Projektu

- **Temat projektu:** System do rezerwacji współdzielonych zasobów i pomieszczeń (*Resource Booking System*)
- **Przedmiot:** Wprowadzenie do zarządzania projektami deweloperskimi (WDZPD)
- **Koordynator modułu:** mgr inż. Marcin Tracz
- **Jednostka:** Collegium Witelona Uczelnia Państwowa w Legnicy, Wydział Nauk Technicznych i Ekonomicznych
- **Kierunek i semestr:** Informatyka, semestr 5 (studia stacjonarne I stopnia), specjalność PAM (Programowanie aplikacji mobilnych i internetowych)
- **Grupa dziekańska:** INF3 PAM 2(2)
- **Repozytoria bazowe powiązane z przedmiotem projektowym:**
  - Backend: `https://github.com/s3PAMs5-ResourceBooking/resourceBookingSystem-BE.git`
  - Frontend: `https://github.com/s3PAMs5-ResourceBooking/resourceBookingSystem-FE.git`

### 1.1. Wizja i Cel Biznesowy
Nowoczesne organizacje, uczelnie i przedsiębiorstwa borykają się z problemem nieefektywnego gospodarowania współdzielonymi zasobami rzeczowymi oraz przestrzennymi (sale konferencyjne, laboratoria, stanowiska robocze, samochody służbowe, specjalistyczny sprzęt multimedialny i pomiarowy). Do typowych problemów należą:
- kolizje rezerwacji (tzw. overbooking),
- brak transparentności harmonogramu dostępności,
- rezerwacje „widmo” (zasób zarezerwowany, lecz niewykorzystany),
- brak możliwości elastycznego definiowania unikalnych cech sprzętu (np. liczba miejsc, obecność projektora, typ silnika pojazdu) bez konieczności ingerencji w kod źródłowy systemu.

**Głównym celem projektu** jest zaprojektowanie, wytworzenie i wdrożenie skalowalnego, bezpiecznego i wysoce dostępnego systemu rezerwacji online. Kluczowymi determinantami sukcesu są: **bezwzględna gwarancja braku kolizji czasowych** na poziomie silnika bazodanowego, pełna separacja tożsamości poprzez serwer OAuth2/OIDC (Keycloak), obsługa rezerwacji cyklicznych (standard RFC 5545) oraz automatyczna kolejka oczekujących (waitlist) z inteligentnym powiadamianiem użytkowników w przypadku zwolnienia terminu.

---

## 2. Zespół Projektowy i Role

Projekt realizowany jest w metodyce **Scrum / Agile**. Zespół projektowy przejął pełną odpowiedzialność za wytworzenie produktu od fazy koncepcyjnej, przez architekturę, implementację, testy, po dokumentację wdrożeniową.

### 2.1. Skład Zespołu i Profile Kompetencyjne

```mermaid
graph TD
    subgraph "Struktura Zespołu Projektowego (Stan Aktualny)"
        PM["<b>Przemysław Kotwica</b><br/>Project Manager (PM) / Scrum Master<br/>Lead QA Engineer & System Analyst"]
        BE["<b>Artur Malinowski</b><br/>Lead Backend Developer<br/>System Architect & DevOps"]
        FE["<b>Agnieszka Piotrowska</b><br/>Frontend Developer / UI/UX<br/>Backend Support Developer"]
    end
    PM <--> BE
    PM <--> FE
    BE <--> FE
```

#### 1. Przemysław Kotwica
- **Rola podstawowa:** Project Manager (PM) & Scrum Master
- **Rola techniczna:** Lead QA Engineer & Tester / Analityk Systemowy
- **Główne obowiązki:**
  - Nadzór nad realizacją harmonogramu, organizacja i moderacja ceremonii Scrum (Planning, Daily, Review, Retrospective).
  - Prowadzenie rejestru ryzyka, zarządzanie zakresem projektu (Product Backlog) i komunikacja z interesariuszami.
  - Projektowanie scenariuszy testowych, testy akceptacyjne (UAT), przygotowanie i utrzymanie środowiska testów automatycznych E2E w Playwright i Postman.
  - Opracowanie i konsolidacja całościowej dokumentacji projektowej i zarządczej.

#### 2. Artur Malinowski
- **Rola podstawowa:** Lead Backend Developer
- **Rola techniczna:** Architekt Systemowy & DevOps Engineer
- **Główne obowiązki:**
  - Projektowanie architektury modularnego monolitu w Spring Boot oraz modelu bazy danych PostgreSQL.
  - Implementacja mechanizmów atomowości, współbieżności i integralności (PostgreSQL `EXCLUDE USING gist`, blokady optymistyczne `@Version`, `FOR UPDATE SKIP LOCKED`).
  - Konfiguracja środowiska kontenerowego (Docker Compose), pipeline CI/CD w GitHub Actions oraz integracja serwera tożsamości Keycloak.
  - Implementacja rdzennych usług domenowych (serwis rezerwacji, silnik reguł biznesowych, obsługa serii RRULE i eksportu iCalendar).

#### 3. Agnieszka Piotrowska
- **Rola podstawowa:** Frontend Developer & UI/UX Designer
- **Rola techniczna:** Fullstack / Backend Support Developer
- **Główne obowiązki:**
  - Projektowanie interfejsu użytkownika w aplikacji Figma zgodnie z wytycznymi ergonomii (UX) i dostępności.
  - Implementacja aplikacji klienckiej SPA w oparciu o React 18, Vite, Material-UI, TanStack Query oraz FullCalendar.
  - Integracja biblioteki `react-oidc-context` z serwerem Keycloak (obsługa PKCE, ciche odświeżanie tokenów).
  - Wsparcie prac backendowych w zakresie endpointów prezentacyjnych, DTO i szablonów e-mail Thymeleaf.

---

## 3. Aktualizacja Organizacyjna: Zarządzanie Zmianą Personalną

W toku wczesnej fazy realizacji projektu (Sprint 1) zaszła istotna, nieplanowana zmiana personalna w zespole projektowym:
- **Stan pierwotny:** Funkcję Project Managera pełniła **Elżbieta Kmiecik**, natomiast Przemysław Kotwica odpowiadał wyłącznie za jakość i testy oprogramowania (QA/Tester).
- **Zdarzenie kryzysowe:** Elżbieta Kmiecik podjęła decyzję o opuszczeniu zespołu i porzuceniu projektu z przyczyn osobistych/organizacyjnych.
- **Działania naprawcze (Change & Risk Management):**
  1. **Przejęcie roli PM:** Zgodnie z jednomyślną decyzją pozostałych członków zespołu, wszelkie dotychczasowe obowiązki Project Managera oraz koordynację procesu wytwórczego przejął **Przemysław Kotwica**, łącząc je z dotychczasową rolą analityczno-testową.
  2. **Reallokacja zadań technicznych:** Zadania z zakresu analityki biznesowej i dokumentacji zostały rozdzielone pomiędzy PM a Architekta. Front-end Developer (Agnieszka Piotrowska) przejęła dodatkowo część zadań związanych z szablonami powiadomień i endpointami pomocniczymi.
  3. **Wpływ na harmonogram:** Dzięki natychmiastowej reakcji i rekonfiguracji tablicy zadań w GitHub Projects, harmonogram oddania kluczowych etapów nie doznał opóźnień. Wszystkie założenia funkcjonalne (MVP oraz funkcje zaawansowane) zostały w pełni zabezpieczone.

Poniższy diagram obrazuje reorganizację przepływu ról i kompetencji:

```mermaid
flowchart LR
    subgraph "Przed Zmianą (Sprint 0 / początek Sprintu 1)"
        EK[Elżbieta Kmiecik<br/>Rola: Project Manager]
        PK_OLD[Przemysław Kotwica<br/>Rola: QA / Tester]
        AM_OLD[Artur Malinowski<br/>Rola: Backend / DevOps]
        AP_OLD[Agnieszka Piotrowska<br/>Rola: Frontend / UI]
    end

    subgraph "Zdarzenie Kryzysowe"
        LEAVE{"Odejście z zespołu<br/>(E. Kmiecik)"}
    end

    subgraph "Po Zmianie (Stan Docelowy - Sprinty 1-5)"
        PK_NEW["<b>Przemysław Kotwica</b><br/>Project Manager & QA Lead<br/><i>(Przejęcie 100% obowiązków PM)</i>"]
        AM_NEW["<b>Artur Malinowski</b><br/>Backend & DevOps Lead"]
        AP_NEW["<b>Agnieszka Piotrowska</b><br/>Frontend Lead & Fullstack Support"]
    end

    EK --> LEAVE
    PK_OLD --> PK_NEW
    LEAVE -.->|Przejęcie roli PM| PK_NEW
    AM_OLD --> AM_NEW
    AP_OLD --> AP_NEW
```

---

## 4. Macierz Odpowiedzialności RACI (Zaktualizowana)

Macierz RACI określa podział ról w projekcie według czterech poziomów zaangażowania:
- **R (Responsible):** Osoba odpowiedzialna za bezpośrednie wykonanie zadania.
- **A (Accountable):** Osoba ostatecznie rozliczana za poprawność i dostarczenie efektu (tylko jedna rola na zadanie).
- **C (Consulted):** Osoba, z którą konsultowane są decyzje merytoryczne (doradca).
- **I (Informed):** Osoba informowana o postępach i wynikach prac.

| Obszar / Zadanie projektowe | Przemysław Kotwica (PM / QA) | Artur Malinowski (Backend / DevOps) | Agnieszka Piotrowska (Frontend / Dev) | *Elżbieta Kmiecik (archiwalna)* |
| :--- | :---: | :---: | :---: | :---: |
| **Zarządzanie projektem i ceremonie Scrum** | **A / R** | C | C | *Wyłączona (dawniej A)* |
| **Prowadzenie dokumentacji zarządczej i WBS** | **A / R** | C | C | *Wyłączona (dawniej R)* |
| **Zarządzanie rejestrem ryzyka i ADR** | **A** | **R** | C | *Wyłączona* |
| **Architektura systemu i model danych PostgreSQL** | C | **A / R** | C | *Wyłączona* |
| **Konfiguracja środowiska Docker i CI/CD** | I | **A / R** | I | *Wyłączona* |
| **Konfiguracja serwera Keycloak i integracja OIDC** | C | **A / R** | C | *Wyłączona* |
| **Implementacja REST API i mechanizmów blokad** | I | **A / R** | C | *Wyłączona* |
| **Projekt makiet UI/UX w Figma** | C | I | **A / R** | *Wyłączona* |
| **Implementacja aplikacji klienckiej React SPA** | I | C | **A / R** | *Wyłączona* |
| **Integracja kalendarza (FullCalendar) i formularzy** | I | C | **A / R** | *Wyłączona* |
| **Projekt i wykonanie testów jednostkowych/integracyjnych** | C | **A / R** | R | *Wyłączona* |
| **Projekt i wykonanie testów E2E / współbieżności** | **A / R** | C | C | *Wyłączona* |
| **Testy akceptacyjne (UAT) i odbiór wymagań** | **A / R** | I | I | *Wyłączona* |
| **Przygotowanie instrukcji wdrożeniowej (Onboarding)** | **A** | **R** | C | *Wyłączona* |

---

## 5. Standardy Pracy i Komunikacji w Zespole

Aby zapewnić najwyższą jakość wytwarzanego oprogramowania oraz przejrzystość procesów w zespole, zdefiniowano poniższe reguły operacyjne:

1. **Komunikacja bieżąca:** 
   - Kanał tekstowy i głosowy Discord do codziennych ustaleń deweloperskich.
   - Poczta uczelniana Google Workspace (domena `@studenci.collegiumwitelona.pl`) do oficjalnych kontaktów z prowadzącymi.
2. **Tablica projektowa (GitHub Projects / Issues):**
   - Wszystkie zadania podlegają rejestracji jako GitHub Issue z etykietami typu (`feat`, `fix`, `test`, `docs`) oraz przypisaniem do kamienia milowego (Milestone odpowiadający Sprintowi).
   - Przepływ zadań: `To Do` -> `In Progress` -> `In Review` -> `Done`.
3. **Praktyki Git i Code Review:**
   - Gałąź `dev` jako gałąź integracyjna zabezpieczona regułami Branch Protection.
   - Nowe funkcjonalności tworzone na gałęziach `feature/<issue-id>-<skrot>`, poprawki `fix/...`.
   - Każdy Pull Request wymaga zielonego statusu pipeline GitHub Actions (`./mvnw verify` oraz linter FE) oraz minimum 1 akceptacji (Code Review) innego członka zespołu.
   - Scalanie wyłącznie metodą **Squash and Merge** z zachowaniem standardu *Conventional Commits*.
4. **Definicja Ukończenia (Definition of Done — DoD):**
   - Kod źródłowy spełnia standardy czystego kodu i przechodzi testy lintera.
   - Każdy nowy endpoint posiada udokumentowany kontrakt OpenAPI/Swagger.
   - Pokrycie nowej logiki biznesowej testami jednostkowymi i integracyjnymi (Testcontainers).
   - Nowe tabele i zmiany schematu dodane wyłącznie jako nowe migracje Flyway (`V<n>__opis.sql`).
   - Brak błędów regresji w środowisku uruchomieniowym Docker Compose.

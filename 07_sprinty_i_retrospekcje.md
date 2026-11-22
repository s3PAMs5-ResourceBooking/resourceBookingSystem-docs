# 07. Realizacja Sprintów Scrum i Retrospekcje Zespołowe

> **Wymaganie zaliczeniowe:** F — Rozpisanie wszystkich tasków na sprinty np. 1 lub 2-tygodniowe (SCRUM), oraz realizacja sprintów przy użyciu GitHub Issues / Projects. Prowadzenie retrospekcji sprintu (*Sprint Retrospective*) po każdym sprincie.

---

## 1. Harmonogram Sprintów i Rozkład Prac

Projekt został zrealizowany w modelu **Scrum** w ramach 5 dwutygodniowych sprintów w semestrze zimowym roku akademickiego 2026/2027.

```mermaid
gantt
    title Harmonogram Sprintów Projektowych (Resource Booking System)
    dateFormat  YYYY-MM-DD
    section Sprint 1
    Szkielet, Docker, Keycloak, OIDC, JIT      :active, s1, 2026-10-14, 2026-10-27
    Kryzys i rekonfiguracja zespołu (PM)      :crit, 2026-10-19, 2026-10-22
    section Sprint 2
    Typy zasobów JSONB, CRUD, Zdjęcia         :s2, 2026-10-28, 2026-11-10
    Rezerwacje, PostgreSQL EXCLUDE, Test 20w  :s2b, 2026-11-02, 2026-11-10
    section Sprint 3
    Polityki Strategy, Zatwierdzanie PENDING  :s3, 2026-11-11, 2026-11-24
    Wyszukiwarka wolnych zasobów, React Cal   :s3b, 2026-11-15, 2026-11-24
    section Sprint 4
    Rezerwacje cykliczne RRULE (RFC 5545)     :s4, 2026-11-25, 2026-12-08
    Lista oczekujących SKIP LOCKED, E-maile   :s4b, 2026-11-28, 2026-12-08
    section Sprint 5
    Statystyki SQL, Audyt AOP, iCalendar      :s5, 2026-12-09, 2026-12-22
    Testy Playwright E2E, Dokumentacja, Seed  :s5b, 2026-12-14, 2027-01-10
```

---

## 2. Raporty z Realizacji Poszczególnych Sprintów

---

### SPRINT 1: Infrastruktura, Bezpieczeństwo i Integracja Tożsamości Keycloak
- **Okres realizacji:** 14.10.2026 – 27.10.2026 (14 dni)
- **Cel Sprintu (Sprint Goal):** Uruchomienie zintegrowanego środowiska kontenerowego (Docker Compose), skonfigurowanie serwera tożsamości Keycloak z dostawcami Google i GitHub oraz zabezpieczenie bezstanowego backendu Spring Boot tokenem JWT.
- **Zadania zrealizowane (Story Points: 29 SP):**
  - `TSK-01` Konteneryzacja Docker Compose (PostgreSQL 16, Keycloak 26, Mailpit, backend) [5 SP]
  - `TSK-02` Konfiguracja realmu Keycloak, ról `USER`/`ADMIN` oraz eksport do `realm-export.json` [8 SP]
  - `TSK-03` Implementacja Spring Security OAuth2 Resource Server i walidacja JWKS [5 SP]
  - `TSK-04` JIT User Provisioning (tworzenie encji `app_user` przy pierwszym żądaniu) [3 SP]
  - `TSK-20` Inicjalizacja projektu React 18 SPA (Vite, Material-UI, `react-oidc-context`) [8 SP]
- **Inkrement Sprintu:** Działający backend i frontend, użytkownik może zarejestrować się w Keycloak, odebrać e-mail aktywacyjny w Mailpit, zalogować się przez GitHub i odczytać swój profil z `/api/me`.

#### Retrospekcja Sprintu 1 (Sprint Retrospective)
- **Technika:** *Mad / Sad / Glad* + Analiza Przyczyn Źródłowych (*Root Cause Analysis*).
- **GLAD (Co poszło świetnie):**
  - Wybór Keycloak okazał się strzałem w dziesiątkę — zdejmuje 100% narzutu związanego z kryptografią i resetem haseł.
  - Środowisko Docker Compose podnosi się natychmiast na maszynie każdego członka zespołu.
- **SAD / MAD (Kryzys Zespołowy):**
  - **Odejście Elżbiety Kmiecik z projektu:** W połowie sprintu (19.10) pierwotna PM porzuciła zespół, pozostawiając nieuporządkowane zadania w backlogu i niekompletną dokumentację wstępną.
  - Początkowy szok organizacyjny i ryzyko utraty tempa prac.
- **Decyzje i Wdrożony Plan Naprawczy (Action Items):**
  1. **Przemysław Kotwica** oficjalnie objął funkcję Project Managera i Scrum Mastera, łącząc ją z rolą QA.
  2. Wprowadzono codzienne 10-minutowe synchronizacje (Daily Scrum na Discordzie) w celu natychmiastowego wyłapywania blokerów.
  3. Zaktualizowano macierz RACI i uproszczono strukturę decyzyjną — zespół stał się bardziej zwinny i zintegrowany.

---

### SPRINT 2: Dynamiczne Cechy Zasobów i Silnik Rezerwacji bez Kolizji
- **Okres realizacji:** 28.10.2026 – 10.11.2026 (14 dni)
- **Cel Sprintu (Sprint Goal):** Zaimplementowanie elastycznego katalogu typów zasobów w JSONB oraz zbudowanie niezawodnego mechanizmu tworzenia rezerwacji chronionego na poziomie bazy danych przed kolizjami.
- **Zadania zrealizowane (Story Points: 34 SP):**
  - `TSK-05` Definiowanie typów zasobów ze schematem JSONB i walidator `AttributeValidator` [5 SP]
  - `TSK-06` CRUD zasobów, galeria zdjęć (`resource_photo`), okna dostępności (`availability_window`) [8 SP]
  - `TSK-07` Kontroler i serwis rezerwacji (`POST /api/reservations`) [5 SP]
  - `TSK-08` Zastosowanie rozszerzenia `btree_gist` i więzów `EXCLUDE USING gist` w PostgreSQL [13 SP]
  - `TSK-18` Wdrożenie aspektu audytowego Spring AOP `@Audited` rejestrującego akcje w `audit_log` [3 SP]
- **Inkrement Sprintu:** Administrator tworzy dowolne typy zasobów (np. Sale z liczbą miejsc, Samochody). Użytkownik rezerwuje slot, a baza gwarantuje odrzucenie kolizji kodem HTTP 409.

#### Retrospekcja Sprintu 2
- **Co poszło dobrze:** 
  - Test 20 równoległych wątków potwierdził skuteczność więzów PostgreSQL — dokładnie 1 rezerwacja zapisana, 19 odrzuconych z kodem 409.
  - Nowy PM znakomicie skoordynował zadania w GitHub Projects.
- **Co można poprawić:**
  - Mapowanie JSONB w Hibernate 7 wymagało specyficznej adnotacji `@JdbcTypeCode(SqlTypes.JSON)` — stracono pół dnia na diagnozę błędu deserializacji.
- **Action Items:**
  - Stworzyć bazową klasę testową Testcontainers, aby kolejne testy repozytoriów uruchamiały się szybciej.

---

### SPRINT 3: Silnik Polityk Rezerwacji, Ścieżka Akceptacji i Wyszukiwarka
- **Okres realizacji:** 11.11.2026 – 24.11.2026 (14 dni)
- **Cel Sprintu (Sprint Goal):** Implementacja wzorca Strategy dla polityk biznesowych (max czas, min wyprzedzenie), przepływ akceptacji rezerwacji przez admina oraz inteligentna wyszukiwarka wolnych zasobów.
- **Zadania zrealizowane (Story Points: 34 SP):**
  - `TSK-09` Silnik reguł `ReservationPolicyValidator` (wzorzec Strategy) [5 SP]
  - `TSK-10` Ścieżka akceptacji rezerwacji (`PENDING`, `approve`, `reject` z powiadomieniem) [5 SP]
  - `TSK-11` Dynamiczne wyszukiwanie wolnych zasobów z filtrami cech (`GET /api/resources/available`) [8 SP]
  - `TSK-21` Integracja FullCalendar na frontendzie z widokiem własnych rezerwacji użytkownika [8 SP]
  - `TSK-22` Frontendowe formularze filtrów wyszukiwarki i kafelki prezentacji zasobów [8 SP]
- **Inkrement Sprintu:** Wyszukiwarka zwraca wyłącznie wolne zasoby spełniające kryteria JSONB. Zasoby wymagające akceptacji wchodzą w stan PENDING i są akceptowane przez panel admina.

#### Retrospekcja Sprintu 3
- **Co poszło dobrze:**
  - Architektura oparta na wzorcu Strategii pozwoliła na bezproblemowe dodawanie kolejnych reguł biznesowych bez modyfikacji głównego serwisu.
  - Frontend kalendarza wygląda nowocześnie i działa bardzo płynnie.
- **Co można poprawić:**
  - Różnice w interpretacji stref czasowych pomiędzy przeglądarką użytkownika a serwerem.
- **Action Items:**
  - Ścisłe egzekwowanie formatu ISO-8601 z pełnym offsetem strefy (`Europe/Warsaw`) we wszystkich DTO.

---

### SPRINT 4: Rezerwacje Cykliczne RRULE, Kolejka Oczekujących i Powiadomienia
- **Okres realizacji:** 25.11.2026 – 08.12.2026 (14 dni)
- **Cel Sprintu (Sprint Goal):** Realizacja rezerwacji powtarzalnych zgodnie ze standardem RFC 5545, zaimplementowanie mechanizmu listy oczekujących (Waitlist) oraz integracja powiadomień e-mail.
- **Zadania zrealizowane (Story Points: 34 SP):**
  - `TSK-12` Obsługa reguł RRULE przez bibliotekę `ical4j` i endpoint podglądu serii (`preview`) [8 SP]
  - `TSK-13` Transakcyjny zapis całej serii rezerwacji z gwarancją atomowości [5 SP]
  - `TSK-14` Moduł listy oczekujących (`waitlist_entry`) z blokadą `FOR UPDATE SKIP LOCKED` [8 SP]
  - `TSK-15` Integracja Spring Mail + Thymeleaf, wysyłka e-maili do Mailpit oraz powiadomienia in-app [5 SP]
  - `TSK-23` Panel administracyjny UI: podgląd kolejki oczekujących i zarządzanie zasobami [8 SP]
- **Inkrement Sprintu:** Użytkownik planuje cykliczne spotkania semestralne. W przypadku braku miejsc zapisuje się na listę oczekujących; gdy slot się zwalnia, otrzymuje e-mail z 30-minutowym prawem pierwszeństwa.

#### Retrospekcja Sprintu 4
- **Co poszło dobrze:**
  - Zastosowanie `FOR UPDATE SKIP LOCKED` całkowicie wyeliminowało ryzyko zakleszczeń bazy przy równoległym zwalnianiu slotów.
  - Szablony e-mail w Thymeleaf prezentują się profesjonalnie.
- **Co można poprawić:**
  - Podgląd serii wymagał sporej liczby obliczeń dat — zoptymalizowano algorytm generowania dat wystąpień.
- **Action Items:**
  - Przygotować testy integracyjne weryfikujące poprawność powiadomień e-mail przy użyciu mock-serwera GreenMail.

---

### SPRINT 5: Analityka Biznesowa, Testy Automatyczne E2E i Domknięcie Projektu
- **Okres realizacji:** 09.12.2026 – 22.12.2026 / testy końcowe do 10.01.2027
- **Cel Sprintu (Sprint Goal):** Implementacja agregacji analitycznych w SQL (heatmapa, utylizacja), integracja eksportu iCal, wdrożenie pełnego pakietu testów Playwright E2E oraz skompletowanie dokumentacji końcowej.
- **Zadania zrealizowane (Story Points: 31 SP):**
  - `TSK-16` Panel administratora: integracja z Keycloak Admin API (blokowanie kont, grupy) [5 SP]
  - `TSK-17` Moduł statystyk SQL (wskaźnik wykorzystania zasobów, heatmapa godzinowa) [5 SP]
  - `TSK-19` Eksport do formatu iCalendar (`.ics`) i generowanie unikalnych tokenów kalendarza [3 SP]
  - `TSK-24` Automatyzacja testów Playwright (TypeScript) weryfikujących pełne scenariusze biznesowe [8 SP]
  - `TSK-25` Testy obciążeniowe i weryfikacja współbieżności w Testcontainers [5 SP]
  - `TSK-26` Przygotowanie dokumentacji wdrożeniowej, kontraktów OpenAPI i seed danych [5 SP]
- **Inkrement Sprintu:** Kompletny, w 100% zintegrowany system, gotowy do odbioru i demonstracji na laboratorium przed prowadzącym.

#### Retrospekcja Końcowa Projektu (Overall Project Retrospective)
- **Co zrobiliśmy wzorowo:**
  - Projekt zrealizował 100% wymagań z karty modułu i założeń prowadzących.
  - Zespół wykazał się wyjątkową dojrzałością i odpornością na kryzys organizacyjny — odejście pierwotnego PM nie wpłynęło negatywnie na jakość techniczną dostarczonego oprogramowania.
  - Zbudowano architekturę klasy enterprise: silne typowanie, zero-trust security, niezawodność bazy danych.
- **Wnioski na przyszłość:**
  - Od samego początku projektu należy stosować rotację ról i cross-training, aby wiedza organizacyjna nie skupiała się w rękach jednej osoby.

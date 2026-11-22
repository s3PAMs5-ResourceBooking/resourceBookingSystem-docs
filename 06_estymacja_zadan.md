# 06. Estymacja Zadań Projektowych (Planning Poker)

> **Wymaganie zaliczeniowe:** E — Stworzenie estymaty wszystkich zadań do realizacji w projekcie. W estymacji ma brać udział cały zespół — tzn. każdy członek zespołu powinien wyestymować wszystkie zadania do realizacji według własnego uznania.

---

## 1. Metodyka i Reguły Sesji Estymacyjnej

W celu rzetelnego oszacowania pracochłonności zadań z Product Backlogu, zespół przeprowadził formalną sesję **Planning Poker** (Estymacja zwinna). 

### 1.1. Zasady Gry Planning Poker
1. **Skala estymacji:** Zmodyfikowany ciąg Fibonacciego: `1, 2, 3, 5, 8, 13, 21` Story Points (SP).
   - `1 SP` — Zadanie trywialne, powtarzalne (np. prosty endpoint DTO, drobna zmiana CSS).
   - `3 SP` — Średniej złożoności komponent lub proste zapytanie bazodanowe.
   - `5 SP` — Standardowa funkcjonalność biznesowa (np. CRUD z walidacją i testami).
   - `8 SP` — Zadanie złożone, wymagające integracji wielu modułów lub mechanizmów asynchronicznych.
   - `13 SP` — Wyjątkowo trudne wyzwanie architektoniczne (np. obsługa współbieżności, integracja OIDC).
   - `21 SP` — Zadanie zbyt obszerne, wymagające dekompozycji przed realizacją w sprincie.
2. **Niezależność ocen:** Każdy uczestnik sesji wybierał kartę w tajemnicy, a ujawnienie następowało symultanicznie na komendę moderatora.
3. **Dyskusja nad skrajnościami:** W przypadku rozbieżności (np. Artur: 3, Agnieszka: 8), osoby o skrajnych ocenach przedstawiały swoje argumenty (ryzyka technologiczne, brakujące biblioteki, narzut na testy), po czym następowała runda re-estymacji w celu wypracowania **Konsensusu Zespołowego**.
4. **Uczestnicy sesji:**
   - **AM:** Artur Malinowski (Backend Lead / DevOps)
   - **AP:** Agnieszka Piotrowska (Frontend Lead / Fullstack)
   - **PK:** Przemysław Kotwica (PM / QA Lead / Analityk)
   - *(Adnotacja historyczna: W sesji wstępnej Sprintu 0 uczestniczyła również Elżbieta Kmiecik [EK]; po jej odejściu dokonano weryfikacji i ostatecznego zatwierdzenia konsensusu przez 3-osobowy zespół realizacyjny).*

---

## 2. Szczegółowa Macierz Estymacji Wszystkich Zadań (Story Points)

| ID | Zadanie do realizacji (User Story / Task) | Artur (AM) | Agnieszka (AP) | Przemysław (PK) | *Elżbieta (EK)* | Konsensus (SP) | Przeliczenie na roboczogodziny (h) |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **TSK-01** | Szkielet Docker Compose (PostgreSQL, Keycloak, Mailpit, backend) | 5 | 8 | 5 | *5* | **5** | 20 h |
| **TSK-02** | Konfiguracja realm Keycloak (OAuth2, Google, GitHub, export JSON) | 8 | 5 | 8 | *8* | **8** | 32 h |
| **TSK-03** | Konfiguracja Spring Security OAuth2 Resource Server & JWT Validator | 5 | 8 | 5 | *8* | **5** | 20 h |
| **TSK-04** | JIT User Provisioning (tworzenie app_user przy pierwszym tokenie) | 3 | 3 | 3 | *5* | **3** | 12 h |
| **TSK-05** | Model danych i CRUD typów zasobów z walidacją schematu JSONB | 5 | 5 | 5 | *8* | **5** | 20 h |
| **TSK-06** | Zarządzanie zasobami (CRUD zasobów, obsługa zdjęć, okna godzinowe) | 8 | 8 | 8 | *8* | **8** | 32 h |
| **TSK-07** | Endpoint rezerwacji POST /api/reservations i wstępna walidacja | 5 | 3 | 5 | *5* | **5** | 20 h |
| **TSK-08** | Implementacja PostgreSQL `EXCLUDE USING gist` i testy współbieżności | 13 | 8 | 13 | *13* | **13** | 52 h |
| **TSK-09** | Wzorzec Strategy: silnik reguł `ReservationRule` (min. advance itp.) | 5 | 5 | 5 | *8* | **5** | 20 h |
| **TSK-10** | Ścieżka akceptacji rezerwacji: status PENDING, approve/reject | 5 | 5 | 5 | *5* | **5** | 20 h |
| **TSK-11** | Dynamiczne wyszukiwanie wolnych zasobów z filtrami JSONB | 8 | 8 | 8 | *13* | **8** | 32 h |
| **TSK-12** | Obsługa rezerwacji cyklicznych RRULE (RFC 5545) i podgląd serii | 8 | 13 | 8 | *8* | **8** | 32 h |
| **TSK-13** | Transakcyjny zapis całej serii "wszystko albo nic" z rollbackiem | 5 | 5 | 8 | *8* | **5** | 20 h |
| **TSK-14** | Lista oczekujących (waitlist): zapis i zwolnienie slotu (SKIP LOCKED) | 8 | 8 | 8 | *8* | **8** | 32 h |
| **TSK-15** | Szablony powiadomień e-mail (Thymeleaf + Mailpit) i in-app alerts | 3 | 5 | 5 | *5* | **5** | 20 h |
| **TSK-16** | Panel administratora: zarządzanie użytkownikami (Keycloak Admin API) | 5 | 5 | 8 | *8* | **5** | 20 h |
| **TSK-17** | Moduł statystyk SQL: utilization rate, heatmapa obłożenia, podsumowania | 5 | 8 | 5 | *8* | **5** | 20 h |
| **TSK-18** | Dziennik audytu Spring AOP `@Audited` i zapis w audit_log | 3 | 3 | 5 | *3* | **3** | 12 h |
| **TSK-19** | Eksport kalendarza do formatu iCal (ical4j) i tokeny subskrypcji | 3 | 5 | 3 | *5* | **3** | 12 h |
| **TSK-20** | Architektura React 18 SPA + Vite, Material-UI i react-oidc-context | 5 | 8 | 5 | *8* | **8** | 32 h |
| **TSK-21** | Komponent interaktywnego kalendarza FullCalendar i rezerwacja slotu | 5 | 8 | 8 | *8* | **8** | 32 h |
| **TSK-22** | Widoki wyszukiwarki, formularze filtrów dynamicznych i lista zasobów | 5 | 8 | 5 | *5* | **5** | 20 h |
| **TSK-23** | Panel administracyjny UI: zarządzanie zasobami, zatwierdzanie wniosków | 5 | 8 | 8 | *8* | **8** | 32 h |
| **TSK-24** | Automatyzacja testów E2E w Playwright i integracja z Allure Report | 5 | 5 | 13 | *8* | **8** | 32 h |
| **TSK-25** | Testy współbieżności (20 równoległych wątków) w Testcontainers | 8 | 5 | 8 | *8* | **8** | 32 h |
| **TSK-26** | Dokumentacja techniczna, OpenAPI / Swagger UI oraz seed danych | 3 | 5 | 5 | *5* | **5** | 20 h |
| **SUMA** | **Wszystkie zadania backlogu** | — | — | — | — | **162 SP** | **648 h** |

---

## 3. Przebieg Dyskusji i Rozstrzyganie Rozbieżności

W trakcie sesji doszło do kilku szczególnie pouczających dyskusji technicznych:

### Przypadek 1: Zadanie TSK-08 (PostgreSQL EXCLUDE USING gist i testy współbieżności)
- **Głosy początkowe:** AM: 13, AP: 8, PK: 13.
- **Argumentacja AP (8 SP):** Agnieszka zakładała, że dodanie jednego indeksu w pliku SQL to kwestia kilkunastu linii kodu.
- **Kontrargument AM i PK (13 SP):** Artur i Przemysław wyjaśnili, że zadanie wymaga:
  1. Włączenia rozszerzenia `btree_gist` w PostgreSQL.
  2. Poprawnego rzutowania typów stref czasowych (`tstzrange`).
  3. Obsługi kodu błędu bazy danych `23P01` w Spring Boot i przetłumaczenia go na odpowiedź RFC 7807 (`ProblemDetail`).
  4. Przygotowania skomplikowanego wielowątkowego testu integracyjnego w Testcontainers (`CountDownLatch`, 20 wątków `ExecutorService`).
- **Wynik konsensusu:** Zespół jednomyślnie zaakceptował wycenę **13 SP**.

### Przypadek 2: Zadanie TSK-20 i TSK-21 (Architektura React SPA i FullCalendar)
- **Głosy początkowe:** AM: 5, AP: 8, PK: 8.
- **Argumentacja AM (5 SP):** Gotowe biblioteki Reacta instaluje się przez `npm`, więc wdrożenie powinno być szybkie.
- **Kontrargument AP (8 SP):** Agnieszka wykazała konieczność oprogramowania odświeżania tokenów OIDC przez PKCE w tle, obsługę stanów ładowania (Skeletony), synchronizację stref czasowych między FullCalendar a backendem oraz integrację z TanStack Query.
- **Wynik konsensusu:** Zespół przyjął perspektywę Frontendu: **8 SP**.

---

## 4. Przeliczenie Estymat i Bufor Ryzyka

```mermaid
pie title Podział Nakładu Pracy (Story Points) wg Domen
    "Silnik Rezerwacji i Baza (TSK-07,08,09,10)" : 28
    "Bezpieczeństwo i Tożsamość (TSK-01..04)" : 21
    "Zarządzanie Zasobami i Wyszukiwarka (TSK-05,06,11)" : 21
    "Kolejka Oczekujących i Serie (TSK-12,13,14,15)" : 26
    "Interfejs Użytkownika React (TSK-20,21,22,23)" : 29
    "Administracja, Audyt i Statystyki (TSK-16,17,18,19)" : 16
    "Jakość, Testy E2E i Dokumentacja (TSK-24,25,26)" : 21
```

- **Łączna wycena projektu:** **162 Story Points**.
- **Współczynnik konwersji (Velocity):** Przyjęto średnią wydajność 3-osobowego zespołu na poziomie **32–35 SP / sprint (2 tygodnie)**.
- **Czas realizacji:** 5 sprintów dwutygodniowych (10 tygodni roboczych) = planowana pojemność zespołu wynosi ok. 165–175 SP, co idealnie pokrywa zidentyfikowany backlog.
- **Bufor bezpieczeństwa:** Uwzględniono 10% rezerwy czasowej na nieprzewidziane trudności integracyjne oraz obsługę zmiany organizacyjnej w zespole.

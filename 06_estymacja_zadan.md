---
label: 06. Estymacja zadań
icon: graph
order: 40
---

# 06. Estymacja Zadań Projektowych (Planning Poker)

> **Wymaganie zaliczeniowe:** E — Stworzenie estymaty wszystkich zadań do realizacji w projekcie. W estymacji ma brać udział cały zespół — tzn. każdy członek zespołu powinien wyestymować wszystkie zadania do realizacji według własnego uznania.

---

## 1. Metodyka i Reguły Sesji Estymacyjnej

W celu rzetelnego oszacowania pracochłonności i złożoności zadań wynikających z Product Backlogu ([05. Product Backlog](./05_product_backlog_i_user_stories.md)), zespół przeprowadził formalną sesję **Planning Poker** (*Agile Estimation*).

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
   - **PK:** Przemysław Kotwica (PM / Scrum Master / QA Lead)
   - *(Adnotacja historyczna: W sesji wstępnej Sprintu 0 uczestniczył również pierwotny PM zespołu [PM0]; po reorganizacji w Sprincie 1 ostateczny konsensus został zweryfikowany i zatwierdzony przez 3-osobowy zespół realizacyjny).*

---

## 2. Szczegółowa Macierz Estymacji Wszystkich Zadań (Story Points)

> **Uwaga metodyczna (wg Mike'a Cohna):** Story Points mierzą względną złożoność, niepewność i nakład pracy, a nie dokładne roboczogodziny. Kolumna godzinowa stanowi orientacyjną kalibrację zespołową (`1 SP ≈ 2 h` efektywnej pracy programistycznej) dopasowaną do akademickiego nakładu pracy w semestrze (ok. 108 h/osobę przy 125 h w bilansie ECTS).

| ID | Powiązane US | Zadanie do realizacji (Backlog Task) | Artur (AM) | Agnieszka (AP) | Przemysław (PK) | *PM0 (wstępna)* | Konsensus (SP) | Orientacyjny nakład (~h) |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **TSK-01** | `US-01` | Szkielet Docker Compose (PostgreSQL, Keycloak, Mailpit, backend) | 5 | 8 | 5 | *5* | **5** | 10 h |
| **TSK-02** | `US-01` | Konfiguracja realm Keycloak (OAuth2, Google, GitHub, export JSON) | 8 | 5 | 8 | *8* | **8** | 16 h |
| **TSK-03** | `US-02` | Konfiguracja Spring Security OAuth2 Resource Server & JWT Validator | 5 | 8 | 5 | *8* | **5** | 10 h |
| **TSK-04** | `US-01` | JIT User Provisioning (tworzenie `app_user` przy pierwszym tokenie) | 3 | 3 | 3 | *5* | **3** | 6 h |
| **TSK-05** | `US-03` | Model danych i CRUD typów zasobów z walidacją schematu JSONB | 5 | 5 | 5 | *8* | **5** | 10 h |
| **TSK-06** | `US-04` | Zarządzanie zasobami (CRUD zasobów, obsługa zdjęć, okna godzinowe) | 8 | 8 | 8 | *8* | **8** | 16 h |
| **TSK-07** | `US-05`, `US-07` | Endpoint rezerwacji `POST /api/reservations`, walidacja i anulowanie | 5 | 3 | 5 | *5* | **5** | 10 h |
| **TSK-08** | `US-05`, `US-06` | Implementacja PostgreSQL `EXCLUDE USING gist` i obsługa kolizji `23P01` | 13 | 8 | 13 | *13* | **13** | 26 h |
| **TSK-09** | `US-08` | Wzorzec Strategy: silnik reguł `ReservationRule` (min. advance, max duration, grupy) | 5 | 5 | 5 | *8* | **5** | 10 h |
| **TSK-10** | `US-09` | Ścieżka akceptacji rezerwacji: status `PENDING`, approve/reject, `@Version` | 5 | 5 | 5 | *5* | **5** | 10 h |
| **TSK-11** | `US-10` | Dynamiczne wyszukiwanie wolnych zasobów z filtrami JSONB | 8 | 8 | 8 | *13* | **8** | 16 h |
| **TSK-12** | `US-11` | Obsługa rezerwacji cyklicznych RRULE (RFC 5545) i podgląd serii | 8 | 13 | 8 | *8* | **8** | 16 h |
| **TSK-13** | `US-11` | Transakcyjny zapis całej serii „wszystko albo nic” z rollbackiem | 5 | 5 | 8 | *8* | **5** | 10 h |
| **TSK-14** | `US-12` | Lista oczekujących (waitlist): zapis i zwolnienie slotu (`SKIP LOCKED`) | 8 | 8 | 8 | *8* | **8** | 16 h |
| **TSK-15** | `US-12` | Szablony powiadomień e-mail (Thymeleaf + Mailpit) i in-app alerts | 3 | 5 | 5 | *5* | **5** | 10 h |
| **TSK-16** | `US-13` | Panel administratora: zarządzanie użytkownikami (Keycloak Admin API) | 5 | 5 | 8 | *8* | **5** | 10 h |
| **TSK-17** | `US-14` | Moduł statystyk SQL: utilization rate, heatmapa obłożenia, podsumowania | 5 | 8 | 5 | *8* | **5** | 10 h |
| **TSK-18** | `US-15` | Dziennik audytu Spring AOP `@Audited` i zapis w `audit_log` | 3 | 3 | 5 | *3* | **3** | 6 h |
| **TSK-19** | `US-17` | Eksport kalendarza do formatu iCal (`ical4j`) i tokeny subskrypcji | 3 | 5 | 3 | *5* | **3** | 6 h |
| **TSK-20** | `US-16` | Architektura React 18 SPA + Vite, Material-UI i `react-oidc-context` | 5 | 8 | 5 | *8* | **8** | 16 h |
| **TSK-21** | `US-16` | Komponent interaktywnego kalendarza FullCalendar i rezerwacja slotu | 5 | 8 | 8 | *8* | **8** | 16 h |
| **TSK-22** | `US-16` | Widoki wyszukiwarki, formularze filtrów dynamicznych i lista zasobów | 5 | 8 | 5 | *5* | **5** | 10 h |
| **TSK-23** | `US-16` | Panel administracyjny UI: zarządzanie zasobami, zatwierdzanie wniosków | 5 | 8 | 8 | *8* | **8** | 16 h |
| **TSK-24** | `US-17` | Automatyzacja testów E2E w Playwright i integracja z Allure Report | 5 | 5 | 13 | *8* | **8** | 16 h |
| **TSK-25** | `US-06` | Testy współbieżności (20 równoległych wątków) w Testcontainers | 8 | 5 | 8 | *8* | **8** | 16 h |
| **TSK-26** | `US-17` | Dokumentacja techniczna, OpenAPI / Swagger UI oraz seed danych | 3 | 5 | 5 | *5* | **5** | 10 h |
| **SUMA** | **`US-01`–`US-17`** | **Wszystkie 26 zadań backlogu** | **146 SP** | **165 SP** | **172 SP** | ***189 SP*** | **162 SP** | **324 h** |

---

## 3. Przebieg Dyskusji i Rozstrzyganie Rozbieżności

Analiza sum indywidualnych (`AM: 146 SP`, `AP: 165 SP`, `PK: 172 SP`) pokazuje naturalne różnice perspektyw w zespole: lider backendu estymował zadania serwerowe i bazodanowe bardziej optymistycznie, natomiast QA oraz frontend uwzględniali wyższy narzut na przypadki brzegowe, integrację OIDC i testy.

### Przypadek 1: Zadanie TSK-08 (PostgreSQL `EXCLUDE USING gist` i obsługa kolizji)
- **Głosy początkowe:** AM: 13, AP: 8, PK: 13.
- **Argumentacja AP (8 SP):** Agnieszka zakładała, że dodanie jednego ograniczenia w pliku SQL to kwestia kilkunastu linii kodu.
- **Kontrargument AM i PK (13 SP):** Artur i Przemysław wyjaśnili, że zadanie wymaga:
  1. Włączenia rozszerzenia `btree_gist` w PostgreSQL i poprawnego zarządzania migracją Flyway.
  2. Poprawnego użycia przedziałów półotwartych `tstzrange(start_at, end_at, '[)')` ze strefami UTC.
  3. Przechwycenia kodu błędu PostgreSQL `23P01` w `GlobalExceptionHandler` i mapowania na odpowiedź RFC 9457 (`ProblemDetail`).
- **Wynik konsensusu:** Zespół jednomyślnie zaakceptował wycenę **13 SP**.

### Przypadek 2: Zadania TSK-20 i TSK-21 (Architektura React SPA i FullCalendar)
- **Głosy początkowe:** AM: 5, AP: 8, PK: 5/8.
- **Argumentacja AM (5 SP):** Gotowe biblioteki Reacta instaluje się przez `npm`, więc konfiguracja powinna być szybka.
- **Kontrargument AP (8 SP):** Agnieszka wykazała konieczność oprogramowania odświeżania tokenów OIDC przez PKCE w tle, obsługi stanów ładowania, synchronizacji stref czasowych między FullCalendar a backendem oraz integracji z TanStack Query.
- **Wynik konsensusu:** Zespół przyjął perspektywę Frontendu: **8 SP** dla obu zadań.

### Przypadek 3: Zadanie TSK-24 (Automatyzacja testów E2E w Playwright)
- **Głosy początkowe:** AM: 5, AP: 5, PK: 13.
- **Argumentacja PK (13 SP):** Przemysław zwrócił uwagę na złożoność przekierowań między aplikacją (`:5173`) a ekranem logowania Keycloak (`:8180`), izolację danych testowych i konfigurację raportów Allure.
- **Wynik konsensusu:** Po ustaleniu użycia gotowych kont seed z `realm-export.json` i wsparcia ze strony FE w postaci atrybutów `data-testid`, zespół uzgodnił kompromisową wycenę **8 SP**.

---

## 4. Podział Nakładu Pracy i Planowana Pojemność Zespołu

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

- **Łączna wycena projektu:** **162 Story Points** (orientacyjnie ~324 roboczogodziny / ok. 108 h na osobę w semestrze).
- **Współczynnik wydajności (Velocity):** Przyjęto średnią wydajność 3-osobowego zespołu na poziomie **31–34 SP / sprint (2 tygodnie)**.
- **Czas realizacji:** 5 sprintów dwutygodniowych = łączna pojemność ok. 160–170 SP, co spójnie pokrywa zidentyfikowany backlog (`29 + 34 + 31 + 34 + 34 = 162 SP`).
- **Bufor ryzyka:** Funkcjonalność `TSK-19` (eksport iCalendar, priorytet *Could Have*, 3 SP) została wyznaczona jako element opcjonalny stanowiący bufor bezpieczeństwa zakresu w Sprincie 5.

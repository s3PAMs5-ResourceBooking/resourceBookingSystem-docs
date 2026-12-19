---
label: 05. Product Backlog
icon: checklist
order: 50
---

# 05. Product Backlog i Historyjki Użytkownika (User Stories)

> **Wymaganie zaliczeniowe:** D — Stworzenie „backlogu” — zadań do realizacji, na podstawie założeń funkcjonalnych oraz dostarczenie go w formie dokumentu.

---

## 1. Wprowadzenie i Struktura Backlogu

Product Backlog projektu **Resource Booking System** został sformułowany na podstawie wymagań funkcjonalnych (`F01–F17`), niefunkcjonalnych (`NF01–NF07`) oraz wyników sesji Event Stormingu. Backlog zorganizowano hierarchicznie w postaci **10 Epików**, **17 Historyjek Użytkownika (`US-01`–`US-17`)** oraz powiązanych z nimi **26 Zadań Technicznych (`TSK-01`–`TSK-26`)**, które podlegały zespołowej estymacji w [06. Estymacja Zadań](./06_estymacja_zadan.md).

Każda historyjka została opatrzona:
- formatem zwinnego zapisu: *„Jako [rola], chcę [cel], aby [korzyść biznesowa]”*,
- priorytetem według metody **MoSCoW** (*Must have*, *Should have*, *Could have*, *Won't have this time*),
- kryteriami akceptacji (*Acceptance Criteria*) w notacji BDD / Gherkin (**Given — When — Then**),
- jawnym powiązaniem z zadaniami technicznymi (`TSK-XX`).

```mermaid
graph TD
    PB((Product Backlog))
    PB --> E1[EPIC-01: Tożsamość i Bezpieczeństwo Keycloak]
    PB --> E2[EPIC-02: Typy Zasobów i Dynamiczne Cechy JSONB]
    PB --> E3[EPIC-03: Katalog Zasobów i Okna Dostępności]
    PB --> E4[EPIC-04: Silnik Rezerwacji, Kolizje i Anulowanie]
    PB --> E5[EPIC-05: Polityki Biznesowe i Zatwierdzanie]
    PB --> E6[EPIC-06: Wyszukiwarka Wolnych Zasobów]
    PB --> E7[EPIC-07: Rezerwacje Cykliczne RRULE]
    PB --> E8[EPIC-08: Lista Oczekujących i Powiadomienia]
    PB --> E9[EPIC-09: Panel Administratora, Audyt i Statystyki]
    PB --> E10[EPIC-10: Aplikacja React SPA, Kalendarz, iCal i QA]
```

---

## 2. Zestawienie Epików i Priorytetyzacja MoSCoW

| ID Epiku | Nazwa Epiku | Liczba Stories | Zakres US | Sumaryczny Priorytet MoSCoW | Wymagania powiązane | Zadania (TSK) |
| :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| **EPIC-01** | Tożsamość, Uwierzytelnianie i Bezpieczeństwo | 2 | `US-01`–`US-02` | **Must Have** | F01, NF01, NF05 | `TSK-01`–`TSK-04` |
| **EPIC-02** | Typy Zasobów i Dynamiczne Atrybuty (JSONB) | 1 | `US-03` | **Must Have** | F02 | `TSK-05` |
| **EPIC-03** | Zarządzanie Zasobami, Zdjęcia i Dostępność | 1 | `US-04` | **Must Have** | F03 | `TSK-06` |
| **EPIC-04** | Silnik Rezerwacji, Integralność i Anulowanie | 3 | `US-05`–`US-07` | **Must Have** | F05, F06, F07, F10, NF02 | `TSK-07`, `TSK-08`, `TSK-25` |
| **EPIC-05** | Polityki Rezerwacyjne i Ścieżka Akceptacji | 2 | `US-08`–`US-09` | **Must Have** | F08, F09 | `TSK-09`, `TSK-10` |
| **EPIC-06** | Wyszukiwanie Wolnych Zasobów w Czasie | 1 | `US-10` | **Must Have** | F04, NF03 | `TSK-11` |
| **EPIC-07** | Rezerwacje Cykliczne (RFC 5545 RRULE) | 1 | `US-11` | **Should Have** | F11 | `TSK-12`, `TSK-13` |
| **EPIC-08** | Lista Oczekujących (Waitlist) i Powiadomienia | 1 | `US-12` | **Must Have** | F12 | `TSK-14`, `TSK-15` |
| **EPIC-09** | Administracja, Audyt i Analityka Biznesowa | 3 | `US-13`–`US-15` | **Should Have** | F14, F15, F16 | `TSK-16`, `TSK-17`, `TSK-18` |
| **EPIC-10** | Aplikacja React SPA, Kalendarz, iCal i QA | 2 | `US-16`–`US-17` | **Must Have** | F13, F17, NF04, NF06, NF07 | `TSK-19`–`TSK-24`, `TSK-26` |
| **SUMA** | **10 Epików** | **17** | **`US-01`–`US-17`** | — | **F01–F17, NF01–NF07** | **`TSK-01`–`TSK-26` (26 zadań)** |

---

## 3. Szczegółowe Historyjki Użytkownika (User Stories)

---

### EPIC-01: Tożsamość, Uwierzytelnianie i Bezpieczeństwo

#### US-01: Rejestracja i Logowanie przez Keycloak z weryfikacją e-mail
- **Priorytet:** Must Have | **Wymagania:** F01, NF05 | **Zadania:** `TSK-01`, `TSK-02`, `TSK-04`
- **Treść:** Jako gość systemu, chcę zarejestrować się przy użyciu adresu e-mail lub zalogować przez konto Google/GitHub, aby uzyskać bezpieczny dostęp do zasobów organizacji.
- **Kryteria Akceptacji (Gherkin):**
  ```gherkin
  Scenario: Pomyślna rejestracja użytkownika adresem e-mail
    Given Użytkownik znajduje się na ekranie rejestracji Keycloak
    When Wypełnia formularz podając unikalny e-mail, hasło, imię i nazwisko
    Then System wysyła link aktywacyjny na podany e-mail (widoczny w Mailpit)
    And Po kliknięciu linku konto otrzymuje rolę "USER" i użytkownik może się zalogować.

  Scenario: Logowanie za pośrednictwem zewnętrznego dostawcy OAuth (GitHub)
    Given Użytkownik wybiera opcję "Zaloguj przez GitHub"
    When Pomyślnie uwierzytelnia się w serwisie GitHub
    Then Keycloak wydaje token JWT z rolami i grupami
    And Backend zakłada wiersz w tabeli app_user (JIT provisioning).
  ```

#### US-02: Autoryzacja żądań REST API tokenem Bearer JWT
- **Priorytet:** Must Have | **Wymagania:** NF01 | **Zadania:** `TSK-03`
- **Treść:** Jako programista frontendu, chcę przesyłać token JWT w nagłówku `Authorization: Bearer`, aby backend autoryzował uprawnienia użytkownika bez utrzymywania sesji serwerowej.
- **Kryteria Akceptacji (Gherkin):**
  ```gherkin
  Scenario: Żądanie z poprawnym tokenem użytkownika
    Given Zalogowany użytkownik posiada aktywny token JWT z rolą "USER"
    When Wysyła żądanie GET do endpointu /api/me
    Then Backend zwraca kod 200 OK z danymi profilu, rolami i unikalnym keycloakId.

  Scenario: Próba dostępu do endpointu administracyjnego przez zwykłego użytkownika
    Given Użytkownik posiada wyłącznie rolę "USER"
    When Wysyła żądanie GET do /api/admin/audit-logs
    Then Backend odrzuca żądanie zwracając kod 403 Forbidden w standardzie ProblemDetail.
  ```

---

### EPIC-02: Typy Zasobów i Dynamiczne Cechy JSONB

#### US-03: Definiowanie typu zasobu ze schematem cech
- **Priorytet:** Must Have | **Wymagania:** F02 | **Zadania:** `TSK-05`
- **Treść:** Jako administrator, chcę zdefiniować nowy typ zasobu (np. „Sala konferencyjna”, „Samochód”) i określić jego specyficzne atrybuty w schemacie JSON, aby elastycznie rozszerzać ofertę bez zmian w kodzie.
- **Kryteria Akceptacji (Gherkin):**
  ```gherkin
  Scenario: Dodanie typu zasobu z atrybutami dynamicznymi
    Given Administrator jest zalogowany z rolą "ADMIN"
    When Wysyła POST /api/admin/resource-types z kodem "ROOM" i definicją pól (seats: INTEGER, projector: BOOLEAN)
    Then Nowy typ zasobu zostaje utrwalony w tabeli resource_type
    And Odpowiedź zawiera kod 201 Created z wygenerowanym identyfikatorem typu.
  ```

---

### EPIC-03: Zarządzanie Zasobami, Zdjęcia i Dostępność

#### US-04: Tworzenie i edycja jednostki zasobu z walidacją cech
- **Priorytet:** Must Have | **Wymagania:** F03 | **Zadania:** `TSK-06`
- **Treść:** Jako administrator, chcę dodać konkretny zasób (np. „Sala A-244”), przypisać mu lokalizację, galerię zdjęć, okna godzinowe i wartości atrybutów, aby udostępnić go do rezerwacji.
- **Kryteria Akceptacji (Gherkin):**
  ```gherkin
  Scenario: Pomyślne dodanie zasobu z poprawnymi atrybutami
    Given Istnieje typ zasobu "ROOM" wymagający atrybutu "seats" jako liczby całkowitej
    When Administrator wysyła POST /api/admin/resources z atrybutami {"seats": 30, "projector": true}
    Then Zasób zostaje utworzony z kodem 201 Created.

  Scenario: Błąd walidacji niepoprawnego typu atrybutu
    Given Istnieje typ zasobu "ROOM"
    When Administrator wysyła POST /api/admin/resources z wartością pola seats jako ciąg tekstowy "dużo"
    Then Serwis rzuca błąd walidacji i zwraca kod 422 Unprocessable Entity z kodem INVALID_ATTRIBUTE_VALUE.
  ```

---

### EPIC-04: Silnik Rezerwacji, Integralność i Anulowanie

#### US-05: Rezerwacja pojedynczego terminu bez kolizji
- **Priorytet:** Must Have | **Wymagania:** F05, F06 | **Zadania:** `TSK-07`, `TSK-08`
- **Treść:** Jako użytkownik, chcę zarezerwować wybrany zasób na określony przedział czasu, mając pewność, że system uniemożliwi rezerwację w przypadku zajętości.
- **Kryteria Akceptacji (Gherkin):**
  ```gherkin
  Scenario: Rezerwacja wolnego terminu
    Given Zasób jest wolny w godzinach 10:00 - 12:00
    When Użytkownik wysyła POST /api/reservations na ten przedział
    Then Rezerwacja zostaje zapisana ze statusem "APPROVED" i kodem HTTP 201 Created.

  Scenario: Blokada nakładających się rezerwacji w bazie danych
    Given Istnieje już zatwierdzona rezerwacja na zasób w godzinach 10:00 - 12:00
    When Inny użytkownik próbuje zarezerwować ten sam zasób w godzinach 11:00 - 13:00
    Then Baza danych aktywuje więzy exclusion_violation
    And Serwis zwraca odpowiedź 409 Conflict z kodem RESERVATION_CONFLICT.
  ```

#### US-06: Obsługa współbieżności przy 20 równoległych żądaniach
- **Priorytet:** Must Have | **Wymagania:** F07, NF02 | **Zadania:** `TSK-08`, `TSK-25`
- **Treść:** Jako architekt systemu, chcę zagwarantować, że przy 20 równoległych żądaniach rezerwacji na ten sam slot, dokładnie jedna transakcja zakończy się sukcesem, a 19 zostanie bezpiecznie odrzuconych.
- **Kryteria Akceptacji (Gherkin):**
  ```gherkin
  Scenario: Test współbieżnego wyścigu rezerwacji
    Given 20 równoległych wątków wysyła jednocześnie POST /api/reservations na identyczny slot
    When Wszystkie transakcje zostaną przetworzone przez bazę PostgreSQL
    Then Dokładnie 1 żądanie otrzymuje kod 201 Created
    And Pozostałe 19 żądań otrzymuje kod 409 Conflict
    And W tabeli reservation znajduje się dokładnie 1 wiersz dla tego terminu.
  ```

#### US-07: Anulowanie rezerwacji i natychmiastowe zwolnienie terminu
- **Priorytet:** Must Have | **Wymagania:** F10 | **Zadania:** `TSK-07`
- **Treść:** Jako użytkownik lub administrator, chcę anulować nadchodzącą rezerwację, aby zwolnić zasób dla innych osób i uruchomić powiadomienie dla listy oczekujących.
- **Kryteria Akceptacji (Gherkin):**
  ```gherkin
  Scenario: Anulowanie własnej rezerwacji przed jej rozpoczęciem
    Given Użytkownik posiada zatwierdzoną rezerwację rozpoczynającą się za 2 godziny
    When Wysyła żądanie DELETE /api/reservations/{id}
    Then Status rezerwacji zmienia się na "CANCELLED" i zapisywana jest data cancelled_at
    And System emituje zdarzenie SlotReleasedEvent, a termin staje się natychmiast dostępny.

  Scenario: Próba anulowania cudzej rezerwacji przez zwykłego użytkownika
    Given Użytkownik B nie jest właścicielem rezerwacji i nie ma roli ADMIN
    When Wysyła żądanie DELETE /api/reservations/{id}
    Then Backend zwraca kod 403 Forbidden.
  ```

---

### EPIC-05: Polityki Rezerwacyjne i Ścieżka Akceptacji

#### US-08: Egzekwowanie polityk i ograniczeń rezerwacji (Strategy Pattern)
- **Priorytet:** Must Have | **Wymagania:** F09 | **Zadania:** `TSK-09`
- **Treść:** Jako administrator, chcę konfigurować reguły rezerwacji per zasób (maksymalny czas, minimalne wyprzedzenie, okna godzinowe, dozwolone grupy), aby zapobiegać nadużyciom i naruszeniom regulaminu.
- **Kryteria Akceptacji (Gherkin):**
  ```gherkin
  Scenario: Próba rezerwacji przekraczającej maksymalny dozwolony czas
    Given Zasób posiada ograniczenie max_duration_min = 120
    When Użytkownik próbuje zarezerwować zasób na 3 godziny
    Then ReservationPolicyValidator odrzuca wniosek z kodem 422 Unprocessable Entity i kodem MAX_DURATION_EXCEEDED.

  Scenario: Próba rezerwacji zasobu przez użytkownika spoza uprawnionej grupy
    Given Zasób jest ograniczony do grupy "/kadra"
    When Użytkownik należący wyłącznie do grupy "/studenci" wysyła POST /api/reservations
    Then System zwraca 422 Unprocessable Entity z kodem ACCESS_DENIED_GROUP.
  ```

#### US-09: Zatwierdzanie i odrzucanie rezerwacji przez Administratora
- **Priorytet:** Must Have | **Wymagania:** F08 | **Zadania:** `TSK-10`
- **Treść:** Jako administrator, chcę weryfikować wnioski rezerwacji zasobów wymagających akceptacji, aby kontrolować dostęp do newralgicznych urządzeń.
- **Kryteria Akceptacji (Gherkin):**
  ```gherkin
  Scenario: Zatwierdzenie wniosku w stanie PENDING
    Given Istnieje rezerwacja zasobu o statusie "PENDING"
    When Administrator wysyła POST /api/admin/reservations/{id}/approve
    Then Status rezerwacji zmienia się na "APPROVED"
    And Użytkownik otrzymuje powiadomienie e-mail i powiadomienie in-app.

  Scenario: Odrzucenie wniosku z podaniem przyczyny
    Given Istnieje rezerwacja zasobu o statusie "PENDING"
    When Administrator wysyła POST /api/admin/reservations/{id}/reject z uzasadnieniem "Awaria sprzętu"
    Then Status rezerwacji zmienia się na "REJECTED"
    And Slot zostaje natychmiast zwolniony.
  ```

---

### EPIC-06: Wyszukiwarka Wolnych Zasobów w Czasie

#### US-10: Wyszukiwanie wolnych zasobów z filtrami atrybutów
- **Priorytet:** Must Have | **Wymagania:** F04, NF03 | **Zadania:** `TSK-11`
- **Treść:** Jako użytkownik, chcę wyszukać wszystkie wolne sale na jutro między 12:00 a 14:00 posiadające rzutnik i min. 20 miejsc siedzących.
- **Kryteria Akceptacji (Gherkin):**
  ```gherkin
  Scenario: Wyszukiwanie z parametrami przedziału i atrybutów JSONB
    Given W systemie istnieją 3 sale, z których jedna jest zajęta, a druga ma tylko 10 miejsc
    When Użytkownik wywołuje GET /api/resources/available?from=...&to=...&attr.seats.gte=20&attr.projector=true
    Then Otrzymuje listę zawierającą dokładnie jedną salę spełniającą wszystkie kryteria.
  ```

---

### EPIC-07: Rezerwacje Cykliczne (RFC 5545 RRULE)

#### US-11: Tworzenie serii rezerwacji z podglądem konfliktów
- **Priorytet:** Should Have | **Wymagania:** F11 | **Zadania:** `TSK-12`, `TSK-13`
- **Treść:** Jako wykładowca, chcę zarezerwować salę laboratoryjną w każdy poniedziałek przez 15 tygodni z uprzednim podglądem ewentualnych kolizji.
- **Kryteria Akceptacji (Gherkin):**
  ```gherkin
  Scenario: Podgląd serii przed zatwierdzeniem
    Given Użytkownik przesyła regułę RRULE "FREQ=WEEKLY;BYDAY=MO;COUNT=15"
    When Wywołuje POST /api/reservations/series/preview
    Then Otrzymuje wykaz 15 dat z oznaczeniem stanu: AVAILABLE lub CONFLICT.

  Scenario: Transakcyjny zapis całej serii "wszystko albo nic"
    Given Użytkownik zatwierdza utworzenie serii (skipConflicts = false)
    When Jedno z 15 wystąpień koliduje z inną zatwierdzoną rezerwacją
    Then Cała transakcja zostaje wycofana i żaden slot nie zostaje zablokowany.
  ```

---

### EPIC-08: Lista Oczekujących (Waitlist) i Powiadomienia

#### US-12: Zapis na listę oczekujących i automatyczne powiadomienie
- **Priorytet:** Must Have | **Wymagania:** F12 | **Zadania:** `TSK-14`, `TSK-15`
- **Treść:** Jako użytkownik, chcę zapisać się na listę oczekujących na zajęty termin, aby otrzymać powiadomienie i pierwszeństwo rezerwacji, jeśli pierwotny rezerwujący zrezygnuje.
- **Kryteria Akceptacji (Gherkin):**
  ```gherkin
  Scenario: Zwolnienie slotu i powiadomienie oczekującego
    Given Użytkownik A posiada status "WAITING" na dany slot
    When Pierwotny rezerwujący wysyła DELETE /api/reservations/{id}
    Then System zmienia status wpisu użytkownika A na "NOTIFIED"
    And Wysyła e-mail (Thymeleaf + Mailpit) i powiadomienie in-app informujące o prawie pierwszeństwa przez 30 minut.

  Scenario: Wygaszenie rezerwacji wyłączności po 30 minutach
    Given Użytkownik otrzymał status NOTIFIED, lecz nie zarezerwował terminu w ciągu 30 minut
    When Scheduler uruchamia zadanie czyszczące
    Then Status wpisu zmienia się na EXPIRED i powiadamiana jest kolejna osoba z listy.
  ```

---

### EPIC-09: Administracja, Audyt i Analityka Biznesowa

#### US-13: Zarządzanie kontami, rolami i grupami użytkowników
- **Priorytet:** Should Have | **Wymagania:** F15 | **Zadania:** `TSK-16`
- **Treść:** Jako administrator, chcę przeglądać użytkowników, blokować konta oraz nadawać role i przynależność do grup z poziomu panelu aplikacji, bez konieczności każdorazowego logowania się do konsoli Keycloak.
- **Kryteria Akceptacji (Gherkin):**
  ```gherkin
  Scenario: Natychmiastowa blokada użytkownika
    Given Administrator wyszukuje użytkownika przez GET /api/admin/users
    When Wysyła PATCH /api/admin/users/{id} z flagą blocked=true
    Then Backend aktualizuje konto w Keycloak (enabled=false) oraz zapisuje lokalną flagę blocked=true
    And Kolejne żądania tego użytkownika z dotychczasowym tokenem JWT są natychmiast odrzucane kodem 403 Forbidden.
  ```

#### US-14: Panel wskaźników utylizacji i heatmapa obłożenia
- **Priorytet:** Should Have | **Wymagania:** F14 | **Zadania:** `TSK-17`
- **Treść:** Jako administrator, chcę analizować procentowe obłożenie zasobów oraz najpopularniejsze godziny rezerwacji, aby optymalizować wykorzystanie infrastruktury.
- **Kryteria Akceptacji (Gherkin):**
  ```gherkin
  Scenario: Generowanie heatmapy popularności godzin
    Given W bazie zarejestrowano zatwierdzone rezerwacje z analizowanego okresu
    When Administrator wywołuje GET /api/admin/stats/heatmap?from=...&to=...
    Then Serwis zwraca macierz agregacji: dzień tygodnia (1-7) x godzina (0-23) z liczbą rezerwacji.
  ```

#### US-15: Centralny dziennik audytu operacji i zdarzeń logowania
- **Priorytet:** Should Have | **Wymagania:** F16 | **Zadania:** `TSK-18`
- **Treść:** Jako administrator, chcę przeglądać rejestr wszystkich kluczowych akcji biznesowych i zdarzeń logowania, aby zapewnić rozliczalność i bezpieczeństwo systemu.
- **Kryteria Akceptacji (Gherkin):**
  ```gherkin
  Scenario: Rejestracja zdarzenia biznesowego przez aspekt @Audited
    Given Użytkownik tworzy lub anuluje rezerwację
    When Transakcja zakończy się powodzeniem
    Then Aspekt Spring AOP zapisuje rekord w tabeli audit_log z identyfikatorem aktora, typem akcji i szczegółami JSONB
    And Wpis jest widoczny pod GET /api/admin/audit-logs.
  ```

---

### EPIC-10: Aplikacja React SPA, Kalendarz, iCal i QA

#### US-16: Interfejs React SPA z wyszukiwarką, kalendarzem FullCalendar i panelem admina
- **Priorytet:** Must Have | **Wymagania:** F13, NF07 | **Zadania:** `TSK-20`, `TSK-21`, `TSK-22`, `TSK-23`
- **Treść:** Jako użytkownik i administrator, chcę korzystać z responsywnej aplikacji webowej z interaktywnym kalendarzem, filtrami zasobów i panelem administracyjnym, aby wygodnie zarządzać rezerwacjami z poziomu przeglądarki.
- **Kryteria Akceptacji (Gherkin):**
  ```gherkin
  Scenario: Wyświetlanie rezerwacji w FullCalendar
    Given Użytkownik posiada 3 zatwierdzone rezerwacje w bieżącym tygodniu
    When Otwiera widok "Mój Kalendarz" po zalogowaniu przez OIDC PKCE
    Then Komponent FullCalendar renderuje 3 kafelki w odpowiednich blokach czasowych.

  Scenario: Filtrowanie zasobów w interfejsie wyszukiwarki
    Given Użytkownik wprowadza przedział czasowy i filtruje po atrybutach dynamicznych typu zasobu
    When Zatwierdza formularz wyszukiwania
    Then Interfejs wyświetla wyłącznie dostępne zasoby z możliwością natychmiastowej rezerwacji.
  ```

#### US-17: Eksport iCalendar (.ics), testy automatyczne E2E i dokumentacja OpenAPI
- **Priorytet:** Could Have (iCal) / Must Have (QA & OpenAPI) | **Wymagania:** F17, NF04, NF06 | **Zadania:** `TSK-19`, `TSK-24`, `TSK-26`
- **Treść:** Jako użytkownik, chcę subskrybować moje rezerwacje w zewnętrznym kalendarzu (Google/Apple/Outlook), a jako zespół chcemy mieć automatyczne testy E2E i dokumentację Swagger UI gwarantujące wysoką jakość wydania.
- **Kryteria Akceptacji (Gherkin):**
  ```gherkin
  Scenario: Pobranie pliku eksportu iCalendar
    Given Zalogowany użytkownik posiada aktywne rezerwacje
    When Wywołuje link /api/reservations/me/export.ics lub publiczny feed /api/calendar/{icalToken}.ics
    Then Serwer zwraca poprawny plik VCALENDAR zgodny ze standardem RFC 5545.

  Scenario: Przejście pełnego scenariusza E2E w Playwright
    Given Uruchomiono kompletne środowisko Docker Compose wraz z danymi seed
    When Uruchomiony zostaje pakiet testów Playwright
    Then Scenariusze logowania Keycloak, wyszukiwania i rezerwacji kończą się statusem PASS i generują raport Allure.
  ```

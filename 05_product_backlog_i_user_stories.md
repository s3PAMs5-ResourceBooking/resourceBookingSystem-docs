# 05. Product Backlog i Historyjki Użytkownika (User Stories)

> **Wymaganie zaliczeniowe:** D — Stworzenie „backlogu” — zadań do realizacji, na podstawie założeń funkcjonalnych oraz dostarczenie go w formie dokumentu.

---

## 1. Wprowadzenie i Struktura Backlogu

Product Backlog projektu **Resource Booking System** został sformułowany na podstawie wymagań funkcjonalnych (F01–F17), niefunkcjonalnych oraz wyników sesji Event Stormingu. Backlog zorganizowano hierarchicznie w postaci **Epików (Epic)** dzielących się na precyzyjne **Historyjki Użytkownika (User Stories)**.

Każda historyjka została opatrzona:
- formatem zwinnego zapisu: *„Jako [rola], chcę [cel], aby [korzyść biznesowa]”*,
- priorytetem według metody **MoSCoW** (*Must have*, *Should have*, *Could have*, *Won't have this time*),
- kryteriami akceptacji (*Acceptance Criteria*) sformułowanymi w rygorystycznym formacie BDD / Gherkin (**Given — When — Then**).

```mermaid
graph TD
    PB((Product Backlog))
    PB --> E1[EPIC-01: Tożsamość i Bezpieczeństwo Keycloak]
    PB --> E2[EPIC-02: Typy Zasobów i Dynamiczne Cechy JSONB]
    PB --> E3[EPIC-03: Katalog Zasobów i Okna Dostępności]
    PB --> E4[EPIC-04: Silnik Rezerwacji i Gwarancja Braku Kolizji]
    PB --> E5[EPIC-05: Polityki Biznesowe i Zatwierdzanie]
    PB --> E6[EPIC-06: Wyszukiwarka Wolnych Zasobów]
    PB --> E7[EPIC-07: Rezerwacje Cykliczne RRULE]
    PB --> E8[EPIC-08: Lista Oczekujących i Powiadomienia]
    PB --> E9[EPIC-09: Panel Administratora, Audyt i Statystyki]
    PB --> E10[EPIC-10: Interfejs Użytkownika React SPA i Kalendarz]
```

---

## 2. Zestawienie Epików i Priorytetyzacja MoSCoW

| ID Epiku | Nazwa Epiku | Liczba Stories | Sumaryczny Priorytet MoSCoW | Wymagania powiązane |
| :---: | :--- | :---: | :---: | :---: |
| **EPIC-01** | Tożsamość, Uwierzytelnianie i Bezpieczeństwo | 3 | **Must Have** | F01, NF01 |
| **EPIC-02** | Typy Zasobów i Dynamiczne Atrybuty (JSONB) | 2 | **Must Have** | F02 |
| **EPIC-03** | Zarządzanie Zasobami, Zdjęcia i Dostępność | 3 | **Must Have** | F03 |
| **EPIC-04** | Silnik Rezerwacji i Integralność (Exclusion) | 3 | **Must Have** | F05, F06, F07, NF02 |
| **EPIC-05** | Polityki Rezerwacyjne i Ścieżka Akceptacji | 3 | **Must Have** | F08, F09 |
| **EPIC-06** | Wyszukiwanie Wolnych Zasobów w Czasie | 2 | **Must Have** | F04, NF03 |
| **EPIC-07** | Rezerwacje Cykliczne (RFC 5545 RRULE) | 2 | **Should Have** | F11 |
| **EPIC-08** | Lista Oczekujących (Waitlist) i Powiadomienia | 3 | **Must Have** | F12 |
| **EPIC-09** | Administracja, Audyt i Analityka Biznesowa | 4 | **Should Have** | F14, F15, F16 |
| **EPIC-10** | Aplikacja Kliencka React SPA i Kalendarz | 4 | **Must Have** | F13, F17, NF07 |

---

## 3. Szczegółowe Historyjki Użytkownika (User Stories)

---

### EPIC-01: Tożsamość, Uwierzytelnianie i Bezpieczeństwo

#### US-01: Rejestracja i Logowanie przez Keycloak z weryfikacją e-mail
- **Priorytet:** Must Have | **ID Wymagania:** F01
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
- **Priorytet:** Must Have | **ID Wymagania:** NF01
- **Treść:** Jako programista frontendu, chcę przesyłać token JWT w nagłówku `Authorization: Bearer`, aby backend autoryzował uprawnienia użytkownika bez utrzymywania sesji serwerowej.
- **Kryteria Akceptacji:**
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
- **Priorytet:** Must Have | **ID Wymagania:** F02
- **Treść:** Jako administrator, chcę zdefiniować nowy typ zasobu (np. „Sala konferencyjna”, „Samochód”) i określić jego specyficzne atrybuty w schemacie JSON, aby elastycznie rozszerzać ofertę bez zmian w kodzie.
- **Kryteria Akceptacji:**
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
- **Priorytet:** Must Have | **ID Wymagania:** F03
- **Treść:** Jako administrator, chcę dodać konkretny zasób (np. „Sala A-244”), przypisać mu lokalizację, okna godzinowe i wartości atrybutów, aby udostępnić go do rezerwacji.
- **Kryteria Akceptacji:**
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

### EPIC-04: Silnik Rezerwacji i Gwarancja Braku Kolizji

#### US-05: Rezerwacja pojedynczego terminu bez kolizji
- **Priorytet:** Must Have | **ID Wymagania:** F05, F06
- **Treść:** Jako użytkownik, chcę zarezerwować wybrany zasób na określony przedział czasu, mając pewność, że system uniemożliwi rezerwację w przypadku zajętości.
- **Kryteria Akceptacji:**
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
- **Priorytet:** Must Have | **ID Wymagania:** F07, NF02
- **Treść:** Jako architekt systemu, chcę zagwarantować, że przy 20 równoległych żądaniach rezerwacji na ten sam slot, dokładnie jedna transakcja zakończy się sukcesem, a 19 zostanie bezpiecznie odrzuconych.
- **Kryteria Akceptacji:**
  ```gherkin
  Scenario: Test współbieżnego wyścigu rezerwacji
    Given 20 równoległych wątków wysyła jednocześnie POST /api/reservations na identyczny slot
    When Wszystkie transakcje zostaną przetworzone przez bazę PostgreSQL
    Then Dokładnie 1 żądanie otrzymuje kod 201 Created
    And Pozostałe 19 żądań otrzymuje kod 409 Conflict
    And W tabeli reservation znajduje się dokładnie 1 wiersz dla tego terminu.
  ```

---

### EPIC-05: Polityki Rezerwacyjne i Ścieżka Akceptacji

#### US-07: Zatwierdzanie i odrzucanie rezerwacji przez Administratora
- **Priorytet:** Must Have | **ID Wymagania:** F08
- **Treść:** Jako administrator, chcę weryfikować wnioski rezerwacji zasobów wymagających akceptacji, aby kontrolować dostęp do newralgicznych urządzeń.
- **Kryteria Akceptacji:**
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

#### US-08: Wyszukiwanie wolnych zasobów z filtrami atrybutów
- **Priorytet:** Must Have | **ID Wymagania:** F04
- **Treść:** Jako użytkownik, chcę wyszukać wszystkie wolne sale na jutro między 12:00 a 14:00 posiadające rzutnik i min. 20 miejsc siedzących.
- **Kryteria Akceptacji:**
  ```gherkin
  Scenario: Wyszukiwanie z parametrami przedziału i atrybutów JSONB
    Given W systemie istnieją 3 sale, z których jedna jest zajęta, a druga ma tylko 10 miejsc
    When Użytkownik wywołuje GET /api/resources/available?from=...&to=...&attr.seats.gte=20&attr.projector=true
    Then Otrzymuje listę zawierającą dokładnie jedną salę spełniającą wszystkie kryteria.
  ```

---

### EPIC-07: Rezerwacje Cykliczne (RFC 5545 RRULE)

#### US-09: Tworzenie serii rezerwacji z podglądem konfliktów
- **Priorytet:** Should Have | **ID Wymagania:** F11
- **Treść:** Jako wykładowca, chcę zarezerwować salę laboratoryjną w każdy poniedziałek przez 15 tygodni z uprzednim podglądem ewentualnych kolizji.
- **Kryteria Akceptacji:**
  ```gherkin
  Scenario: Podgląd serii przed zatwierdzeniem
    Given Użytkownik przesyła regułę RRULE "FREQ=WEEKLY;BYDAY=MO;COUNT=15"
    When Wywołuje POST /api/reservations/series/preview
    Then Otrzymuje wykaz 15 dat z oznaczeniem stanu: AVAILABLE lub CONFLICT.

  Scenario: Transakcyjny zapis całej serii "wszystko albo nic"
    Given Użytkownik zatwierdza utworzenie serii
    When Jedno z 15 wystąpień koliduje z inną zatwierdzoną rezerwacją
    Then Cała transakcja zostaje wycofana i żaden slot nie zostaje zablokowany.
  ```

---

### EPIC-08: Lista Oczekujących (Waitlist) i Powiadomienia

#### US-10: Zapis na listę oczekujących i automatyczne powiadomienie
- **Priorytet:** Must Have | **ID Wymagania:** F12
- **Treść:** Jako użytkownik, chcę zapisać się na listę oczekujących na zajęty termin, aby otrzymać powiadomienie i pierwszeństwo rezerwacji, jeśli pierwotny rezerwujący zrezygnuje.
- **Kryteria Akceptacji:**
  ```gherkin
  Scenario: Zwolnienie slotu i powiadomienie oczekującego
    Given Użytkownik A posiada status "WAITING" na dany slot
    When Pierwotny rezerwujący wysyła DELETE /api/reservations/{id}
    Then System zmienia status wpisu użytkownika A na "NOTIFIED"
    And Wysyła e-mail informujący o prawie pierwszeństwa przez 30 minut.

  Scenario: Wygaszenie rezerwacji wyłączności po 30 minutach
    Given Użytkownik otrzymał status NOTIFIED, lecz nie zarezerwował terminu w ciągu 30 minut
    When Scheduler uruchamia zadanie czyszczące
    Then Status wpisu zmienia się na EXPIRED i powiadamiana jest kolejna osoba z listy.
  ```

---

### EPIC-09: Administracja, Audyt i Statystyki

#### US-11: Panel wskaźników utylizacji i heatmapa obłożenia
- **Priorytet:** Should Have | **ID Wymagania:** F14, F16
- **Treść:** Jako administrator, chcę analizować procentowe obłożenie zasobów oraz najpopularniejsze godziny rezerwacji, aby optymalizować wykorzystanie infrastruktury.
- **Kryteria Akceptacji:**
  ```gherkin
  Scenario: Generowanie heatmapy popularności godzin
    Given W bazie zarejestrowano setki rezerwacji z minionego miesiąca
    When Administrator wywołuje GET /api/admin/stats/heatmap?from=...&to=...
    Then Serwis zwraca macierz agregacji: dzień tygodnia (1-7) x godzina (0-23) z liczbą rezerwacji.
  ```

---

### EPIC-10: Aplikacja Kliencka React SPA i Kalendarz

#### US-12: Wizualizacja rezerwacji na interaktywnej siatce FullCalendar
- **Priorytet:** Must Have | **ID Wymagania:** F13, F17
- **Treść:** Jako użytkownik, chcę przeglądać moje rezerwacje w widoku kalendarza (miesiąc/tydzień/dzień) oraz subskrybować je w zewnętrznym kalendarzu Google/Apple poprzez iCal.
- **Kryteria Akceptacji:**
  ```gherkin
  Scenario: Wyświetlanie rezerwacji w FullCalendar
    Given Użytkownik posiada 3 zatwierdzone rezerwacje w bieżącym tygodniu
    When Otwiera widok "Mój Kalendarz"
    Then Komponent FullCalendar renderuje 3 kafelki w odpowiednich blokach czasowych.

  Scenario: Pobranie pliku eksportu iCalendar
    When Użytkownik wywołuje link /api/reservations/me/export.ics
    Then Przeglądarka pobiera plik VCALENDAR zgodny ze standardem RFC 5545.
  ```

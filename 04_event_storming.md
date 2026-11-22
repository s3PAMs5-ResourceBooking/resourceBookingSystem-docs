# 04. Dokumentacja Sesji Event Storming

> **Wymaganie zaliczeniowe:** C — Przeprowadzenie sesji event stormingu (z wykorzystaniem narzędzi Mural/Miro) oraz jej formalne udokumentowanie w postaci modelu procesów biznesowych i przepływu zdarzeń domenowych.

---

## 1. Metryka i Cel Sesji Warsztatowej

- **Data przeprowadzenia warsztatu:** 19 października 2026 r.
- **Narzędzie:** Tablica wirtualna Miro (`https://miro.com/`)
- **Moderator sesji (Facilitator):** Przemysław Kotwica (PM / Analityk)
- **Uczestnicy (Eksperci domenowi i techniczni):**
  - Artur Malinowski (Architekt / Lead Backend)
  - Agnieszka Piotrowska (Frontend / UI Designer)
  - Przemysław Kotwica (Scrum Master / QA Lead)
- **Cel sesji:**
  1. Zidentyfikowanie wszystkich kluczowych zdarzeń zachodzących w cyklu życia systemu rezerwacji współdzielonych zasobów.
  2. Odkrycie i formalizacja reguł biznesowych, ograniczeń i polityk walidacji.
  3. Zdefiniowanie granic agregatów domenowych w architekturze *Domain-Driven Design (DDD)*.
  4. Zlokalizowanie tzw. punktów zapalnych (*Hot Spots*) — ryzyk technicznych i pytań architektonicznych wymagających decyzji ADR.

---

## 2. Legenda i Konwencja Notacyjna (Sticky Notes)

W trakcie sesji przyjęto oficjalny standard notacji Event Storming:

| Kolor / Kształt | Element Notacji | Opis i Przykłady w Domenie Projektu |
| :---: | :--- | :--- |
| **Pomarańczowy** | **Domain Event (Zdarzenie)** | Fakt, który zaistniał w przeszłości w domenie biznesowej (czas przeszły dokonany). *Przykłady:* `RezerwacjaZłożona`, `SlotZwolniony`, `TerminWygasł`. |
| **Niebieski** | **Command (Komenda)** | Intencja wykonania operacji przez aktora lub system (tryb rozkazujący). *Przykłady:* `ZarezerwujZasób`, `AnulujRezerwację`, `ZatwierdźWniosek`. |
| **Żółty (mały)** | **Aktor / Rola** | Osoba lub system inicjujący komendę. *Przykłady:* `Gość`, `Użytkownik (USER)`, `Administrator (ADMIN)`, `Scheduler (Cron)`. |
| **Żółty (duży)** | **Aggregate (Agregat)** | Granica transakcyjności i spójności danych. *Przykłady:* `Rezerwacja`, `Zasób`, `WpisListyOczekujących`, `KontoUżytkownika`. |
| **Liliowy** | **Policy / Rule (Polityka)** | Reguła biznesowa w postaci: „Gdy zaistnieje zdarzenie X, wykonaj komendę Y”. *Przykłady:* `Gdy slot zwolniony, powiadom pierwszego z kolejki`. |
| **Zielony** | **Read Model (Model Odczytowy)** | Widok danych lub projekcja prezentowana użytkownikowi. *Przykłady:* `SiatkaKalendarza`, `ListaWolnychZasobów`, `SzczegółyRezerwacji`. |
| **Czerwony** | **Hot Spot (Ryzyko / Zagrożenie)** | Nierozstrzygnięta kwestia techniczna, punkt zapalny lub wąskie gardło. *Przykłady:* `Wyścig współbieżności`, `Zmiana czasu letni/zimowy`. |

---

## 3. Oś Czasu Zdarzeń Domenowych (Faza Big Picture)

W początkowej fazie warsztatu zmapowano chronologiczny ciąg zdarzeń zachodzących w systemie:

```mermaid
flowchart LR
    E1([UżytkownikZarejestrowany]) --> E2([TypZasobuZdefiniowany])
    E2 --> E3([ZasóbUtworzony])
    E3 --> E4([WolneTerminyWyszukane])
    E4 --> E5([RezerwacjaZażądana])
    E5 --> E6{Czy wymaga zgody?}
    E6 -- Tak --> E7([RezerwacjaZłożonaJakoPending])
    E7 --> E8([WniosekZatwierdzony])
    E7 --> E9([WniosekOdrzucony])
    E6 -- Nie --> E10([RezerwacjaAutomatyczniePotwierdzona])
    E8 --> E11([TerminZablokowanyWBazie])
    E10 --> E11
    E11 --> E12([RezerwacjaZrealizowana])
    E11 --> E13([RezerwacjaAnulowana])
    E13 --> E14([SlotZwolniony])
    E14 --> E15([OczekującyPowiadomiony])
    E15 --> E16([WpisKolejkiZrealizowanyLubWygasły])
```

---

## 4. Szczegółowe Modelowanie Procesów Domenowych

### 4.1. Proces Rezerwacji Zasobu i Obsługa Kolizji Współbieżnych

```mermaid
sequenceDiagram
    autonumber
    actor User as Użytkownik
    participant FE as Frontend (React)
    participant Ctrl as ReservationController
    participant Policy as ReservationPolicyValidator
    participant Repo as ReservationRepository (PostgreSQL)
    participant Event as ApplicationEventPublisher

    User->>FE: Wypełnia formularz rezerwacji (resourceId, start, end)
    FE->>Ctrl: POST /api/reservations + Bearer JWT
    Ctrl->>Policy: Walidacja reguł (wyprzedzenie, max czas, okna, grupy)
    alt Naruszenie polityki biznesowej
        Policy-->>FE: 422 Unprocessable Entity (kod błędu reguły)
        FE-->>User: Wyświetla czytelny komunikat błędu
    else Reguły spełnione
        Ctrl->>Repo: Wstępne sprawdzenie dostępności (SELECT)
        alt Termin zajęty
            Ctrl-->>FE: 409 Conflict ("Termin zajęty, zapisz się na listę")
            FE-->>User: Sugestia zapisu na Waitlist
        else Termin wolny
            Ctrl->>Repo: INSERT INTO reservation (...)
            alt Kolizja współbieżna (Exclusion Constraint 23P01)
                Repo-->>Ctrl: Postgres ExclusionViolationException
                Ctrl-->>FE: 409 Conflict (RESERVATION_CONFLICT)
                FE-->>User: Informacja o wyprzedzeniu przez innego użytkownika
            else Zapis udany
                Repo-->>Ctrl: Sukces (encja utrwalona)
                Ctrl->>Event: publishEvent(ReservationCreatedEvent)
                Ctrl-->>FE: 201 Created (id, status: APPROVED / PENDING)
                FE-->>User: Potwierdzenie rezerwacji / oczekiwania na akceptację
            end
        end
    end
```

### 4.2. Proces Anulowania Rezerwacji i Automatycznej Kolejki Oczekujących (Waitlist)

```mermaid
flowchart TD
    subgraph "1. Wyzwolenie Akcji"
        A[Użytkownik lub Admin] -->|DELETE /api/reservations/{id}| B(Komenda: AnulujRezerwację)
        B --> C{Sprawdzenie uprawnień}
        C -- Sukces --> D[Zmiana statusu rezerwacji na CANCELLED]
    end

    subgraph "2. Emisja Zdarzenia Domenowego"
        D --> E[Publikacja: SlotReleasedEvent]
        E -->|Po commicie transakcji AFTER_COMMIT| F(Listener: WaitlistProcessor)
    end

    subgraph "3. Wybór Pierwszego Oczekującego (Brak Deadlocków)"
        F --> G[SELECT ... FROM waitlist_entry<br/>WHERE resource_id = :id AND status = 'WAITING'<br/>ORDER BY created_at ASC<br/><b>FOR UPDATE SKIP LOCKED</b> LIMIT 1]
    end

    subgraph "4. Powiadomienie i Okno Wyłączności"
        G --> H{Czy znaleziono oczekującego?}
        H -- Tak --> I[Zmiana statusu wpisu na NOTIFIED]
        I --> J[Wysłanie wiadomości e-mail via Mailpit / SMTP]
        I --> K[Utworzenie powiadomienia wewnętrznego notification]
        I --> L[Uruchomienie zegara wyłączności: 30 minut na rezerwację]
        H -- Nie --> M[Slot pozostaje całkowicie wolny dla wszystkich]
    end

    subgraph "5. Obsługa Wygaszenia przez Scheduler"
        L -.->|Brak rezerwacji po 30 min| N[Cron: WaitlistCleanupJob]
        N --> O[Zmiana statusu na EXPIRED]
        O --> F
    end
```

### 4.3. Proces Obsługi Rezerwacji Cyklicznych (Series & Preview)

Rezerwacje cykliczne realizowane są w trybie bezpiecznym, aby zapobiec częściowemu zarezerwowaniu terminów:
1. **Krok 1 (Preview):** Użytkownik przesyła regułę RRULE (np. `FREQ=WEEKLY;BYDAY=MO;COUNT=10`). Endpoint `POST /api/reservations/series/preview` oblicza wszystkie daty wystąpień i porównuje je z istniejącymi rezerwacjami. Zwraca listę terminów z oznaczeniem `AVAILABLE` lub `CONFLICT`.
2. **Krok 2 (Atomic Creation):** Użytkownik wywołuje `POST /api/reservations/series`. Cała seria generowana jest w ramach **jednej transakcji bazodanowej**. Jeśli chociażby jedno wystąpienie koliduje z inną rezerwacją, cała transakcja ulega wycofaniu (rollback), gwarantując spójność zasady „wszystko albo nic”.

---

## 5. Zidentyfikowane Punkty Zapalne (Hot Spots) i Rozwiązania

W trakcie sesji zidentyfikowano 5 kluczowych problemów architektonicznych:

| ID | Zgłoszone Ryzyko / Hot Spot | Prawdopodobny Skutek | Wypracowane Rozwiązanie Architektoniczne |
| :---: | :--- | :--- | :--- |
| **HS-01** | Wyścig 20 żądań na ten sam termin w ułamku sekundy | Podwójna rezerwacja zasobu (overbooking) | Zastosowanie więzów bazy danych `EXCLUDE USING gist` na typie `tstzrange` (zob. [ADR-001](./adr/ADR-001-zapobieganie-konfliktom-rezerwacji.md)). |
| **HS-02** | Zmiana czasu (czas letni -> czas zimowy CEST/CET) w rezerwacjach cyklicznych | Przesunięcie rezerwacji o godzinę wprzód/wstecz | Wszystkie czasy w bazie zapisywane w UTC (`timestamptz`). Reguły RRULE przeliczane w strefie `Europe/Warsaw` z użyciem `java.time.ZonedDateTime`. |
| **HS-03** | Wniosek `PENDING` nie został obsłużony przez admina przed nadejściem terminu | Rozpoczęcie rezerwacji w stanie zawieszenia | Dodanie zadania w tle (`@Scheduled`), które odrzuca niezatwierdzone wnioski `PENDING`, których czas rozpoczęcia minął. |
| **HS-04** | Wyścig wielu procesów przy pobieraniu oczekującego z listy `waitlist` | Zdublowane powiadomienia lub zakleszczenie transakcji (*deadlock*) | Zastosowanie blokady na poziomie wiersza bazy danych: `FOR UPDATE SKIP LOCKED` (zob. [ADR-006](./adr/ADR-006-mechanizm-kolejki-oczekujacych.md)). |
| **HS-05** | Formularz rejestracji w Keycloak a wymóg prowadzącego dot. weryfikacji e-mail | Niezrozumienie podziału odpowiedzialności | Wykorzystanie wbudowanej w Keycloak procedury weryfikacji adresu e-mail przez link aktywacyjny przed nadaniem roli `USER`. |

---

## 6. Podsumowanie Wniosków z Sesji

Sesja Event Stormingu pozwoliła zespołowi:
- Osiągnąć jednolity język wszechobecny (*Ubiquitous Language*): pojęcia takie jak `Slot`, `Exclusion Constraint`, `Waitlist`, `RRULE`, `Pending Approval` są rozumiane identycznie przez każdego członka zespołu.
- Precyzyjnie podzielić zakres prac na User Stories i ułożyć zbieżny Product Backlog.
- Wyeliminować niepewności w zakresie integralności danych przed napisaniem pierwszej linii kodu biznesowego.

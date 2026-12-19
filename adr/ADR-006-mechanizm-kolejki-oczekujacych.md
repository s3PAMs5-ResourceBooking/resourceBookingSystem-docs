---
label: ADR-006 Kolejka oczekujących (Waitlist)
order: 30
---

# ADR-006: Mechanizm obsługi kolejki oczekujących (Waitlist) i asynchronicznych powiadomień

- **Status:** Zaakceptowana (*Accepted*)
- **Data:** 2026-10-22
- **Autorzy:** Artur Malinowski (Architekt), Przemysław Kotwica (PM / QA Lead)
- **Kategoria:** Współbieżność / Przetwarzanie Asynchroniczne i Zdarzenia Domenowe

[← Powrót do Rejestru Decyzji Architektonicznych](../03_rejestr_decyzji_architektonicznych_adr.md)

---

## 1. Kontekst i Problem

Wymaganie biznesowe **F12** nakłada konieczność obsługi listy oczekujących (*Waitlist*):
- Gdy wybrany termin zasobu jest zajęty, użytkownik ma możliwość zapisania się na listę oczekujących (`waitlist_entry`).
- W momencie, gdy rezerwacja zostanie anulowana przez właściciela (`DELETE /api/reservations/{id}`) lub odrzucona przez administratora, system musi **automatycznie powiadomić pierwszą osobę z kolejki** (e-mail przez Mailpit/SMTP oraz powiadomienie wewnętrzne w aplikacji).
- Osoba powiadomiona zyskuje status `NOTIFIED` oraz **30-minutowe okno wyłączności** na dokonanie rezerwacji. Jeśli w tym czasie nie zarezerwuje terminu, jej wpis wygasa (`EXPIRED`), a system powiadamia kolejnego oczekującego.

W środowisku współbieżnym pojawiają się dwa krytyczne wyzwania inżynierskie:
1. **Ryzyko zakleszczenia bazy danych (*Deadlock*):** Gdy dwóch użytkowników niemal jednocześnie anuluje rezerwacje na ten sam zasób, dwa równoległe wątki próbują przeszukiwać i aktualizować tabelę `waitlist_entry`.
2. **Ryzyko zduplikowanych powiadomień:** Dwa wątki mogłyby odczytać tego samego pierwszego oczekującego i wysłać do niego dwa powiadomienia, marnując jedno zwolnienie slotu.

---

## 2. Czynniki Decyzyjne (Decision Drivers)

1. **Atomowość powiadamiania:** Dokładnie jeden oczekujący użytkownik otrzymuje status `NOTIFIED` i powiadomienie dla danego zwolnionego terminu.
2. **Całkowite wyeliminowanie zakleszczeń (Zero Deadlocks):** Mechanizm blokowania wierszy nie może powodować oczekiwania cyklicznego transakcji w bazie.
3. **Izolacja transakcji anulowania:** Operacja anulowania rezerwacji przez użytkownika musi wykonać się natychmiast i bezbłędnie — ewentualne opóźnienia w wysyłce e-maili nie mogą blokować odpowiedzi HTTP na żądanie `DELETE`.
4. **Minimalizm infrastrukturalny:** Wykorzystanie istniejącego stosu kontenerów (PostgreSQL + Spring Boot) bez konieczności wdrażania zewnętrznych brokerów komunikatów.

---

## 3. Rozważane Opcje

### Opcja 1: Zewnętrzny broker wiadomości (RabbitMQ / Apache Kafka)
Wdrożenie brokera wiadomości, kolejki FIFO per zasób i dedykowanych konsumentów (Consumers) przetwarzających zwolnienia slotów.
- **Zalety:**
  - Niezawodne kolejkowanie asynchroniczne znane z dużych systemów rozproszonych.
- **Wady:**
  - Nieuzasadniona komplikacja środowiska wdrożeniowego (dodatkowy kontener i konfiguracja klastra).
  - Problem spójności *Dual-Write* (zapis do bazy a publikacja do brokera wymagałaby wdrożenia wzorca Transactional Outbox).

### Opcja 2: Cykliczny polling bazy danych przez Scheduler (Batch Polling)
Zadanie harmonogramu uruchamiane co 1 minutę wyszukujące zwolnione sloty i oczekujące wpisy w bazie bez blokad na poziomie wiersza.
- **Zalety:**
  - Prosta implementacja za pomocą `@Scheduled`.
- **Wady:**
  - Opóźnienie powiadomienia (użytkownik dowiaduje się o zwolnionym terminie dopiero po kolejnym cyklu crona, tracąc cenny czas).
  - Skrajna podatność na wyścig: dwa współbieżne cykle harmonogramu mogłyby pobrać ten sam rekord oczekującego.

### Opcja 3: Zdarzenie domenowe `AFTER_COMMIT` + blokada wiersza `FOR UPDATE SKIP LOCKED`
Połączenie asynchronicznych zdarzeń Spring Framework z zaawansowaną funkcją silnika PostgreSQL:
1. Anulowanie rezerwacji w transakcji publikuje zdarzenie `SlotReleasedEvent`.
2. Listener zdarzenia oznaczony jest jako `@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)`. Wykonuje się asynchronicznie po skutecznym zatwierdzeniu transakcji bazodanowej zwalniającej slot.
3. Zapytanie pobierające oczekującego stosuje klauzulę **`FOR UPDATE SKIP LOCKED`**:
   ```sql
   SELECT * FROM waitlist_entry
   WHERE resource_id = :resourceId
     AND status = 'WAITING'
     AND start_at >= :startAt AND end_at <= :endAt
   ORDER BY created_at ASC
   FOR UPDATE SKIP LOCKED
   LIMIT 1;
   ```
4. Wybrany rekord natychmiast zmienia status na `NOTIFIED` z polem `notified_at = NOW()`.
5. Proste zadanie `@Scheduled` co 60 sekund sprawdza wyłącznie warunek: `WHERE status = 'NOTIFIED' AND notified_at < NOW() - INTERVAL '30 MINUTE'`, zmieniając status na `EXPIRED` i publikując kolejne zdarzenie `SlotReleasedEvent`.
- **Zalety:**
  - **Zero zakleszczeń:** Klauzula `SKIP LOCKED` natychmiast omija wiersze zablokowane przez inne współbieżne transakcje, eliminując jakiekolwiek kolejkowanie blokad.
  - **Gwarancja unikalności:** Rekord zablokowany przez jeden wątek staje się niewidoczny dla innych wątków do momentu zmiany jego statusu na `NOTIFIED`.
  - **Brak dodatkowych usług:** Całość bazuje na natywnych mechanizmach PostgreSQL 16 i kontenera Spring Boot.
- **Wady:**
  - Wymóg znajomości zaawansowanych operatorów blokowania wierszowego SQL.

---

## 4. Uzasadnienie Wyboru

Zespół wdrożył **Opcję 3 (`SlotReleasedEvent` + `FOR UPDATE SKIP LOCKED`)**:
- Rozwiązanie to idealnie realizuje postulat architektury sterowanej zdarzeniami (*Event-Driven Architecture*) wewnątrz modularnego monolitu: użytkownik zwalniający termin otrzymuje błyskawiczną odpowiedź HTTP 204 No Content, a przetwarzanie kolejki i wysyłka wiadomości e-mail odbywa się w tle.
- Wykorzystanie `FOR UPDATE SKIP LOCKED` w PostgreSQL jest uznawanym w branży standardem implementacji wydajnych i niezawodnych kolejek zadaniowych bezpośrednio w relacyjnej bazie danych (*database-as-a-queue*), eliminując konieczność uruchamiania i utrzymywania RabbitMQ.

---

## 5. Konsekwencje Decyzji

### Pozytywne
- **Natychmiastowość powiadomień:** Użytkownik z listy oczekujących otrzymuje e-mail z prawem pierwszeństwa w ułamku sekundy po anulowaniu slotu przez inną osobę.
- **Bezpieczeństwo wielowątkowe:** Równoległe zwolnienia terminów nie generują wyjątków współbieżności ani błędów blokad w logach serwera.
- **Prosty monitoring:** Stan kolejki jest w pełni widoczny w tabeli `waitlist_entry` i łatwo dostępny dla panelu administratora.

### Negatywne / Kompromisy
- **Zadanie czyszczące w tle:** Konieczność utrzymywania aktywnego mechanizmu harmonogramu Spring (`@EnableScheduling`) w celu obsługi wygaszania rezerwacji po 30 minutach.

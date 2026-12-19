---
label: ADR-001 Konflikty rezerwacji
order: 80
---

# ADR-001: Zapobieganie konfliktom i kolizjom rezerwacji współbieżnych

- **Status:** Zaakceptowana (*Accepted*)
- **Data:** 2026-10-08
- **Autorzy:** Artur Malinowski (Architekt / Lead Backend), Przemysław Kotwica (PM / QA Lead)
- **Kategoria:** Baza Danych / Integralność Transakcyjna i Współbieżność

[← Powrót do Rejestru Decyzji Architektonicznych](../03_rejestr_decyzji_architektonicznych_adr.md)

---

## 1. Kontekst i Problem

W systemie rezerwacji współdzielonych zasobów organizacyjnych (sale konferencyjne, laboratoria, samochody służbowe, aparatura badawcza) kluczowym wymaganiem biznesowym (**F06, F07**) jest **bezwzględna gwarancja eliminacji podwójnych rezerwacji** (*overbooking* / kolizje nakładających się przedziałów czasowych). 

W środowisku rozproszonym i wielowątkowym użytkownicy często podejmują próby rezerwacji tego samego popularnego zasobu w identycznym oknie czasowym (np. otwarcie zapisów na laboratoria). Standardowe podejście aplikacyjne:
1. Sprawdzenie dostępności zapytaniem `SELECT COUNT(*) FROM reservation WHERE ...`
2. Wstawienie rekordu `INSERT INTO reservation ...`

jest obarczone krytyczną podatnością na wyścig (**Time-of-Check to Time-of-Use — TOCTOU**). Przy 20 współbieżnych żądaniach HTTP, wszystkie wątki wykonują odczyt przed zatwierdzeniem pierwszego zapisu, co skutkuje jednoczesnym zatwierdzeniem wielu sprzecznych rezerwacji w bazie danych.

### Ograniczenia i Założenia Projektowe
- System musi obsłużyć test obciążeniowy polegający na wysłaniu 20 równoległych żądań na ten sam slot czasowy — dokładnie jedno żądanie może zakończyć się sukcesem (HTTP 201), a pozostałe 19 musi zostać bezpiecznie odrzuconych (HTTP 409 Conflict).
- Blokada nie może paraliżować rezerwacji tego samego zasobu w innych, niekolidujących przedziałach czasowych (np. rezerwacja na jutro nie może blokować rezerwacji na za miesiąc).
- Rozwiązanie musi być w pełni kompatybilne z transakcyjnością Spring Framework (`@Transactional`) i bazą PostgreSQL 16.

---

## 2. Czynniki Decyzyjne (Decision Drivers)

Przy wyborze mechanizmu zapobiegania kolizjom kierowano się następującymi kryteriami:
1. **Bezwzględna spójność danych (ACID):** 100% gwarancji matematycznej i transakcyjnej braku overbookingu w warunkach skrajnego wyścigu.
2. **Wysoka przepustowość i ziarnistość blokad:** Minimalizacja czasu oczekiwania i unikanie blokowania całych tabel lub zasobów na odległe terminy.
3. **Złożoność implementacyjna i narzut na kod:** Przejrzystość kodu domenowego, brak konieczności tworzenia skomplikowanych pętli ponawiania transakcji w Javie.
4. **Wydajność zapytań:** Możliwość indeksowania przedziałów czasowych w celu szybkiego wyszukiwania wolnych slotów.

---

## 3. Rozważane Opcje

### Opcja 1: Blokada pesymistyczna na poziomie rekordu zasobu (`Pessimistic Locking`)
Zastosowanie blokady `SELECT ... FOR UPDATE` na tabeli `resource` przed wykonaniem sprawdzenia kolizji i zapisu rezerwacji.
- **Zalety:**
  - Standardowy mechanizm dostępny w relacyjnych bazach danych i JPA (`LockModeType.PESSIMISTIC_WRITE`).
  - Gwarancja sekwencyjnego wykonywania sprawdzenia i zapisu dla danego zasobu.
- **Wady:**
  - Drastyczne ograniczenie współbieżności: blokowany jest cały wiersz zasobu, co uniemożliwia jednoczesną rezerwację tej samej sali na różne, całkowicie niezależne dni lub tygodnie.
  - Ryzyko wąskich gardeł wydajnościowych przy dużej liczbie użytkowników.

### Opcja 2: Poziom izolacji transakcji `SERIALIZABLE`
Wykonywanie transakcji rezerwacji w najwyższym poziomie izolacji ACID oferowanym przez PostgreSQL.
- **Zalety:**
  - Deklaratywna ochrona przed anomaliami współbieżności (*phantom reads*, *write skew*) bez zmian w schemacie tabel.
- **Wady:**
  - PostgreSQL w trybie SSI (*Serializable Snapshot Isolation*) wykrywa konflikty post-factum i abortuje transakcje wyjątkiem `could not serialize access`.
  - Wymaga zaimplementowania po stronie aplikacji skomplikowanego mechanizmu wielokrotnego ponawiania transakcji (*retry mechanism* z exponential backoff).
  - Trudne profilowanie i nieprzewidywalny narzut na pamięć silnika bazy danych.

### Opcja 3: Więzy wykluczenia PostgreSQL z indeksem GiST (`EXCLUDE USING gist`)
Wykorzystanie natywnego typu zakresowego `tstzrange` oraz rozszerzenia bazy danych `btree_gist`, nakładającego ograniczenie integralności:
```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

ALTER TABLE reservation ADD CONSTRAINT reservation_no_overlap
EXCLUDE USING gist (
    resource_id WITH =,
    tstzrange(start_at, end_at, '[)') WITH &&
)
WHERE (status IN ('PENDING', 'APPROVED'));
```
- **Zalety:**
  - Ostateczna i nieomylna ochrona integralności realizowana przez jądro bazy danych na poziomie zapisu do indeksu GiST.
  - Bardzo drobna ziarnistość: blokowane są wyłącznie rezerwacje faktycznie nakładające się w czasie (`&&`). Rezerwacje na inne terminy wykonują się w pełni równolegle bez żadnych opóźnień.
  - Warunek `WHERE (status IN ('PENDING', 'APPROVED'))` sprawia, że rezerwacje anulowane (`CANCELLED`) lub odrzucone (`REJECTED`) automatycznie przestają blokować przestrzeń czasową.
- **Wady:**
  - Ścisłe uzależnienie od dialektu PostgreSQL (brak analogicznego mechanizmu w MySQL czy MariaDB).
  - Wymóg rygorystycznego zarządzania strefami czasowymi (`timestamptz`).

---

## 4. Uzasadnienie Wyboru

Zespół podjął decyzję o wdrożeniu **Opcji 3 (PostgreSQL `EXCLUDE USING gist`)**:
- W odniesieniu do czynnika *spójności danych*, Opcja 3 jako jedyna przenosi odpowiedzialność za brak nakładania się terminów bezpośrednio do silnika relacyjnego, uniezależniając integralność od ewentualnych błędów w kodzie warstwy serwisowej.
- W odniesieniu do czynnika *przepustowości*, Opcja 3 deklasuje Opcję 1 (pesymistyczną), ponieważ pozwala setkom użytkowników rezerwować ten sam zasób na różne dni bez jakiegokolwiek wzajemnego blokowania.
- W kodzie Javy (Spring Boot) zachowano wstępną walidację zapytaniem `SELECT` w celu zwrócenia natychmiastowej i czytelnej odpowiedzi biznesowej, natomiast w przypadku wyścigu naruszenie więzów bazy (`23P01 exclusion_violation`) jest przechwytywane w `GlobalExceptionHandler` i mapowane na ustandaryzowaną odpowiedź RFC 7807 (`409 Conflict`, `code: RESERVATION_CONFLICT`).

---

## 5. Konsekwencje Decyzji

### Pozytywne
- **100% determinizmu w testach współbieżności:** Test 20 równoległych wątków w Testcontainers kończy się dokładnie 1 zapisem i 19 odrzuceniami kodem 409.
- **Wysoka skalowalność:** Złożoność wyszukiwania kolizji oparta na zrównoważonym drzewie GiST zapewnia czasy odpowiedzi rzędu pojedynczych milisekund.
- **Brak overbookingu dla rezerwacji PENDING:** Wnioski oczekujące na zatwierdzenie przez administratora również blokują slot, chroniąc przed złożeniem konkurencyjnych rezerwacji.

### Negatywne / Kompromisy
- **Vendor lock-in:** Aplikacja jest ściśle powiązana z bazą PostgreSQL (rozszerzenie `btree_gist`). Ewentualna migracja na inny silnik bazy wymagałaby przepisania warstwy współbieżności.
- **Wymóg UTC:** Wszystkie znaczniki czasu w warstwie encji muszą być konwertowane do UTC (`Instant` / `timestamptz`), aby uniknąć anomalii przy przejściu na czas letni/zimowy.

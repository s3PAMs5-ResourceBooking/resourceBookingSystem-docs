---
label: ADR-008 Migracje bazy (Flyway)
order: 10
---

# ADR-008: Strategia wersjonowania i migracji schematu relacyjnej bazy danych

- **Status:** Zaakceptowana (*Accepted*)
- **Data:** 2026-10-28
- **Autorzy:** Artur Malinowski (Architekt / DevOps), Przemysław Kotwica (PM)
- **Kategoria:** DevOps / Zarządzanie Bazą Danych i Wersjonowanie

[← Powrót do Rejestru Decyzji Architektonicznych](../03_rejestr_decyzji_architektonicznych_adr.md)

---

## 1. Kontekst i Problem

W projektach bazodanowych wykorzystujących Spring Data JPA i Hibernate powszechnym zjawiskiem jest powierzanie zarządzania schematem bazy silnikowi ORM poprzez konfigurację `spring.jpa.hibernate.ddl-auto=update`.

W projekcie **Resource Booking System** taka praktyka okazała się niedopuszczalna z powodów technicznych i operacyjnych:
1. **Zaawansowane konstrukcje PostgreSQL:** Schemat bazy wykorzystuje specyficzne instrukcje DDL, których Hibernate nie potrafi poprawnie wygenerować ze standardowych adnotacji JPA:
   - włączenie rozszerzenia: `CREATE EXTENSION IF NOT EXISTS btree_gist;`
   - więzy wykluczenia z indeksem GiST i klauzulą warunkową: `EXCLUDE USING gist (...) WHERE (status IN ('PENDING', 'APPROVED'))`
   - specyficzne indeksy B-Tree i GIN na polach JSONB.
2. **Ryzyko niespójności środowisk:** Przy 3 programistach pracujących na lokalnych kontenerach Docker, automatyczne modyfikacje schematu prowadzą do subtelnych rozbieżności w strukturze tabel i trudnych do wykrycia błędów integracyjnych.
3. **Zapewnienie powtarzalności w testach CI/CD:** Każdy pipeline testowy w GitHub Actions musi postawić bazę danych w dokładnie takim samym, deterministycznym stanie początkowym.

---

## 2. Czynniki Decyzyjne (Decision Drivers)

1. **Determinizm i powtarzalność:** Schemat bazy musi być w 100% identyczny na każdej maszynie deweloperskiej, w kontenerach testowych Testcontainers oraz w środowisku demonstracyjnym.
2. **Bezpieczeństwo specyficznego SQL PostgreSQL:** Narzędzie musi umożliwiać pisanie czystych, natywnych skryptów SQL bez narzucania ograniczeń formatów pośrednich.
3. **Śledzenie historii w systemie Git:** Każda zmiana struktury danych powinna być reprezentowana przez osobny, niemutowalny plik podlegający procedurze Code Review.
4. **Weryfikacja spójności encji JPA ze schematem bazy:** Aplikacja powinna weryfikować poprawność mapowania obiektowego podczas startu, odmawiając uruchomienia w przypadku rozbieżności.

---

## 3. Rozważane Opcje

### Opcja 1: Automatyczne generowanie schematu przez Hibernate (`ddl-auto=update`)
Pozostawienie tworzenia tabel i kolumn mechanizmowi refleksji Hibernate.
- **Zalety:**
  - Pozorna wygoda — programista dodaje pole w encji Java, a kolumna w bazie pojawia się sama.
- **Wady:**
  - Całkowity brak wsparcia dla zaawansowanych więzów `EXCLUDE USING gist` i rozszerzeń PostgreSQL.
  - Hibernate nie potrafi bezpiecznie usuwać ani modyfikować kolumn (często tworzy zduplikowane klucze obce lub pomija indeksy).
  - Skrajne ryzyko uszkodzenia danych i brak kontroli wersji nad schematem.

### Opcja 2: Narzędzie migracyjne Liquibase
Wykorzystanie narzędzia Liquibase operującego na deklaratywnych plikach zmian (*ChangeSets*) w formacie XML, YAML lub JSON.
- **Zalety:**
  - Niezależność od dialektu bazy danych (abstrakcja nad SQL).
  - Wbudowane mechanizmy automatycznego wycofywania zmian (*Rollback*).
- **Wady:**
  - Nadmierna i uciążliwa warstwa abstrakcji — definiowanie specyficznych dla PostgreSQL rozszerzeń i indeksów GiST w formacie XML jest nienaturalne i wymaga stosowania bloków `<sql>` obchodzących format Liquibase.
  - Mniejsza czytelność plików konfiguracyjnych w porównaniu do czystego SQL.

### Opcja 3: Niemutowalne migracje SQL w narzędziu Flyway + `hibernate.ddl-auto=validate`
Zastosowanie narzędzia **Flyway** zintegrowanego ze Spring Boot:
1. Wszelkie zmiany schematu zapisywane są w postaci czystych skryptów SQL w katalogu `src/main/resources/db/migration/` według konwencji:
   - `V1__init_schema.sql` — struktura bazowa tabel `app_user`, `resource_type`, `audit_log`,
   - `V2__add_resource_and_constraints.sql` — tabele zasobów, rozszerzenie `btree_gist` i więzy wykluczenia,
   - `V3__add_waitlist_and_notifications.sql` — moduł kolejki oczekujących,
   - `V10__seed_data.sql` — dane początkowe do testów i demonstracji.
2. W konfiguracji aplikacji Hibernate przełączony jest w tryb ścisłej walidacji:
   ```yaml
   spring:
     jpa:
       hibernate:
         ddl-auto: validate
   ```
   Jeśli definicja w encji Javy różni się od fizycznej struktury tabeli stworzonej przez Flyway, Spring Boot zgłasza błąd podczas startu.
- **Zalety:**
  - **Czysty, natywny SQL:** Brak jakichkolwiek barier składniowych przy definiowaniu rozszerzeń, typów złożonych, operatorów GiST czy funkcji PostgreSQL.
  - **100% determinizmu:** Flyway wylicza sumę kontrolną (*checksum*) każdego pliku migracji i zapisuje historię w tabeli `flyway_schema_history`. Modyfikacja zaaplikowanego pliku jest natychmiast wykrywana jako błąd spójności.
  - **Pełna kontrola w Code Review:** Zmiana schematu bazy danych to po prostu nowy plik `.sql` w Pull Requeście, łatwy do zweryfikowania przez Architekta.
- **Wady:**
  - Wymóg ręcznego pisania skryptów SQL (konieczność znajomości składni DDL PostgreSQL przez zespół).

---

## 4. Uzasadnienie Wyboru

Zespół zdecydował o przyjęciu **Opcji 3 (Flyway + `ddl-auto=validate`)**:
- Projekt w stopniu krytycznym opiera się na specyficznych mechanizmach relacyjnych PostgreSQL (`btree_gist`, indeksy funkcyjne). Pisanie czystych skryptów `.sql` w Flyway okazało się nieporównywalnie szybsze, bardziej czytelne i odporne na błędy niż walka z abstrakcjami Liquibase czy ograniczeniami Hibernate.
- Tryb `ddl-auto=validate` stanowił doskonały bezpiecznik: deweloper modyfikujący encję Java musiał równolegle przygotować skrypt migracyjny Flyway, w przeciwnym razie testy jednostkowe i integracyjne w Mavenie nie pozwalały na zbudowanie projektu.
- Dzięki Flyway, środowisko developerskie po wykonaniu `docker compose up` i uruchomieniu backendu jest w 100% zainicjalizowane wraz z pełnym zestawem danych testowych (*seed data*).

---

## 5. Konsekwencje Decyzji

### Pozytywne
- **Całkowita spójność środowisk:** Wyeliminowano problem *„u mnie działa, a u ciebie nie”* w odniesieniu do struktury bazy danych.
- **Audytowalność i historia:** Dokładnie wiadomo, w którym sprincie i w ramach którego zadania powstała każda tabela, kolumna i indeks.
- **Bezpieczeństwo danych:** Brak ryzyka przypadkowego usunięcia kolumn podczas restartu aplikacji w trybie deweloperskim.

### Negatywne / Kompromisy
- **Brak automatycznego rollbacku:** Wycofanie zmiany w bazie danych wymaga przygotowania nowej, kolejnej migracji korygującej (np. `V11__fix_column.sql`).

---
label: ADR-004 Dynamiczne atrybuty (JSONB)
order: 50
---

# ADR-004: Model przechowywania i walidacji dynamicznych atrybutów zasobów

- **Status:** Zaakceptowana (*Accepted*)
- **Data:** 2026-10-15
- **Autorzy:** Artur Malinowski (Architekt / Backend), Agnieszka Piotrowska (Frontend)
- **Kategoria:** Baza Danych / Modelowanie Domeny i Elastyczność Danych

[← Powrót do Rejestru Decyzji Architektonicznych](../03_rejestr_decyzji_architektonicznych_adr.md)

---

## 1. Kontekst i Problem

Wymagania projektowe (**F02, F03, F04**) nakładają konieczność obsługi heterogenicznych zasobów organizacji. System musi zarządzać zasobami o diametralnie różnych zestawach parametrów technicznych:
- **Sale konferencyjne i aule:** liczba miejsc (liczba całkowita), obecność projektora (wartość logiczna), typ tablicy (wartość słownikowa), klimatyzacja (boolean).
- **Pojazdy służbowe:** pojemność silnika (liczba dziesiętna), rodzaj paliwa (enum), liczba pasażerów, typ skrzyni biegów.
- **Sprzęt laboratoryjny / laptopy:** model procesora, zainstalowane oprogramowanie, numer seryjny, ważność certyfikatu kalibracji.

Co kluczowe, **administrator systemu musi mieć możliwość definiowania nowych typów zasobów oraz ich unikalnych cech w czasie rzeczywistym z poziomu panelu graficznego** bez konieczności ingerencji programistów, modyfikacji kodu aplikacji i bez restartu serwera. Jednocześnie użytkownicy muszą mieć możliwość dynamicznego filtrowania zasobów po tych atrybutach (np. *„znajdź wolną salę z projektorem na min. 30 osób”*).

---

## 2. Czynniki Decyzyjne (Decision Drivers)

1. **Elastyczność modelu danych (Extensibility):** Zdolność do dynamicznego dodawania nowych typów zasobów z dowolnymi polami bez zmian w schemacie tabel.
2. **Wydajność zapytań i filtrowania:** Możliwość szybkiego odpytywania bazy o zasoby spełniające zadane kryteria atrybutów bez drastycznego spadku wydajności przy rosnącej liczbie wpisów.
3. **Integralność i poprawność typów:** Zagwarantowanie, że pole zadeklarowane jako liczba całkowita nie przyjmie wartości tekstowej.
4. **Prostota zapytań SQL:** Unikanie nadmiernej liczby złączeń wielotabelowych (`JOIN`) i skomplikowanych agregacji.

---

## 3. Rozważane Opcje

### Opcja 1: Wzorzec Entity-Attribute-Value (EAV)
Klasyczne relacyjne podejście polegające na utworzeniu tabel: `resource`, `attribute_definition` oraz `resource_attribute_value` (gdzie każda wartość przechowywana jest w osobnym wierszu z kluczem obcym).
- **Zalety:**
  - Czysto relacyjna struktura danych wspierana przez dowolny silnik SQL.
- **Wady:**
  - Powszechnie uznawany za antywzorzec w bazach relacyjnych (*EAV Anti-Pattern*).
  - Zapytanie filtrujące zasób po 4 atrybutach wymaga wykonania 4 kolejnych złączeń `JOIN` do tej samej tabeli wartości, co prowadzi do drastycznej degradacji wydajności bazy danych.
  - Bardzo skomplikowane mapowanie obiektowo-relacyjne w JPA/Hibernate.

### Opcja 2: Dynamiczne modyfikacje schematu bazy danych w locie (`ALTER TABLE`)
Wykonywanie instrukcji DDL dodających nowe kolumny do tabeli `resource` w momencie utworzenia nowego typu zasobu przez administratora.
- **Zalety:**
  - Każde pole staje się fizyczną kolumną w tabeli z natywnym typem SQL.
- **Wady:**
  - Skrajnie niebezpieczne w środowisku produkcyjnym (blokady wyłączne tabeli podczas operacji DDL, ryzyko awarii przy współbieżnym ruchu).
  - Tabela `resource` stałaby się bardzo szeroka i zawierała ogromną liczbę pustych wartości `NULL` (*sparse table*).
  - Niemożliwe do zintegrowania z wersjonowanymi migracjami Flyway.

### Opcja 3: Model hybrydowy (Relacje SQL + kolumny JSONB ze schematem walidacji)
Zastosowanie binarnego formatu **JSONB** oferowanego przez silnik PostgreSQL 16:
1. Tabela `resource_type` przechowuje schemat atrybutów w kolumnie `attribute_schema JSONB`:
   ```json
   {
     "attributes": [
       { "key": "seats", "label": "Liczba miejsc", "type": "INTEGER", "required": true, "min": 1 },
       { "key": "projector", "label": "Projektor multimedialny", "type": "BOOLEAN" },
       { "key": "board", "label": "Typ tablicy", "type": "ENUM", "options": ["brak", "suchościeralna", "interaktywna"] }
     ]
   }
   ```
2. Tabela `resource` przechowuje konkretne wartości cech w kolumnie `attributes JSONB` (np. `{"seats": 40, "projector": true, "board": "interaktywna"}`).
3. Komponent aplikacyjny `AttributeValidator` weryfikuje wartości w `resource.attributes` względem schematu typu przed utrwaleniem encji.
4. W warstwie JPA/Hibernate zastosowano natywne mapowanie `@JdbcTypeCode(SqlTypes.JSON)`.
- **Zalety:**
  - Nieograniczona elastyczność bez naruszania schematu relacyjnego.
  - Wysoka wydajność PostgreSQL dzięki formatowi binarnemu JSONB, natywnym operatorom (np. `attributes->>'seats'`, `?`, `@>`) oraz możliwości zakładania indeksów GIN.
  - Proste zapytania SQL bez konieczności wykonywania kaskadowych złączeń `JOIN`.
- **Wady:**
  - Walidacja typów przeniesiona z poziomu relacyjnego do kodu aplikacji Spring Boot.

---

## 4. Uzasadnienie Wyboru

Wybrano **Opcję 3 (Model hybrydowy z kolumnami JSONB)**:
- Pozwala ona na pełną realizację wymagań biznesowych F02 i F03: administrator może w dowolnym momencie zdefiniować nowy typ zasobu (np. „Dron badawczy”) z własnym zestawem pól dynamicznych, a formularze frontendu automatycznie renderują odpowiednie kontrolki na podstawie pobranego schematu JSON.
- W odróżnieniu od wzorca EAV, odczyt całego zasobu wraz ze wszystkimi jego cechami wymaga odpytania dokładnie **jednego wiersza w jednej tabeli** bez żadnych złączeń.
- Silnik PostgreSQL umożliwia indeksowanie zapytań wyszukiwarki (wymóg F04) po zawartości JSONB, zapewniając czasy odpowiedzi poniżej 20 ms.

---

## 5. Konsekwencje Decyzji

### Pozytywne
- **Czysta architektura danych:** Wspólne atrybuty relacyjne (nazwa, opis, lokalizacja, okna dostępności) pozostają w normalnej relacyjnej postaci, a elastyczność dotyczy wyłącznie cech specyficznych dla typu.
- **Brak konieczności migracji schematu przy zmianach typów zasobów:** Dodanie nowej cechy do typu sali nie wymaga generowania nowego skryptu migracji Flyway.
- **Wsparcie dla wyszukiwarki:** Możliwość dynamicznego budowania zapytań Spring Data JPA Specifications na podstawie parametrów URL (np. `?attr.seats.gte=20&attr.projector=true`).

### Negatywne / Kompromisy
- **Konieczność utrzymywania walidatora aplikacyjnego:** Silnik bazy danych nie sprawdzi automatycznie, czy wewnątrz obiektu JSON pole `seats` jest poprawną liczbą — cała logika sprawdzania typów spoczywa na klasie `AttributeValidator` w Javie.

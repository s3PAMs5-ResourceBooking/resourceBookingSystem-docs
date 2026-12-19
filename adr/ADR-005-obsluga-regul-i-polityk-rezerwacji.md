---
label: ADR-005 Silnik reguł i polityk
order: 40
---

# ADR-005: Architektura silnika reguł i polityk walidacji rezerwacji

- **Status:** Zaakceptowana (*Accepted*)
- **Data:** 2026-10-18
- **Autorzy:** Artur Malinowski (Lead Backend / Architekt)
- **Kategoria:** Wzorce Projektowe / Logika Domenowa i Walidacja

[← Powrót do Rejestru Decyzji Architektonicznych](../03_rejestr_decyzji_architektonicznych_adr.md)

---

## 1. Kontekst i Problem

Złożenie wniosku o rezerwację zasobu w systemie (**F05, F08, F09**) obwarowane jest wieloma zróżnicowanymi warunkami biznesowymi:
- **Minimalny czas wyprzedzenia:** np. sale konferencyjne muszą być rezerwowane z wyprzedzeniem min. 2 godzin, a pojazdy służbowe min. 24 godzin (`min_advance_min`).
- **Maksymalny dopuszczalny czas trwania pojedynczego slotu:** np. pojedyncza rezerwacja rzutnika nie może przekraczać 4 godzin (`max_duration_min`).
- **Okna godzinowe i dni dostępności:** zasób może być rezerwowany wyłącznie w zdefiniowanych godzinach pracy jednostki (np. pon.–pt. 08:00–18:00 w tabeli `availability_window`).
- **Uprawnienia grupowe:** wybrane laboratoria są dostępne wyłącznie dla użytkowników z przypisaną grupą Keycloak `/kadra` (`resource_allowed_group`).
- **Wymóg zatwierdzenia:** zasoby oznaczone flagą `requires_approval=true` nie mogą być natychmiast zatwierdzone i muszą wejść w stan `PENDING`.

Zespół potrzebował architektury walidacji, która pozwoli na łatwe dopisywanie nowych reguł biznesowych w przyszłości bez modyfikacji istniejącego kodu i bez ryzyka wprowadzenia regresji.

---

## 2. Czynniki Decyzyjne (Decision Drivers)

1. **Zasada Otwarte/Zamknięte (Open/Closed Principle — OCP):** Możliwość dodania nowej reguły walidacyjnej bez konieczności modyfikowania głównego serwisu rezerwacji.
2. **Łatwość testowania jednostkowego:** Możliwość testowania każdej reguły w całkowitej izolacji od pozostałych warstw i bazy danych.
3. **Precyzja komunikatów błędów:** Każde naruszenie reguły musi zwracać unikalny kod błędu domenowego (standard RFC 7807 / RFC 9457 `ProblemDetail`), aby frontend mógł wyświetlić użytkownikowi jednoznaczną informację o przyczynie odrzucenia wniosku.
4. **Wydajność wykonania:** Walidacja powinna odbywać się w pamięci JVM przed wykonaniem kosztownego zapisu do bazy danych.

---

## 3. Rozważane Opcje

### Opcja 1: Monolityczna sekwencja warunkowa (`if-else`) wewnątrz serwisu rezerwacji
Zgrupowanie wszystkich sprawdzeń w jednej, rozbudowanej metodzie `validateReservation()` w klasie `ReservationService`.
- **Zalety:**
  - Początkowo bardzo prosta w napisaniu.
- **Wady:**
  - Drastyczne łamanie zasad Single Responsibility Principle (SRP) i OCP.
  - Z czasem metoda rozrasta się do kilkuset linii kodu, stając się nieczytelną i trudną w utrzymaniu.
  - Niemożliwe łatwe testowanie poszczególnych reguł w izolacji bez inicjalizowania całego kontekstu rezerwacji.

### Opcja 2: Zewnętrzny silnik reguł biznesowych (np. Drools / Camunda DMN)
Wdrożenie dedykowanego silnika BRMS (*Business Rule Management System*) opartego na plikach reguł `.drl` lub tabelach decyzyjnych DMN.
- **Zalety:**
  - Oddzielenie reguł biznesowych od kodu w języku Java.
  - Możliwość modyfikacji reguł przez analityków biznesowych.
- **Wady:**
  - Ogromny narzut biblioteczny (wzrost rozmiaru paczki JAR i czasu startu aplikacji).
  - Skomplikowany proces wdrażania i testowania reguł, nieuzasadniony przy skali kilkunastu polityk w projekcie akademicko-laboratoryjnym.

### Opcja 3: Wzorzec projektowy Strategia (Strategy Pattern) sterowany kontenerem Spring
Zdefiniowanie wspólnego interfejsu dla wszystkich reguł oraz orkiestratora walidacji:
```java
public interface ReservationRule {
    void validate(ReservationValidationContext context);
}
```
Każda polityka jest osobnym beanem Springa: `MinAdvanceRule`, `MaxDurationRule`, `AvailabilityWindowRule`, `GroupAccessRule`. Klasa `ReservationPolicyValidator` wstrzykuje listę `List<ReservationRule>` i wykonuje je sekwencyjnie.
- **Zalety:**
  - Wzorcowa zgodność z SOLID (nowa reguła to po prostu nowa klasa oznaczona `@Component`).
  - Każda reguła rzuca dedykowany wyjątek domenowy (np. `MinAdvanceViolationException`), który automatycznie mapowany jest na kod HTTP 422 z unikalnym polem `code`.
  - Proste i błyskawiczne testy jednostkowe w JUnit 5 z wykorzystaniem Mockito.
- **Wady:**
  - Niewielki wzrost liczby plików w projekcie (jeden plik na regułę).

---

## 4. Uzasadnienie Wyboru

Zespół wybrał **Opcję 3 (Wzorzec Strategia)**:
- Pozwoliła ona na doskonałe rozdzielenie prac pomiędzy członkami zespołu: każdy deweloper mógł zaimplementować i otestować przypisane reguły walidacyjne bez wchodzenia w konflikt z pozostałymi.
- Wzorzec ten w naturalny sposób współpracuje z mechanizmem automatycznego wstrzykiwania zależności w Spring Boot: Spring automatycznie wykrywa wszystkie komponenty implementujące interfejs `ReservationRule` i przekazuje je do walidatora.
- Zapewniono idealne dopasowanie do wymogów przejrzystości API: błędy walidacji zwracają precyzyjny kod (np. `RESERVATION_MIN_ADVANCE_VIOLATED`, `OUTSIDE_AVAILABILITY_WINDOW`), co znacząco ułatwia obsługę formularzy po stronie aplikacji React.

---

## 5. Konsekwencje Decyzji

### Pozytywne
- **Czystość kodu i wysokie pokrycie testami:** Wszystkie reguły posiadają 100% pokrycia testami jednostkowymi bez konieczności uruchamiania bazy danych.
- **Bezpieczeństwo zmian:** Dodanie nowego ograniczenia (np. limitu rezerwacji przypadających na jednego studenta w tygodniu) nie wymaga modyfikacji ani jednej linii w istniejących serwisach.
- **Fail-fast:** Wykrycie naruszenia którejkolwiek reguły natychmiast przerywa przetwarzanie żądania przed otwarciem transakcji bazodanowej.

### Negatywne / Kompromisy
- Zwiększona liczba klas w pakiecie `pl.rewak.reservations.reservation.rules`.

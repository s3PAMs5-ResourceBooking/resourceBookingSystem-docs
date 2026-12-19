---
label: ADR-007 Testy E2E (Playwright)
order: 20
---

# ADR-007: Strategia i dobór narzędzia do automatycznych testów End-to-End (E2E)

- **Status:** Zaakceptowana (*Accepted*)
- **Data:** 2026-10-25
- **Autorzy:** Przemysław Kotwica (PM / QA Lead), Agnieszka Piotrowska (Frontend)
- **Kategoria:** Zapewnienie Jakości (QA) / Automatyzacja Testów Akceptacyjnych

[← Powrót do Rejestru Decyzji Architektonicznych](../03_rejestr_decyzji_architektonicznych_adr.md)

---

## 1. Kontekst i Problem

Projekt **Resource Booking System** opiera się na separacji aplikacji klienckiej (React 18 SPA) i backendu (Spring Boot) oraz delegowaniu procesu logowania do zewnętrznego serwera tożsamości (Keycloak 26). 

Kompleksowa weryfikacja jakościowa wymagała przetestowania pełnych ścieżek użytkownika (**User Journeys**):
1. Użytkownik wchodzi na stronę główną aplikacji (`http://localhost:5173`).
2. Zostaje przekierowany do formularza logowania Keycloak (`http://localhost:8180`).
3. Podaje poświadczenia lub wybiera konto testowe.
4. Następuje powrót do aplikacji z kodem autoryzacji, wymiana na token JWT i załadowanie profilu użytkownika.
5. Użytkownik wyszukuje zasób, nawiguje po interaktywnym kalendarzu (FullCalendar), klika wolny slot i zatwierdza formularz rezerwacji.
6. System wyświetla potwierdzenie rezerwacji, a kalendarz aktualizuje stan kafelków.

Wykonywanie takich testów manualnie przed każdym wydaniem wersji zajmuje zbyt dużo czasu i niesie ryzyko przeoczenia regresji. Zespół musiał wybrać narzędzie do automatyzacji testów przeglądarkowych.

---

## 2. Czynniki Decyzyjne (Decision Drivers)

1. **Niezawodność i odporność na asynchroniczność (Flakiness Resistance):** Testy nie mogą fałszywie upadać z powodu minimalnych opóźnień w asynchronicznym renderowaniu widoku przez React lub pobieraniu danych przez TanStack Query.
2. **Bezproblemowa obsługa przekierowań między domenami/portami:** Narzędzie musi bez trudu radzić sobie z nawigacją z portu `5173` (React) na port `8180` (Keycloak) i z powrotem.
3. **Szybkość wykonania i wsparcie dla silników przeglądarek:** Możliwość szybkiego uruchomienia testów w trybie headless w pipeline GitHub Actions na silnikach Chromium, Firefox i WebKit.
4. **Wsparcie dla języka TypeScript i raportowania:** Możliwość pisania testów w silnie typowanym kodzie oraz integracja z narzędziem **Allure Report**.

---

## 3. Rozważane Opcje

### Opcja 1: Selenium WebDriver
Tradycyjny standard automatyzacji przeglądarek oparty na protokole W3C WebDriver.
- **Zalety:**
  - Najstarsze i najbardziej dojrzałe narzędzie na rynku z ogromną społecznością.
- **Wady:**
  - Przestarzała architektura wymagająca manualnego zarządzania sterownikami przeglądarek (`chromedriver`, `geckodriver`).
  - Wysoka podatność na błędy asynchroniczności: konieczność ręcznego definiowania skomplikowanych obiektów `WebDriverWait` lub stosowania niestabilnych sztucznych opóźnień (`Thread.sleep()`).
  - Wolne tempo wykonywania testów.

### Opcja 2: Cypress
Popularny framework testowy dla aplikacji frontendowych JavaScript/TypeScript.
- **Zalety:**
  - Bardzo dobre środowisko deweloperskie z podglądem na żywo (*Time-Travel Debugging*).
- **Wady:**
  - **Krytyczne ograniczenie architektoniczne:** Cypress działa wewnątrz pojedynczej karty przeglądarki i przez długi czas posiadał poważne restrykcje dotyczące nawigacji pomiędzy różnymi domenami i portami (*cross-origin redirects*), co czyniło testowanie pełnego flow z serwerem Keycloak wysoce zawodnym i trudnym w konfiguracji.
  - Ograniczone wsparcie dla równoległego uruchamiania testów w darmowej wersji.

### Opcja 3: Playwright (TypeScript)
Nowoczesne narzędzie open-source rozwijane przez firmę Microsoft, komunikujące się z przeglądarkami bezpośrednio za pośrednictwem protokołu Chrome DevTools / CDP i natywnych kanałów silników.
- **Zalety:**
  - **Wbudowany mechanizm Auto-Waiting:** Playwright automatycznie oczekuje na widoczność, klikalność i ustabilizowanie stanu DOM przed kliknięciem lub wpisaniem tekstu, niemal całkowicie eliminując problem testów migających (*flaky tests*).
  - **Pełne wsparcie dla Cross-Origin i iFrames:** Błyskawiczne i naturalne przechodzenie pomiędzy aplikacją na porcie 5173 a formularzami Keycloaka na porcie 8180.
  - **Wyjątkowa szybkość:** Natywne równoległe uruchamianie testów w procesach izolowanych przeglądarek.
  - **Zaawansowany tooling:** Trace Viewer, nagrania wideo z przebiegu testu oraz automatyczne zrzuty ekranu w przypadku asercji niespełnionej.
  - **Natywne wsparcie dla TypeScript:** Czysty, typowany kod scenariuszy testowych w katalogu `resourceBookingSystem-tests`.
- **Wady:**
  - Relatywnie nowsze narzędzie w porównaniu do Selenium (wymagało zapoznania się zespołu z nowym API).

---

## 4. Uzasadnienie Wyboru

Zespół podjął decyzję o wdrożeniu **Opcji 3 (Playwright z językiem TypeScript)**:
- W teście pilotażowym Playwright bez żadnej dodatkowej konfiguracji poradził sobie z pełnym cyklem logowania przez Keycloak (wypełnienie pól formularza, kliknięcie `Sign In` i asercja obecności tokenu w `localStorage` aplikacji React), podczas gdy konkurencyjne rozwiązania wymagały obejść (*workarounds*).
- Zastosowanie mechanizmu *Auto-Waiting* pozwoliło zaoszczędzić dziesiątki godzin na debugowaniu losowo upadających testów akceptacyjnych.
- Integracja z **Allure Report** (`allure-playwright`) dostarcza czytelnych raportów z wykresami i zrzutami ekranu, co idealnie wpisuje się w wymagania przedmiotu dotyczące demonstracji jakości projektu.

---

## 5. Konsekwencje Decyzji

### Pozytywne
- **Deterministyczna ochrona przed regresją:** Kompletny zestaw testów E2E uruchamia się w czasie poniżej 90 sekund.
- **Wysoka pewność wydań:** Testy weryfikują nie tylko sam frontend czy backend w izolacji, ale rzeczywistą współpracę wszystkich 5 kontenerów systemu.
- **Możliwość testowania wielu przeglądarek:** Scenariusze uruchamiają się identycznie na silnikach Chromium, Firefox i WebKit.

### Negatywne / Kompromisy
- **Utrzymanie drugiego stosu technologicznego:** Projekt testowy w katalogu `resourceBookingSystem-tests` wymaga własnego pliku `package.json` oraz instalacji silników przeglądarek poleceniem `npx playwright install`.

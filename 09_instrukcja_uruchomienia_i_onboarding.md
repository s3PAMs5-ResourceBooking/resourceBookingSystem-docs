---
label: 09. Uruchomienie i onboarding
icon: rocket
order: 10
---

# 09. Instrukcja Uruchomienia i Developer Onboarding Guide

> **Wymaganie zaliczeniowe:** G — Instrukcje uruchomieniowe w środowisku deweloperskim. Kompleksowy poradnik onboardingowy dla nowego programisty dołączającego do zespołu deweloperskiego.

---

## 1. Wstęp i Cele Poradnika

Niniejszy dokument stanowi kompletny przewodnik wdrożeniowy (*Developer Onboarding Guide*) dla programistów, testerów i analityków rozpoczynających pracę z projektem **Resource Booking System**. Postępując zgodnie z poniższymi krokami, nowy członek zespołu jest w stanie postawić lokalne środowisko deweloperskie w czasie poniżej 15 minut.

---

## 2. Wymagania Wstępne (Prerequisites)

Przed przystąpieniem do instalacji upewnij się, że Twoja stacja robocza spełnia poniższe wymagania:

### 2.1. Oprogramowanie Systemowe
- **System operacyjny:** Linux (Ubuntu 22.04+ / Fedora 39+), macOS (Sonoma/Sequoia) lub Windows 11 z aktywnym podsystemem **WSL2** (Ubuntu).
- **Docker Engine & Docker Compose v2:** Docker Desktop min. 4.25+ lub natywny Docker Engine min. 26.0+ z wtyczką `docker-compose-plugin` (min. 4 GB RAM przydzielone dla Dockera).
- **Java Development Kit (JDK):** **Java 21 (LTS)** (zalecana dystrybucja Eclipse Temurin lub Amazon Corretto).
- **Node.js & npm:** Node.js v20.x (LTS) lub v22.x oraz npm min. 10.x (dla aplikacji Frontend oraz testów Playwright).
- **Git:** Wersja 2.40+.
- *(Opcjonalnie, dla lokalnego podglądu dokumentacji)* **.NET SDK 8.x+** i globalne narzędzie `retypeapp`.

---

## 3. Pobranie Kodu i Struktura Projektu

Sklonuj powiązane repozytoria do wspólnego katalogu roboczego:

```bash
# Utwórz wspólny katalog nadrzędny
mkdir resourceBookingSystem && cd resourceBookingSystem

# Sklonuj repozytoria projektowe
git clone https://github.com/s3PAMs5-ResourceBooking/resourceBookingSystem-BE.git
git clone https://github.com/s3PAMs5-ResourceBooking/resourceBookingSystem-FE.git
git clone https://github.com/s3PAMs5-ResourceBooking/resourceBookingSystem-tests.git
git clone https://github.com/s3PAMs5-ResourceBooking/resourceBookingSystem-docs.git
```

Docelowa struktura katalogów na dysku:
```
resourceBookingSystem/
├── resourceBookingSystem-BE/      # Backend Spring Boot & konfiguracja Docker Compose
├── resourceBookingSystem-FE/      # Frontend React 18 SPA + Vite
├── resourceBookingSystem-tests/   # Testy E2E Playwright (TypeScript)
└── resourceBookingSystem-docs/    # Niniejsza dokumentacja techniczna i zarządcza (Retype)
```

---

## 4. Konfiguracja Środowiska i Zmiennych (.env)

### 4.1. Konfiguracja Backendu (`resourceBookingSystem-BE/.env`)
W głównym katalogu backendu skopiuj wzorcowy plik `.env.example` jako `.env`:

```bash
cd resourceBookingSystem-BE
cp .env.example .env
```

Przykładowa zawartość pliku `.env` dla środowiska lokalnego *(wartości zweryfikuj ze wzorcem `.env.example` w repozytorium BE)*:
```ini
# Baza Danych PostgreSQL
POSTGRES_DB=reservations
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_PORT=5432

# Keycloak Identity Provider
KEYCLOAK_ADMIN=admin
KEYCLOAK_ADMIN_PASSWORD=admin
KEYCLOAK_PORT=8180
KEYCLOAK_REALM=reservations
KEYCLOAK_CLIENT_ID=reservation-backend
KEYCLOAK_CLIENT_SECRET=super-secret-backend-client-secret

# Dostawcy zewnętrzni OAuth 2.0 (opcjonalne w lokalnym dev — nie commitować sekretów!)
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
GITHUB_CLIENT_ID=your-github-client-id
GITHUB_CLIENT_SECRET=your-github-client-secret

# Konfiguracja Poczty (Mailpit Dev SMTP)
MAIL_HOST=localhost
MAIL_PORT=1025
MAIL_USERNAME=
MAIL_PASSWORD=

# Backend Spring Boot
SERVER_PORT=8080
SPRING_PROFILES_ACTIVE=dev
```

### 4.2. Konfiguracja Frontendu (`resourceBookingSystem-FE/.env`)
W katalogu frontendu utwórz plik `.env` na podstawie `.env.example`:
```ini
VITE_API_BASE_URL=http://localhost:8080/api
VITE_OIDC_AUTHORITY=http://localhost:8180/realms/reservations
VITE_OIDC_CLIENT_ID=reservation-frontend
VITE_OIDC_REDIRECT_URI=http://localhost:5173/auth/callback
```

---

## 5. Uruchomienie Ekosystemu Kontenerowego (Docker Compose)

Wszystkie usługi infrastrukturalne uruchamiane są za pomocą jednego polecenia z katalogu `resourceBookingSystem-BE`:

```bash
# Uruchomienie bazy danych, serwera tożsamości i serwera pocztowego w tle
docker compose up -d
```

Poczekaj ok. 30–45 sekund na pełną inicjalizację serwera Keycloak. Status kontenerów zweryfikuj poleceniem:
```bash
docker compose ps
```

Powinieneś zobaczyć działające kontenery:
- `rbs-postgres` (PostgreSQL 16) — port `5432`
- `rbs-keycloak` (Keycloak 26) — port `8180`
- `rbs-mailpit` (Mailpit SMTP & Web) — port `1025` (SMTP), `8025` (Web UI)

### 5.1. Domyślne Dane i Konta Testowe (Seed Data)
Podczas startu kontenerów, Keycloak automatycznie importuje plik `keycloak/realm-export.json` (`--import-realm`). W systemie predefiniowane są gotowe konta testowe:

| Login (E-mail) | Hasło | Przypisana Rola | Przeznaczenie |
| :--- | :--- | :---: | :--- |
| `admin@example.com` | `Admin123!` | `ADMIN` | Zarządzanie typami zasobów, zatwierdzanie wniosków, audyt |
| `jan.kowalski@example.com` | `User123!` | `USER` | Podstawowy użytkownik rezerwujący sale i sprzęt |
| `anna.nowak@example.com` | `User123!` | `USER` | Drugi użytkownik (niezbędny do testowania współbieżności i waitlisty) |

---

## 6. Uruchomienie Aplikacji Backendowej (Spring Boot)

Backend uruchamia się przy użyciu wbudowanego wrappera Maven (`mvnw`):

```bash
# Z poziomu katalogu resourceBookingSystem-BE
./mvnw clean spring-boot:run
```

Podczas startu aplikacji:
1. **Flyway** automatycznie wykryje bazę PostgreSQL i zaaplikuje wszystkie migracje schematu (`V1__init.sql` do migracji seed).
2. Rozszerzenie `btree_gist` oraz więzy `EXCLUDE USING gist` zostaną aktywowane w bazie.
3. `springdoc-openapi` udostępni specyfikację API oraz interfejs Swagger UI.
4. Po pomyślnym starcie konsola wyświetli komunikat o uruchomieniu kontekstu Spring Boot na porcie `8080`.

---

## 7. Uruchomienie Aplikacji Klienckiej (Frontend React)

W osobnym terminalu przejdź do katalogu frontendu:

```bash
cd ../resourceBookingSystem-FE

# Instalacja zależności npm
npm install

# Uruchomienie deweloperskiego serwera Vite
npm run dev
```

Aplikacja kliencka wystartuje pod adresem: `http://localhost:5173`.

---

## 8. Dashboard Usług i Przydatne Adresy URL

| Nazwa Usługi / Modułu | Adres URL | Domyślne Dane Logowania | Opis |
| :--- | :--- | :--- | :--- |
| **Aplikacja Kliencka (Frontend)** | `http://localhost:5173` | Dowolne z tabeli kont | Interfejs użytkownika z kalendarzem i wyszukiwarką |
| **Swagger UI (Dokumentacja API)** | `http://localhost:8080/swagger-ui.html` | Logowanie przez Keycloak (`swagger-ui`) | Interaktywna konsola testowa wszystkich endpointów REST |
| **OpenAPI 3 JSON Spec** | `http://localhost:8080/v3/api-docs` | Brak | Surowy plik JSON kontraktu OpenAPI |
| **Konsola Admina Keycloak** | `http://localhost:8180` | `admin` / `admin` | Administracja realmem `reservations`, użytkownikami i sesjami OIDC |
| **Web UI Mailpit (Podgląd E-maili)** | `http://localhost:8025` | Brak | Przeglądarka wiadomości e-mail wysyłanych przez aplikację |
| **Spring Boot Actuator Health** | `http://localhost:8080/actuator/health` | Brak | Status działania aplikacji i połączenia z bazą danych |

---

## 9. Procedura Uruchamiania Testów Automatycznych

### 9.1. Testy Jednostkowe i Integracyjne Backendu (Testcontainers)
Backend posiada zestaw testów uruchamiający rzeczywistą bazę PostgreSQL w tymczasowym kontenerze Docker:

```bash
cd resourceBookingSystem-BE

# Uruchomienie testów jednostkowych
./mvnw test

# Pełna weryfikacja wraz z testami integracyjnymi (wymagany działający Docker)
./mvnw verify
```

### 9.2. Test Współbieżności (Weryfikacja Braku Kolizji)
Kluczowy test projektu weryfikujący odporność na wyścig 20 równoległych wątków:
```bash
./mvnw test -Dtest=ReservationConcurrencyIntegrationTest
```
*Oczekiwany rezultat:* `Tests run: 1, Failures: 0, Errors: 0, Skipped: 0` (dokładnie 1 rezerwacja zapisana w bazie, 19 odrzuconych kodem `409 Conflict`).

### 9.3. Testy Automatyczne E2E (Playwright)
Aby uruchomić testy przeglądarkowe weryfikujące pełne scenariusze użytkownika:

```bash
cd ../resourceBookingSystem-tests

# Instalacja zależności i przeglądarek Playwright
npm install
npx playwright install --with-deps

# Uruchomienie testów E2E w trybie headless
npx playwright test

# Podgląd raportu z testów
npx playwright show-report
```

---

## 10. Uruchamianie i Budowanie Dokumentacji (Retype)

Dokumentacja projektowa w repozytorium `resourceBookingSystem-docs` budowana jest jako statyczna strona przy użyciu generatora **Retype** i automatycznie publikowana na GitHub Pages przy każdym pushu na gałąź `main`.

```bash
cd ../resourceBookingSystem-docs

# Jednorazowa instalacja narzędzia Retype
dotnet tool install --global retypeapp

# Podgląd dokumentacji na żywo (domyślnie http://localhost:5000)
retype watch

# Zbudowanie statycznej paczki produkcyjnej do katalogu .retype/
retype build
```

---

## 11. Rozwiązywanie Typowych Problemów (Troubleshooting FAQ)

### Problem 1: Port `5432` jest zajęty przez lokalną instancję PostgreSQL
- **Objaw:** Błąd Dockera: `Bind for 0.0.0.0:5432 failed: port is already allocated`.
- **Rozwiązanie:** Zatrzymaj lokalną usługę systemową PostgreSQL lub zmień mapowanie portu w `.env` (`POSTGRES_PORT=5433`) i zaktualizuj URL bazy w profilu `dev`.

### Problem 2: Kontener Keycloak nie startuje lub przekracza limit czasu
- **Objaw:** Keycloak restartuje się w pętli.
- **Rozwiązanie:** Keycloak 26 wymaga minimum 1.5 GB wolnej pamięci RAM. Upewnij się, że silnik Dockera ma przydzielone co najmniej 4 GB RAM w ustawieniach *Docker Desktop → Resources*.

### Problem 3: Błąd CORS w konsoli przeglądarki podczas wywołań z React SPA
- **Objaw:** `Access to fetch at 'http://localhost:8080/api/...' has been blocked by CORS policy`.
- **Rozwiązanie:** Sprawdź aktywny profil Spring Boot. Profil `dev` zezwala na żądania z `http://localhost:5173`. Upewnij się, że aplikacja wystartowała z `SPRING_PROFILES_ACTIVE=dev`.

### Problem 4: Błąd `401 Unauthorized` w Swagger UI
- **Objaw:** Po wywołaniu chronionego endpointu Swagger zwraca kod `401`.
- **Rozwiązanie:** W prawym górnym rogu Swagger UI kliknij przycisk **Authorize**, wybierz klienta `swagger-ui` i zaloguj się w oknie dialogowym Keycloak kontem `admin@example.com` lub `jan.kowalski@example.com`.

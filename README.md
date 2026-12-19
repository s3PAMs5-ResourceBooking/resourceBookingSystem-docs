---
label: Strona główna
icon: home
order: 100
---

# Resource Booking System — Dokumentacja Projektowa i Zarządcza

> **Projekt z przedmiotu:** Wprowadzenie do zarządzania projektami deweloperskimi (WDZPD)  
> **Kierunek:** Informatyka, studia stacjonarne I stopnia, semestr 5 (rok akad. 2026/2027)  
> **Specjalność:** Programowanie aplikacji mobilnych i internetowych (PAM) – Grupa: INF3 PAM 2(2)  
> **Uczelnia:** Collegium Witelona Uczelnia Państwowa w Legnicy  
> **Prowadzący laboratorium:** mgr inż. Marcin Tracz  
> **Prowadzący projekt powiązany:** mgr inż. Krzysztof Rewak, mgr inż. Kamil Piech  

---

## 1. Wprowadzenie i cel repozytorium

Niniejsze repozytorium stanowi kompletną dokumentację analityczno-zarządczą oraz techniczną projektu **„System do rezerwacji współdzielonych zasobów i pomieszczeń” (Resource Booking System)**. Dokumentacja została przygotowana zgodnie z wytycznymi karty modułu kształcenia oraz zasadami zaliczenia przedmiotu *Wprowadzenie do zarządzania projektami deweloperskimi*.

Format dokumentacji oparty jest na modularnych plikach Markdown (`.md`) wzbogaconych o diagramy **Mermaid**, budowanych jako statyczna strona internetowa w generatorze **Retype** i publikowanych automatycznie przez **GitHub Pages**:

- **Publiczna strona dokumentacji:** `https://s3pams5-resourcebooking.github.io/resourceBookingSystem-docs/`
- **Konfiguracja generatora:** [`retype.yml`](./retype.yml) oraz workflow CI/CD w `.github/workflows/deploy-docs.yml`

W folderze `archive/` zarchiwizowano pierwotne dokumenty bazowe w formacie PDF, opracowane na wstępnym etapie projektu:
- `archive/Resource Booking System — flow i plan realizacji.pdf`
- `archive/System rezerwacji zasobów — dokumentacja projektowa.pdf`

---

## 2. Mapa i struktura dokumentacji

Poniższa tabela przedstawia mapowanie poszczególnych wymagań zaliczeniowych przedmiotu na dedykowane pliki dokumentacji:

| Sekcja wg Zasad Zaliczenia | Tematyka / Wymaganie | Plik dokumentacji | Kluczowa zawartość |
| :--- | :--- | :--- | :--- |
| **Sekcja A** | **Zespół i role** | [`01_opis_projektu_i_zespol.md`](./01_opis_projektu_i_zespol.md) | Temat, cel, misja i wizja, role w metodyce Scrum (w tym PO, SM, Developers), reorganizacja zespołu, macierz RACI, zasady komunikacji. |
| **Sekcja B** | **Wymagania i stos technologiczny** | [`02_wymagania_i_technologie.md`](./02_wymagania_i_technologie.md) | Wymagania funkcjonalne (F01–F17), niefunkcjonalne (NF01–NF07), uzasadnienie doboru technologii (Java 21, Spring Boot, PostgreSQL, Keycloak, React, Playwright) oraz narzędzi zarządczych. |
| **Sekcja B (ADR)** | **Rejestr Decyzji Architektonicznych** | [`03_rejestr_decyzji_architektonicznych_adr.md`](./03_rejestr_decyzji_architektonicznych_adr.md) | Indeks i zbiór kart MADR w katalogu [`adr/`](./adr/) (ADR-001 do ADR-008): zapobieganie konfliktom rezerwacji, uwierzytelnianie, styl architektoniczny, dynamiczne atrybuty, silnik reguł, kolejka oczekujących, testy E2E, migracje bazy danych. |
| **Sekcja C** | **Event Storming** | [`04_event_storming.md`](./04_event_storming.md) | Dokumentacja sesji warsztatowej Event Stormingu (Miro): zdarzenia domenowe, komendy, reguły biznesowe, widoki odczytowe, agregaty i punkty zapalne (hot-spots). |
| **Sekcja D** | **Product Backlog i User Stories** | [`05_product_backlog_i_user_stories.md`](./05_product_backlog_i_user_stories.md) | Backlog podzielony na 10 epików, kompletne historyjki użytkownika (`US-01`–`US-17`) z kryteriami akceptacji Gherkin, priorytety MoSCoW oraz mapowanie na zadania (`TSK-01`–`TSK-26`). |
| **Sekcja E** | **Estymacja zadań** | [`06_estymacja_zadan.md`](./06_estymacja_zadan.md) | Przebieg sesji Planning Poker, indywidualne estymaty każdego członka zespołu (z podsumowaniem), konsensus w Story Points i orientacyjne przeliczenie nakładu pracy. |
| **Sekcja F** | **Sprinty i Retrospekcje SCRUM** | [`07_sprinty_i_retrospekcje.md`](./07_sprinty_i_retrospekcje.md) | Harmonogram 5 sprintów dwutygodniowych, realizacja zadań (GitHub Issues/Projects), wykres Burndown, raporty z Retrospekcji po każdym sprincie. |
| **Sekcja G** | **Dokumentacja techniczna i architektura** | [`08_dokumentacja_techniczna_i_architektura.md`](./08_dokumentacja_techniczna_i_architektura.md) | Diagramy C4, architektura backendu, frontendu i testów, model bazy danych ERD (11 tabel), algorytmy współbieżności, specyfikacja API, bezpieczeństwo RBAC i powiązanie z ADR. |
| **Sekcja G (Instrukcje)** | **Developer Onboarding & Setup** | [`09_instrukcja_uruchomienia_i_onboarding.md`](./09_instrukcja_uruchomienia_i_onboarding.md) | Kompletny poradnik wdrożeniowy dla nowego programisty: Docker Compose, `.env` (BE i FE), migracje Flyway, seed danych, uruchamianie testów, budowanie dokumentacji i troubleshooting. |

---

## 3. Ekosystem repozytoriów projektu

Projekt realizowany jest w modelu wielorepozytoryjnym (multi-repo) w ramach organizacji GitHub:

```
s3PAMs5-ResourceBooking/
├── resourceBookingSystem-BE    -> Backend: Java 21, Spring Boot, PostgreSQL, Keycloak
├── resourceBookingSystem-FE    -> Frontend: React 18, Vite, Material-UI, TanStack Query
├── resourceBookingSystem-tests -> Testy automatyczne E2E & API: TypeScript, Playwright, Allure
└── resourceBookingSystem-docs  -> Niniejsza dokumentacja projektowa i zarządcza
```

- **Backend:** [resourceBookingSystem-BE](https://github.com/s3PAMs5-ResourceBooking/resourceBookingSystem-BE)
- **Frontend:** [resourceBookingSystem-FE](https://github.com/s3PAMs5-ResourceBooking/resourceBookingSystem-FE)
- **Testy E2E:** [resourceBookingSystem-tests](https://github.com/s3PAMs5-ResourceBooking/resourceBookingSystem-tests)
- **Tablica Scrum (GitHub Projects):** [Resource Booking System — Project #3](https://github.com/orgs/s3PAMs5-ResourceBooking/projects/3/views/1)
- **Tablica Event Storming (Miro):** [Resource Booking System — Miro Board](https://miro.com/app/board/uXjVEBVotyY=/?share_link_id=225558502612)
- **Projekt UI Figma:** Dostępny poprzez odnośnik w repozytorium frontendowym

---

## 4. Kluczowe parametry zarządcze projektu

```mermaid
mindmap
  root((Resource Booking System))
    Metodyka
      Scrum / Agile
      Sprinty 2-tygodniowe
      Planning Poker
      Retrospekcje po każdym sprincie
    Architektura
      Modularny monolit Spring Boot 3.5+
      PostgreSQL 16 + Flyway
      Keycloak 26 OIDC/OAuth2
      React 18 SPA + Vite
    Główne Wyzwania
      Gwarancja braku kolizji rezerwacji
      Exclusion Constraint w bazie
      Współbieżność SKIP LOCKED
      Zarządzanie zmianą personalną w zespole
```

---

## 5. Podsumowanie statusu projektu

Projekt realizowany jest w zaplanowanym cyklu 5 sprintów (od października 2026 r. do stycznia 2027 r.). Według stanu na **19.12.2026 r.** (zgodnie z [GitHub Projects #3](https://github.com/orgs/s3PAMs5-ResourceBooking/projects/3/views/1)) ukończono **10 zadań (`68 SP` — kluczowy rdzeń backendowy, Keycloak, `EXCLUDE USING gist` i test współbieżności)**, **9 zadań (`55 SP`)** znajduje się aktywnie w realizacji (`In Progress`), a **7 zadań (`39 SP`)** oczekuje w kolejce `Todo` na końcową fazę integracji w Sprincie 5. Cała dokumentacja zarządcza i techniczna jest utrzymywana i publikowana automatycznie jako publiczna strona statyczna.

### Lokalne uruchomienie strony dokumentacji (Retype)
```bash
# Jednorazowa instalacja narzędzia Retype (.NET global tool)
dotnet tool install --global retypeapp

# Uruchomienie podglądu na żywo z katalogu repozytorium
retype watch
```

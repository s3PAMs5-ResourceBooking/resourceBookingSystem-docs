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

Format dokumentacji oparty jest na modularnych plikach Markdown (`.md`) wzbogaconych o diagramy **Mermaid**, co umożliwia jej bezpośrednie renderowanie w środowiskach statycznych generatorów stron (np. Docusaurus, VitePress, Retype, Astro) oraz w systemach kontroli wersji (GitHub / GitLab).

W folderze znajdują się również oryginalne dokumenty bazowe w formacie PDF, opracowane na wstępnym etapie projektu:
- [`Resource Booking System — flow i plan realizacji.pdf`](./Resource%20Booking%20System%20%E2%80%94%20flow%20i%20plan%20realizacji.pdf)
- [`System rezerwacji zasobów — dokumentacja projektowa.pdf`](./System%20rezerwacji%20zasob%C3%B3w%20%E2%80%94%20dokumentacja%20projektowa.pdf)

---

## 2. Mapa i struktura dokumentacji

Poniższa tabela przedstawia mapowanie poszczególnych wymagań zaliczeniowych przedmiotu na dedykowane pliki dokumentacji:

| Sekcja wg Zasad Zaliczenia | Tematyka / Wymaganie | Plik dokumentacji | Kluczowa zawartość |
| :--- | :--- | :--- | :--- |
| **Sekcja A** | **Zespół i role** | [`01_opis_projektu_i_zespol.md`](./01_opis_projektu_i_zespol.md) | Temat, cel, misja i wizja, role w metodyce zwinnej, aktualizacja składu (odejście E. Kmiecik, przejęcie PM przez P. Kotwicę), macierz RACI, zasady komunikacji. |
| **Sekcja B** | **Wymagania i stos technologiczny** | [`02_wymagania_i_technologie.md`](./02_wymagania_i_technologie.md) | Wymagania funkcjonalne (F01–F16), niefunkcjonalne (NF01–NF10), szczegółowe uzasadnienie doboru technologii (Java 21, Spring Boot, PostgreSQL, Keycloak, React, Playwright). |
| **Sekcja B (ADR)** | **Rejestr Decyzji Architektonicznych** | [`03_rejestr_decyzji_architektonicznych_adr.md`](./03_rejestr_decyzji_architektonicznych_adr.md) | Indeks i zbiór kart MADR w katalogu [`adr/`](./adr/) (ADR-001 do ADR-008): m.in. zapobieganie konfliktom rezerwacji, strategia uwierzytelniania i tożsamości, styl architektoniczny, dynamiczne atrybuty, silnik reguł, kolejka oczekujących, testy E2E, wersjonowanie bazy danych. |
| **Sekcja C** | **Event Storming** | [`04_event_storming.md`](./04_event_storming.md) | Dokumentacja sesji warsztatowej Event Stormingu: zdarzenia domenowe, komendy, reguły biznesowe, widoki odczytowe, agregaty i punkty zapalne (hot-spots). |
| **Sekcja D** | **Product Backlog i User Stories** | [`05_product_backlog_i_user_stories.md`](./05_product_backlog_i_user_stories.md) | Backlog podzielony na 10 epików, szczegółowe historyjki użytkownika (User Stories) z kryteriami akceptacji w notacji Gherkin (Given-When-Then), priorytety MoSCoW. |
| **Sekcja E** | **Estymacja zadań** | [`06_estymacja_zadan.md`](./06_estymacja_zadan.md) | Przebieg sesji Planning Poker, indywidualne estymaty każdego członka zespołu, konsensus w Story Points, przeliczenie na godziny i bufor ryzyka. |
| **Sekcja F** | **Sprinty i Retrospekcje SCRUM** | [`07_sprinty_i_retrospekcje.md`](./07_sprinty_i_retrospekcje.md) | Harmonogram 5 sprintów dwutygodniowych, realizacja zadań (GitHub Issues), metryki spalonego wysiłku (burndown), szczegółowe raporty z Retrospekcji (w tym zarządzanie kryzysem personalnym). |
| **Sekcja G** | **Dokumentacja techniczna i architektura** | [`08_dokumentacja_techniczna_i_architektura.md`](./08_dokumentacja_techniczna_i_architektura.md) | Diagramy C4 (kontekst, kontenery, komponenty), model bazy danych ERD (11 tabel), algorytmy współbieżności, specyfikacja API i bezpieczeństwo RBAC. |
| **Sekcja G (Instrukcje)** | **Developer Onboarding & Setup** | [`09_instrukcja_uruchomienia_i_onboarding.md`](./09_instrukcja_uruchomienia_i_onboarding.md) | Kompletny poradnik wdrożeniowy dla nowego programisty: docker compose, zmienne środowiskowe, migracje Flyway, seed danych, uruchamianie testów i troubleshooting. |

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

- **Backend:** `https://github.com/s3PAMs5-ResourceBooking/resourceBookingSystem-BE.git`
- **Frontend:** `https://github.com/s3PAMs5-ResourceBooking/resourceBookingSystem-FE.git`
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

Projekt został pomyślnie zrealizowany w zaplanowanym czasie 5 sprintów (od października 2026 r. do stycznia 2027 r.). Pomimo kryzysu organizacyjnego na początku projektu (odejście pierwotnego Project Managera), zespół pod nowym przywództwem dokonał płynnej reallokacji zadań, zabezpieczył 100% kluczowych założeń funkcjonalnych i dostarczył w pełni przetestowane oprogramowanie klasy enterprise wraz z kompletną dokumentacją techniczną i wdrożeniową.

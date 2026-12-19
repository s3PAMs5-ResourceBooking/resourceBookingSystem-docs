---
label: 03. Rejestr decyzji (ADR)
icon: book
order: 70
---

# 03. Rejestr Decyzji Architektonicznych (ADR) — Indeks

> **Wymaganie zaliczeniowe:** B (ADR) — Prowadzenie rejestru decyzji architektonicznych (ADR — Architecture Decision Records) dokumentującego kluczowe wybory techniczne, ich motywacje, alternatywy i konsekwencje.

---

## 1. Wprowadzenie do Rejestru ADR

Rejestr Decyzji Architektonicznych (*Architecture Decision Records*) stanowi sformalizowany zbiór kluczowych wyborów inżynierskich i technologicznych podjętych przez zespół projektowy w trakcie tworzenia **Resource Booking System**. 

Dokumentacja prowadzona jest zgodnie ze standardem **MADR (Markdown Architectural Decision Records)**. Zgodnie z najlepszymi praktykami inżynierii oprogramowania, **tytuły i identyfikatory decyzji definiują rozwiązywany problem lub obszar decyzyjny**, a nie z góry przyjęte rozwiązanie.

Główne cele rejestru ADR:
- utrwalenie pamięci architektonicznej projektu i założeń stojących za wyborami technicznymi,
- transparentna ewaluacja rozważanych alternatyw w oparciu o zdefiniowane czynniki decyzyjne (*Decision Drivers*),
- wsparcie procesu wdrożenia (*onboardingu*) nowych członków zespołu deweloperskiego.

Każda decyzja architektoniczna posiada dedykowany dokument w katalogu [`adr/`](./adr/) zawierający sekcje: *Status, Data, Kontekst i problem, Czynniki decyzyjne, Rozważane opcje (wraz z zaletami i wadami), Uzasadnienie wyboru* oraz *Konsekwencje*.

---

## 2. Główny Indeks Decyzji Architektonicznych

Poniższa tabela stanowi centralny spis treści wszystkich podjętych decyzji architektonicznych wraz z bezpośrednimi odnośnikami do ich szczegółowych kart:

| Identyfikator | Obszar Decyzyjny / Problem | Data | Status | Kategoria | Wybrana Opcja Technologiczna |
| :---: | :--- | :---: | :---: | :--- | :--- |
| [**ADR-001**](./adr/ADR-001-zapobieganie-konfliktom-rezerwacji.md) | **Zapobieganie konfliktom i kolizjom rezerwacji współbieżnych** | 2026-10-08 | Zaakceptowana | Baza Danych / Współbieżność | Więzy wykluczenia PostgreSQL 16 `EXCLUDE USING gist` na typie zakresowym `tstzrange` (rozszerzenie `btree_gist`). |
| [**ADR-002**](./adr/ADR-002-uwierzytelnianie-i-autoryzacja.md) | **Strategia uwierzytelniania, autoryzacji i zarządzania tożsamością** | 2026-10-10 | Zaakceptowana | Bezpieczeństwo / IAM | Dedykowany serwer Keycloak 26 (OIDC/OAuth2), bezstanowy Resource Server JWT w Spring Boot oraz PKCE w React SPA. |
| [**ADR-003**](./adr/ADR-003-styl-architektoniczny-systemu.md) | **Dobór stylu architektonicznego systemu backendowego** | 2026-10-12 | Zaakceptowana | Architektura Systemu | Architektura modularnego monolitu (*Modular Monolith*) z wertykalnym podziałem na pakiety domenowe i zdarzeniami Spring Events. |
| [**ADR-004**](./adr/ADR-004-model-przechowywania-atrybutow-zasobow.md) | **Model przechowywania i walidacji dynamicznych atrybutów zasobów** | 2026-10-15 | Zaakceptowana | Baza Danych / Modelowanie | Hybrydowy model relacyjno-dokumentowy: kolumny `JSONB` na schemat i wartości cech z walidacją w `AttributeValidator`. |
| [**ADR-005**](./adr/ADR-005-obsluga-regul-i-polityk-rezerwacji.md) | **Architektura silnika reguł i polityk walidacji rezerwacji** | 2026-10-18 | Zaakceptowana | Wzorce Projektowe / Walidacja | Wzorzec projektowy Strategia (*Strategy Pattern*): interfejs `ReservationRule` orkiestrowany przez Spring Dependency Injection. |
| [**ADR-006**](./adr/ADR-006-mechanizm-kolejki-oczekujacych.md) | **Mechanizm obsługi kolejki oczekujących (Waitlist) i asynchronicznych powiadomień** | 2026-10-22 | Zaakceptowana | Współbieżność / Zdarzenia | Asynchroniczna obsługa zdarzenia `SlotReleasedEvent` (`AFTER_COMMIT`) z bezpieczną blokadą wierszy `FOR UPDATE SKIP LOCKED`. |
| [**ADR-007**](./adr/ADR-007-strategia-i-narzedzie-testow-e2e.md) | **Strategia i dobór narzędzia do automatycznych testów End-to-End (E2E)** | 2026-10-25 | Zaakceptowana | Zapewnienie Jakości (QA) | Framework Playwright (TypeScript) z wbudowanym mechanizmem *auto-waiting*, obsługą cross-domain OIDC i raportami Allure. |
| [**ADR-008**](./adr/ADR-008-wersjonowanie-i-migracje-bazy-danych.md) | **Strategia wersjonowania i migracji schematu relacyjnej bazy danych** | 2026-10-28 | Zaakceptowana | DevOps / Baza Danych | Ścisłe wersjonowanie schematu w niemutowalnych skryptach SQL Flyway (`V<n>__opis.sql`) z blokadą `ddl-auto=validate`. |

---

## 3. Procedura Wnioskowania i Cykl Życia Decyzji (ADR Lifecycle)

Każda modyfikacja architektury lub dodanie nowej decyzji podlega ustrukturyzowanemu procesowi:
1. **Propozycja (*Proposed*):** Zgłoszenie nowego pliku `ADR-XXX-obszar-decyzyjny.md` w gałęzi `feature/` przez członka zespołu.
2. **Przegląd i Dyskusja (*In Review*):** Weryfikacja na sesji Sprint Planning lub spotkaniu architektonicznym z udziałem Architekta (Artur Malinowski) i Project Managera (Przemysław Kotwica).
3. **Zatwierdzenie (*Accepted*):** Włączenie do głównego rejestru po formalnej akceptacji w procesie Code Review.
4. **Zastąpienie (*Superseded*):** W przypadku redefinicji decyzji, poprzedni wpis zyskuje status *Superseded* ze wskazaniem nowego dokumentu nadrzędnego.

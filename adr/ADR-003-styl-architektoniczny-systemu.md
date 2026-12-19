---
label: ADR-003 Styl architektoniczny
order: 60
---

# ADR-003: Dobór stylu architektonicznego systemu backendowego

- **Status:** Zaakceptowana (*Accepted*)
- **Data:** 2026-10-12
- **Autorzy:** Artur Malinowski (Architekt / Lead Backend), Przemysław Kotwica (PM / QA Lead)
- **Kategoria:** Architektura Systemu / Styl Architektoniczny

[← Powrót do Rejestru Decyzji Architektonicznych](../03_rejestr_decyzji_architektonicznych_adr.md)

---

## 1. Kontekst i Problem

Projekt **Resource Booking System** obejmuje szereg zróżnicowanych dziedzin funkcjonalnych:
- katalog typów i zasobów,
- silnik rezerwacji i obsługa serii cyklicznych,
- silnik reguł biznesowych i zatwierdzania wniosków,
- asynchroniczna kolejka oczekujących (Waitlist),
- system powiadomień wewnętrznych i e-mail,
- moduł analityki, statystyk oraz audytu operacji.

Zespół musiał podjąć fundamentalną decyzję dotyczącą dekompozycji systemu: czy rozproszyć funkcjonalności na autonomiczne mikrousługi (np. `resource-service`, `booking-service`, `notification-service`), czy zbudować monolityczną aplikację backendową, a jeśli tak — w jakim wzorcu organizacji kodu źródłowego.

---

## 2. Czynniki Decyzyjne (Decision Drivers)

1. **Złożoność operacyjna i wdrożeniowa:** Środowisko musi być bezproblemowo uruchamiane przez każdego studenta i oceniającego za pomocą pojedynczego polecenia `docker compose up`.
2. **Spójność transakcyjna (ACID):** Operacje rezerwacji zasobów i serii cyklicznych wymagają ścisłych gwarancji atomowości („wszystko albo nic”), co w systemach rozproszonych wymaga skomplikowanych wzorców (np. Saga, 2-Phase Commit).
3. **Pojemność zespołu (Team Capacity):** Zespół liczy 3 osoby (po odejściu pierwotnego PM), co narzuca maksymalizację czasu poświęcanego na logikę biznesową zamiast na infrastrukturę sieciową.
4. **Izolacja domenowa i unikanie konfliktów w Git:** Możliwość równoległego rozwijania poszczególnych modułów przez członków zespołu bez nieustannych konfliktów podczas scalania gałęzi (*merge conflicts*).

---

## 3. Rozważane Opcje

### Opcja 1: Architektura mikroserwisowa (Microservices Architecture)
Rozbicie systemu na 4–5 niezależnych serwisów Spring Boot komunikujących się przez REST/gRPC oraz brokera wiadomości (np. RabbitMQ/Kafka).
- **Zalety:**
  - Niezależne wdrażanie i skalowanie poszczególnych modułów.
  - Ścisła izolacja bazodanowa każdego mikroserwisu.
- **Wady:**
  - Drastyczny wzrost złożoności infrastruktury: konieczność wdrożenia API Gateway, Service Registry (Eureka/Consul), Distributed Tracing i brokera kolejek.
  - Bardzo trudne utrzymanie spójności transakcyjnej przy tworzeniu rezerwacji cyklicznych i kolejki oczekujących.
  - Zapotrzebowanie na pamięć RAM przekraczające możliwości typowych stacji deweloperskich (każda usługa JVM to min. 500 MB RAM).

### Opcja 2: Klasyczny monolit warstwowy (Layered Monolith / N-Tier)
Jedna aplikacja ze wspólnymi pakietami horyzontalnymi: `controllers`, `services`, `repositories`, `entities`.
- **Zalety:**
  - Bardzo prosty start projektu i powszechna znajomość wzorca.
- **Wady:**
  - Szybka degradacja architektury do tzw. „wielkiej kuli błota” (*Big Ball of Mud*) — brak wyraźnych granic domenowych.
  - Duże ryzyko konfliktów w repozytorium Git przy jednoczesnej edycji tych samych pakietów przez 3 deweloperów.
  - Trudność w testowaniu wyizolowanych wycinków logiki.

### Opcja 3: Architektura modularnego monolitu (Modular Monolith)
Jednolity proces wykonawczy (pojedynczy plik `.jar`), w którym kod podzielony jest wertykalnie na wyizolowane pakiety domenowe (`resource`, `reservation`, `waitlist`, `notification`, `stats`, `user`).
- **Zalety:**
  - **Prostota operacyjna:** Pojedynczy kontener backendowy w Docker Compose, jedna wspólna baza PostgreSQL.
  - **Natywne transakcje ACID:** Baza relacyjna gwarantuje atomowość operacji rezerwacji i serii bez narzutu na transakcje rozproszone.
  - **Wyraźne granice modułów:** Każdy pakiet domenowy posiada własne kontrolery, serwisy, DTO i repozytoria.
  - **Komunikacja zdarzeniowa wewnątrz procesu:** Luźne powiązanie modułów realizowane za pośrednictwem asynchronicznych zdarzeń Spring Application Events (`@TransactionalEventListener`).
  - **Łatwość ewentualnej przyszłej migracji:** Wyraźnie wydzielone moduły można w przyszłości łatwo wyekstrahować do mikroserwisów, jeśli zajdzie taka potrzeba biznesowa.
- **Wady:**
  - Wymaga dyscypliny programistycznej, aby nie tworzyć niekontrolowanych powiązań skrośnych i zależności cyklicznych pomiędzy modułami.

---

## 4. Uzasadnienie Wyboru

Zespół jednomyślnie wybrał **Opcję 3 (Modularny Monolit)**:
- Pozwoliła ona pogodzić rygorystyczne wymagania dotyczące spójności transakcyjnej (kluczowe dla eliminacji kolizji rezerwacji) z ograniczonymi zasobami 3-osobowego zespołu studenckiego.
- Każdy programista otrzymał jasny obszar własności w repozytorium (np. Artur odpowiadał za moduł `reservation` i bazę, Agnieszka za `resource` i frontend, Przemysław za testy integracyjne i analitykę), co całkowicie wyeliminowało konflikty w gicie.
- Całe środowisko produkcyjne i testowe startuje w kilkanaście sekund, zużywając ułamek zasobów wymaganych przez architekturę mikroserwisową.

---

## 5. Konsekwencje Decyzji

### Pozytywne
- **Deterministyczne wdrożenie:** Prosty pipeline CI/CD w GitHub Actions (`./mvnw clean verify`).
- **Zerowy narzut sieciowy:** Komunikacja pomiędzy modułami wewnątrz tej samej pamięci JVM eliminuje latencję sieciową i problem serializacji JSON przy wywołaniach wewnętrznych.
- **Wysoka ergonomia deweloperska:** Błyskawiczny czas restartu i łatwe debugowanie w środowisku IDE bez konieczności uruchamiania wielu procesów.

### Negatywne / Kompromisy
- **Współdzielenie bazy danych:** Wszystkie moduły korzystają ze wspólnego schematu bazy danych `reservations`, co wymaga rygorystycznego zarządzania migracjami Flyway.

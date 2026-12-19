---
label: ADR-002 Uwierzytelnianie (Keycloak)
order: 70
---

# ADR-002: Strategia uwierzytelniania, autoryzacji i zarządzania tożsamością

- **Status:** Zaakceptowana (*Accepted*)
- **Data:** 2026-10-10
- **Autorzy:** Artur Malinowski (Architekt), Agnieszka Piotrowska (Fullstack)
- **Kategoria:** Bezpieczeństwo / Zarządzanie Tożsamością i Dostępem (IAM)

[← Powrót do Rejestru Decyzji Architektonicznych](../03_rejestr_decyzji_architektonicznych_adr.md)

---

## 1. Kontekst i Problem

System rezerwacji zasobów wymaga rygorystycznego systemu kontroli dostępu (**F01, F15, NF01**). Wymagania formalne obejmują:
- bezpieczne logowanie hasłem z procedurą weryfikacji adresu e-mail,
- uwierzytelnianie federacyjne za pośrednictwem zewnętrznych dostawców tożsamości (**Google OAuth2**, **GitHub OAuth2**),
- kontrolę dostępu opartą na rolach (**RBAC**: role `USER`, `ADMIN`),
- hierarchiczne grupy użytkowników (np. `/kadra`, `/studenci`) decydujące o dostępie do określonych kategorii zasobów,
- pełną separację aplikacji klienckiej (React SPA) od backendu (REST API).

Przechowywanie skrótów haseł bezpośrednio w bazie aplikacji nakłada ogromną odpowiedzialność za bezpieczeństwo kryptograficzne (solenie, haszowanie Argon2/BCrypt, zapobieganie atakom brute-force, obsługa tokenów resetu hasła). Zespół stanął przed wyborem architektury modułu tożsamości.

---

## 2. Czynniki Decyzyjne (Decision Drivers)

1. **Standardy bezpieczeństwa i Zero-Knowledge:** Dążenie do tego, aby aplikacja backendowa nie miała w ogóle styczności z surowymi hasłami użytkowników ani ich skrótami w bazie relacyjnej.
2. **Wsparcie dla federacji tożsamości:** Bezproblemowa integracja z logowaniem przez Google i GitHub bez konieczności manualnej obsługi protokołów OAuth2 w kodzie kontrolerów.
3. **Czas i zasoby zespołu:** Ograniczony czas trwania semestru i 3-osobowy skład zespołu wykluczają pisanie od zera zaawansowanego silnika IAM.
4. **Możliwość uruchomienia offline / w laboratorium:** Środowisko musi w 100% startować lokalnie w kontenerach Docker Compose bez konieczności opłacania komercyjnych subskrypcji chmurowych.

---

## 3. Rozważane Opcje

### Opcja 1: Autorski moduł Spring Security z bazą użytkowników w PostgreSQL
Zaimplementowanie tabeli `users`, `roles`, serwisów logowania, generowania tokenów JWT i kontrolerów `/api/auth/**` bezpośrednio w kodzie aplikacji Spring Boot.
- **Zalety:**
  - Brak dodatkowych kontenerów i usług w środowisku uruchomieniowym.
  - Wszystkie dane użytkowników w jednej bazie relacyjnej.
- **Wady:**
  - Bardzo duży nakład pracy programistycznej (szacowany na min. 40–50 godzin).
  - Wysokie ryzyko popełnienia błędów implementacyjnych w mechanizmach weryfikacji tokenów, resetu haseł i ochrony przed atakami typu CSRF/CORS.
  - Skomplikowana integracja zewnętrznych bibliotek klienckich Google i GitHub OAuth2.

### Opcja 2: Zewnętrzna komercyjna platforma tożsamości w chmurze (Auth0 / Okta / Firebase)
Wykorzystanie gotowego dostawcy Identity-as-a-Service (IDaaS).
- **Zalety:**
  - Gotowe, wysoce bezpieczne panele logowania i integracje społecznościowe.
  - Zerowy narzut na utrzymanie infrastruktury.
- **Wady:**
  - Zależność od zewnętrznego serwisu SaaS i połączenia z Internetem (problematyczne w niektórych środowiskach laboratoryjnych uczelni).
  - Ograniczenia darmowych planów oraz konieczność podawania danych kart płatniczych.

### Opcja 3: Dedykowany serwer tożsamości Keycloak 26 (Quarkus) + bezstanowy Resource Server
Uruchomienie serwera Keycloak w osobnym kontenerze Docker i skonfigurowanie backendu Spring Boot wyłącznie jako bezstanowego **OAuth2 Resource Servera**.
- **Zalety:**
  - Rozwiązanie open-source klasy enterprise, w pełni zgodne ze standardami OpenID Connect (OIDC) i OAuth 2.0.
  - Wbudowane mechanizmy: weryfikacja e-mail, logowanie Google/GitHub, 2FA, zarządzanie rolami i grupami.
  - Backend Spring Boot jest całkowicie bezstanowy — weryfikuje tokeny JWT za pomocą kluczy asymetrycznych z endpointu JWKS Keycloaka (`spring-boot-starter-oauth2-resource-server`).
  - Frontend SPA komunikuje się bezpośrednio z Keycloakiem przy użyciu bezpiecznego standardu **Authorization Code Flow with PKCE** (`react-oidc-context`).
  - Zgodność z wzorcem *Just-In-Time (JIT) Provisioning* — lokalna tabela `app_user` tworzona jest automatycznie na podstawie claimu `sub` z JWT przy pierwszym żądaniu.
- **Wady:**
  - Kontener Keycloak wymaga minimum 1.5 GB pamięci RAM.
  - Wymóg wersjonowania konfiguracji realmu (`realm-export.json`).

---

## 4. Uzasadnienie Wyboru

Wybrano **Opcję 3 (Keycloak 26)**:
- W odniesieniu do czynnika *bezpieczeństwa*, Opcja 3 całkowicie zdejmuje z zespołu odpowiedzialność za zarządzanie poświadczeniami. Backend nigdy nie widzi haseł, a baza `reservations` nie przechowuje skrótów.
- W odniesieniu do *czasu zespołu*, Keycloak dostarcza od ręki formularze logowania, weryfikację e-mail (przechwytywaną przez Mailpit w środowisku dev) oraz federację Google/GitHub, co pozwoliło zespołowi skupić się w 100% na logice biznesowej rezerwacji.
- Konfiguracja realmu została wyeksportowana do pliku `keycloak/realm-export.json` i jest automatycznie montowana w kontenerze, zapewniając deterministyczne wdrożenie na dowolnej stacji roboczej.

---

## 5. Konsekwencje Decyzji

### Pozytywne
- **Architektura Stateless:** Backend Spring Boot nie utrzymuje sesji HTTP, co umożliwia bezproblemowe horyzontalne skalowanie aplikacji.
- **Bezpieczeństwo na poziomie metod:** Łatwe zabezpieczanie endpointów za pomocą adnotacji Spring Security: `@PreAuthorize("hasRole('ADMIN')")`.
- **Programowa administracja:** Możliwość blokowania użytkowników i zarządzania grupami przez backend za pomocą biblioteki `keycloak-admin-client`.

### Negatywne / Kompromisy
- **Zwiększone zużycie RAM:** Lokalne środowisko deweloperskie wymaga stacji o pamięci min. 8 GB RAM, aby płynnie uruchomić kontenery Keycloak, PostgreSQL, Mailpit i aplikację.
- **Złożoność mockowania w testach:** Testy integracyjne wymagają uruchamiania dedykowanego kontenera Keycloak w Testcontainers lub stosowania atrap tokenów JWT (`SecurityMockMvcRequestPostProcessors.jwt()`).

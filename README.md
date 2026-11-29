# Projekt Autoryzacja — Bot ↔ Użytkownik (prototyp)

Prototyp autoryzacji i bezpieczeństwa interakcji bot–użytkownik na giełdzie kryptowalut.
Wszystko działa lokalnie w przeglądarce (WebCrypto) — bez serwera, bez zależności, bez budowania.

## Pliki

| Plik | Rola |
|---|---|
| `index.html` | Panel zalogowanego użytkownika: sesja, stan MFA, bot, giełda, dziennik zdarzeń |
| `login.html` | Rejestracja w 6 krokach (dane, hasło, e-mail, aplikacja 2FA/TOTP, podsumowanie) + logowanie |
| `Prototyp_autoryzacja.html` | Prototyp techniczny: 7 kart scenariuszy (atak → obrona) + dziennik zdarzeń |
| `Projekt_autoryzacja_klienta3.tex` / `.pdf` | Dokumentacja projektowa (LaTeX + PDF) |

## Uruchomienie

1. Otwórz `index.html` (panel użytkownika) albo `login.html` (rejestracja i logowanie) w Chrome lub Edge.
2. `Prototyp_autoryzacja.html` pokazuje scenariusze ataków i reakcje systemu w jednym pliku.

Nie trzeba nic instalować — pliki HTML są samowystarczalne (wymagany `file://` i WebCrypto, czyli każda
współczesna przeglądarka).

## Co pokrywa prototyp

- hasło chronione PBKDF2-SHA256, drugi czynnik TOTP (kod co 30 s), JWT RS256, rotacja refresh tokenów
  i wykrywanie ponownego użycia starego tokena;
- delegacja uprawnień botowi (RBAC / scopes) + podpis HMAC-SHA256 z nonce i znacznikiem czasu;
- bezpieczniki giełdowe (limit pozycji, dzienny drawdown, poślizg) oraz kill switch;
- kanał real-time: bilet jednorazowy + heartbeat;
- brama: mTLS, whitelista endpointów, rate limit, kradzież bazy = tylko szyfrogramy (AES-GCM, klucz w KMS);
- jednorazowy kod e-mail (ważność 10 min, brak kodu w dzienniku).

## Uwagi

- Argon2id nie jest dostępny w WebCrypto, więc w prototypie hasło chroni PBKDF2-SHA256 (w produkcji: Argon2id).
- Kod źródłowy jest celowo w jednym pliku na widok, żeby prototyp dało się otworzyć bez serwera.

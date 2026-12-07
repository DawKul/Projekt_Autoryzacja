# ŚCIĄGA — System autoryzacji bota transakcyjnego

Jednostronicowe streszczenie `Projekt_autoryzacja_klienta3.tex` (rozdziały 1–7).
Liczby i nazwy są przepisane z dokumentu, nie z pamięci.

---

## 1. Trzy podmioty i trzy strefy

| Podmiot | Ma | NIE ma |
|---|---|---|
| **Użytkownik (człowiek)** — `login.html`, `index.html` | hasło, TOTP, kody zapasowe | **klucza giełdy** |
| **Bot (proces 24/7)** | `API_KEY` + `API_SECRET` | **klucza giełdy, prawa wypłat** |
| **Serwer zarządzający** (backend/auth) | klucz giełdowy, KMS/HSM, bezpieczniki | — |

Strefy: **publiczna** (niezaufana) → **brama sieciowa** (jedyne przejście) → **strefa wewnętrzna**
(serwer, OIDC, baza, KMS/HSM, audyt) → **giełda** (zewnętrzna).
Zasada nadrzędna: *bot nie ufa użytkownikowi, użytkownik nie ufa botowi, oba ufają tylko serwerowi.*

```
 CZŁOWIEK ─┐  HTTPS/TLS1.3+pinning (hasło, TOTP, ciasteczko RT)
           ├──────────────►  B R A M A  (A→B→C→D)  ──mTLS──►  STREFA WEWNĘTRZNA
 BOT ──────┘  HTTPS + podpis HMAC (klucz, ts, nonce)              │ serwer, OIDC, baza,
                ▲                                                  │ KMS/HSM, audyt
                └───────────── 200 / 4xx ◄── wynik + wpis audytu ──┘
                                                    │ zlecenie kluczem giełdy
                                                    ▼
                                              GIEŁDA (bez prawa wypłat)
```

**Kto z kim rozmawia i co idzie przez łącze:**

| Interakcja | Kanał | Co przechodzi | Co jest sprawdzane |
|---|---|---|---|
| człowiek → brama | HTTPS, TLS 1.3 + pinning | hasło, kod TOTP, ciasteczko RT | A–D (rate limit, sesja, zakres) |
| bot → brama | HTTPS + podpis HMAC | klucz, `ts`, `nonce`, treść żądania | A–D, potem HMAC |
| brama → serwer | **mTLS x.509** (`gw-01` ↔ `auth-02`/`risk-03`) | to samo żądanie | certyfikat wystawiony przez zaufane CA |
| serwer ↔ KMS/HSM | wywołanie wewnętrzne | `unwrap` sekretu HMAC i DEK | **KEK nigdy nie wychodzi** |
| serwer ↔ baza | wewnętrzne | skróty, koperty, `sid`, rodziny RT | brak sekretów jawnych |
| serwer → giełda | HTTPS + klucz giełdowy | gotowe zlecenie | najpierw safety rails, na końcu giełda |
| serwer → dziennik audytu | dopisywanie | czas, treść, kategoria | tylko do odczytu, bez sekretów |
| serwer → bot | kanał RT (tylko odczyt) | notowania, potwierdzenia, heartbeat | bilet jednorazowy + puls |

---

## 2. Łańcuch kontroli — kolejność jest sztywna

**Brama (na każdym żądaniu, przed warstwą aplikacji):**

| | Kontrola | Porażka |
|---|---|---|
| **A** | rate limit — okno przesuwne, **12 żądań / 10 s** na klucz | `429` + `Retry-After: 10 s` |
| **B** | JWT **RS256**: podpis, `exp`, `sid` na denyliscie | `401` |
| **C** | zakres `scope` wymagany przez operację | `403` (+ lista posiadanych) |
| **D** | whitelista **6 endpointów** i metod | `404` (nie ujawnia istnienia API) |

Whitelista: `GET /market/price`, `GET /market/candles`, `POST /orders`, `DELETE /orders`,
`GET /account/balance`, `POST /rt/ticket`.

**Serwer zarządzający (po bramie):**
`E` odszyfrowanie sekretu HMAC z KMS (tylko RAM) → `F` weryfikacja podpisu (dane kanonizowane,
klucze sortowane) → `G` świeżość `timestamp` (**> 5 s → `400`**) i nonce (pamiętany 5 min,
powtórka → `401`) → `H` **safety rails** → podpis zlecenia kluczem giełdy → giełda.

**Bezpieczniki (H), wartości domyślne:** max pozycja **25 %** kapitału, dzienny drawdown **3 %**,
tolerancja poślizgu **0,5 %**, dozwolone pary **BTC/USDT, ETH/USDT, SOL/USDT**.
Kill switch: unieważnia tokeny i klucze bota, zrywa kanał RT, anuluje zlecenia — **sesja użytkownika zostaje**.

---

## 3. Tożsamość — co jest czym

- **Hasło:** przeglądarka liczy **PBKDF2-SHA256, 150 000 iteracji + sól 16 B**; hasło nie opuszcza urządzenia. (Dokumentacja mówi Argon2id — WebCrypto go nie ma. Min. **12 znaków**, 4 klasy.)
- **2FA:** TOTP 6 cyfr / 30 s, okno **±30 s**; Passkey = **ECDSA P-256**; 2FA można **świadomie pominąć** → trwały stan „2FA: nieaktywne (pominięte)”.
- **E-mail:** kod 6 cyfr, **10 min**, jednorazowy, **3 próby**, nowa wiadomość unieważnia poprzedni.
- **Kody zapasowe:** **10** szt., w bazie **tylko SHA-256**.
- **Blokada:** 3 nieudane logowania → **30 s** (licznik per e-mail).
- **Access Token:** JWT, **RS256**, `sid` + rola + `scope`, TTL **10 min**.
- **Refresh Token:** **24 B**, ciasteczko **HttpOnly + Secure**, **rotacja przy każdym użyciu**; użycie starego RT = kradzież → cała rodzina sesji na denylistę, wylogowanie wszystkich urządzeń.
- **Denylist `sid`** sprawdzany przy każdym żądaniu; `sid` trafia tam przy wylogowaniu, cofnięciu botowi dostępu i kill switchu.

---

## 4. Bot — poświadczenia i podpis

- `API_KEY` = `bk_live_…` (6 losowych bajtów hex), `API_SECRET` = **32 losowe bajty**.
- Sekret **nigdy nie leci przez sieć** — w bazie tylko **SHA-256** (do porównania) + **koperta** (do weryfikacji podpisu).
- Podpis **HMAC-SHA256** po: klucz + metoda + ścieżka + body + `timestamp` + `nonce`.
- Odnowienie tokenu bota = **podpisane żądanie HMAC** (przechwycenie ruchu nie wystarcza).

---

## 5. Klucze giełdowe — envelope encryption

```
klucz giełdowy --AES-256-GCM(DEK, IV 12 B)--> szyfrogram
DEK            --AES-256-GCM(KEK, IV 12 B)--> owinięty DEK
```
- W bazie **4 pola**: IV szyfrogramu, szyfrogram, IV klucza owiniętego, owinięty DEK. **Nigdy** jawny klucz ani jawny DEK.
- **KEK nie opuszcza KMS/HSM** (w prototypie: nieeksportowalny klucz AES-GCM przeglądarki; docelowo AWS KMS / Vault).
- Odszyfrowanie **tylko w RAM procesu handlowego** na czas podpisania jednego zlecenia; rotacja DEK bez zmiany klucza giełdowego.

---

## 6. Real-time (WebSockets / gRPC)

- **Bilet jednorazowy:** 12 B, ważny **8 s**, wiązany z `sid`; drugie użycie odrzucone.
- **Heartbeat co 5 s**; przed każdym pulsem cicha reautoryzacja HMAC; nieudana → kanał zamknięty.
- **Kanał tylko do odczytu** — zlecenia zawsze przez bramę REST, więc przejęcie kanału nie omija limitów ani zakresów.

---

## 7. Sekrety w spoczynku — kto co trzyma

| Gdzie | Co leży |
|---|---|
| **Przeglądarka** | AT (JWT) w pamięci karty · RT w ciasteczku HttpOnly/Secure · sekret TOTP w telefonie |
| **Baza** | hasło = PBKDF2 + sól · sekret HMAC = SHA-256 + koperta · klucz giełdowy = koperta · kody zapasowe = SHA-256 · sesje = `sid` + rodziny RT |
| **KMS/HSM** | **KEK** (nieeksportowalny) — nigdy nie opuszcza strefy wewnętrznej |

**Wniosek:** kopia bazy (dump SQL) daje atakującemu szyfrogramy, skróty i sól — **nie daje** klucza giełdowego ani sekretu HMAC, więc nie pozwala podpisać zlecenia ani wypłacić środków.

---

## 8. Mapa dokumentu

| Rozdz. | Treść | Rysunki |
|---|---|---|
| 1 | model zaufania, topologia, tabela zagrożeń i obron | 1–3 (rozdz. 6) |
| 2 | logowanie (OIDC / Argon2id / TOTP / Passkey), cykl tokenów, **2.3 pierwsza wizyta nowego użytkownika (6 kroków)** | 4 |
| 3 | RBAC / scopes, HMAC, envelope encryption | — |
| 4 | real-time, safety rails + kill switch, dziennik audytu | — |
| 5 | macierz zgodności: **48 wymagań** (32 ui / 13 proto / 3 arch) + 3 extra | — |
| 6 | mapa przepływów | 1, 2, 3 |
| 7 | interfejs aplikacji | 4–9 |

---

## 9. Trzy zdania, które trzeba umieć

1. **Bot nigdy nie ma prawa wypłat** — `funds:withdraw` nie istnieje w jego tokenie, a klucz giełdowy nie ma uprawnień wypłaty. Przejęcie bota = brak możliwości wytransferowania kapitału.
2. **Brama jest jedynym przejściem** i wykonuje A→B→C→D w stałej kolejności, więc żądanie odrzucone na limicie nie zajmuje warstwy aplikacji, a nieistniejący endpoint nie ujawnia się (`404`, nie `403`).
3. **Baza nie zawiera ani jednego jawnego sekretu** — hasła i kody to skróty, reszta to koperty AES-256-GCM, których nie otworzy się bez KEK z KMS/HSM.

---

## 10. Gdzie dokument rozmija się z rzeczywistością (świadomie)

| Dokumentacja | Aplikacja | Dlaczego |
|---|---|---|
| Argon2id | PBKDF2-SHA256 150k | WebCrypto nie ma Argon2id |
| osobne mikroserwisy + mTLS x.509 | jeden plik HTML (`gate()`, `verifyPacket()`, `srvOrder()`, `fill()`) | prototyp; kolejność kontroli zachowana |
| AWS KMS / HashiCorp Vault | nieeksportowalny klucz AES-GCM przeglądarki | ten sam interfejs, brak infrastruktury |
| bot podpisuje zlecenie kluczem giełdy | klucz odszyfrowuje serwer w RAM | bot nie może znać klucza giełdy |


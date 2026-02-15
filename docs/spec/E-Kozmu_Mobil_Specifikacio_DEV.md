# E-Közmű Mobil — Szoftver Specifikáció (Fejlesztői verzió)

> **Verzió:** 1.0 | **Dátum:** 2026. február | **Státusz:** Tervezet
>
> Ez a dokumentum az E-Közmű Mobil alkalmazás teljes specifikációja, fejlesztőcsapatok számára. Tartalmazza az összes képernyő viselkedését, elfogadási kritériumait, negatív ágait és edge case-eit.

---

## Tartalomjegyzék

1. [Bevezetés és üzleti kontextus](#1-bevezetés-és-üzleti-kontextus)
2. [Termék áttekintés](#2-termék-áttekintés)
3. [Képernyő-specifikációk](#3-képernyő-specifikációk)
4. [Navigáció és állapotgép](#4-navigáció-és-állapotgép)
5. [Adatmodellek](#5-adatmodellek)
6. [API specifikáció](#6-api-specifikáció)
7. [Külső integrációk](#7-külső-integrációk)
8. [Offline architektúra](#8-offline-architektúra)
9. [Globális hibakezelés és edge case-ek](#9-globális-hibakezelés-és-edge-case-ek)
10. [Biztonság](#10-biztonság)
11. [Design system](#11-design-system)
12. [Nem-funkcionális követelmények](#12-nem-funkcionális-követelmények)
13. [Üzleti modell](#13-üzleti-modell)
14. [Fejlesztési ütemterv](#14-fejlesztési-ütemterv)
15. [Teszt stratégia](#15-teszt-stratégia)
16. [Kockázatok](#16-kockázatok)
17. [Függelékek](#17-függelékek)

---

## 1. Bevezetés és üzleti kontextus

### 1.1 Mi az E-Közmű Mobil?

Az E-Közmű Mobil a meglévő e-közmű webes rendszer (Lechner Tudásközpont) mobil kiegészítője. A 314/2012. (XI. 8.) Korm. rendelet szerinti közműegyeztetési eljárást teszi elérhetővé mobiltelefonról.

A tervezők, kivitelezők és önkormányzati szakemberek a helyszínen — mobiltelefonról — megtekinthetik a föld alatti közművezetékeket, kérelmet indíthatnak, dokumentumot tölthetnek fel, és fizethetnek. Mindezt offline képességgel is, amihez nincs szükség folyamatos internetkapcsolatra.

### 1.2 Milyen problémát old meg?

Jelenleg a közműegyeztetés kizárólag asztali böngészőből, a Lechner Tudásközpont webes felületén érhető el. A helyszíni munkavégzés során — ahol a legtöbb döntés születik — a felhasználóknak nincs hozzáférésük a közművezetékek adataihoz. Az E-Közmű Mobil ezt oldja meg:

- **Helyszíni hozzáférés:** közműtérkép, AR mód, keresés a terepi munka során
- **Mobil kérelmezés:** teljes egyeztetési workflow indítása telefonról
- **Valós idejű ügykövetés:** push értesítések a nyilatkozatokról és hiánypótlásokról
- **Offline használat:** térképek és adatok elérése internetkapcsolat nélkül is

### 1.3 Kinek készül?

| Felhasználói csoport | Jellemzés | Kulcs funkciók |
|---|---|---|
| Tervezők | Kamarai tervezők (É, G, V jogosítvány), irodai és terepi használat | Kérelem indítás, térkép, AR, hiánypótlás |
| Kivitelezők | Helyszíni építésvezetők, fizikai munkavégzés közben | AR mód, offline térkép, védőtávolság, fotó |
| Önkormányzat | Jegyzői hivatal, hatósági referensek, irodai használat | Ügykövetés, nyilatkozat letöltés, állapotfigyelés |
| Üzemeltetők (jövőbeli) | Közmű szolgáltatók, belső szakemberek | Nyilatkozattétel, hiánypótlás kérés |

### 1.4 Fogalomjegyzék

| Rövidítés | Jelentés |
|---|---|
| HRSZ | Helyrajzi szám — ingatlan-nyilvántartási azonosító |
| NKP | Nagyközépnyomású (gázvezeték kategória) |
| EOV | Egységes Országos Vetületi rendszer (EPSG:23700) — magyar koordináta-rendszer |
| WGS84 | World Geodetic System 1984 (EPSG:4326) — GPS koordináta-rendszer |
| WMS/WMTS | Web Map Service / Web Map Tile Service — térképszolgáltatás |
| DÁP | Digitális Állampolgárság Program — állami azonosítás |
| ÜK+ | Ügyfélkapu+ — magyar állami elektronikus azonosítás |
| AR | Augmented Reality — kiterjesztett valóság |
| SimplePay | OTP SimplePay online fizetési rendszer |
| DXF | Drawing Exchange Format — CAD fájlformátum |

### 1.5 Hivatkozások

- **Wireframe prototípus:** `ekozmu-wireframe-standalone.html` (22 képernyő)
- **Wireframe képernyő térkép:** `docs/WIREFRAME_MAP.md` (képernyő ID → UI elem leltár)
- **Sequence diagramok:** `docs/SEQUENCE_DIAGRAMS.md` (auth, fizetés, hiánypótlás, offline sync, push)
- **Mock adatok:** `fixtures/mock-data.json` (minden modell test fixture-rel)
- **Függőségek:** `docs/DEPENDENCIES.md` (Flutter/Dart + Backend pontos verziók)
- **CEO Prezentáció:** `E-Kozmu_Mobil_CEO_Prezentacio.html`
- **Koncepció:** `E-Kozmu_Mobil_Koncepcio.docx`
- **Jogszabály:** 314/2012. (XI. 8.) Korm. rendelet a közműegyeztetési eljárásról

---

## 2. Termék áttekintés

### 2.1 Platform és technológia

Az alkalmazás Flutter keretrendszerrel készül (egyetlen kódbázis iOS és Android-ra). A projektet Feature-first + Cubit (flutter_bloc) architektúrával, Freezed modellekkel, GoRouter navigációval és Dio hálózati réteggel kell fejleszteni.

- **Minimum iOS:** 16.0 (iPhone SE 2 és újabb)
- **Minimum Android:** 10.0 (API 29)
- **Tárhely igény:** kb. 100 MB alkalmazás + offline térképek (területenként 20–80 MB)
- **Platform-specifikus kód:** kizárólag az AR mód (ARKit/ARCore, platform channel)

### 2.2 Fő funkcionális modulok

| Modul | Leírás | Prioritás |
|---|---|---|
| Bejelentkezés | ÜK+ és DÁP OpenID Connect azonosítás + vendég mód | P0 |
| Közműtérkép | 5 szakági réteg (gáz, víz, csatorna, elektromos, telekom) térkép overlay | P0 |
| Egyeztetés wizard | 4 lépéses kérelem: típus → terület → dokumentumok → fizetés | P0 |
| Ügykezelés | Ügyek listázása, részletek, státusz követés, PDF letöltés | P0 |
| Push értesítések | Nyilatkozat érkezett, hiánypótlás kérés, határidő figyelmeztetés | P0 |
| Hiánypótlás | Operátori kérésre dokumentum pótlás, 30 napos határidővel | P1 |
| Offline térképek | MBTiles formátumú térképek letöltése és offline használata | P1 |
| AR mód | Föld alatti vezetékek megjelenítése a kamera képén | P2 |

---

## 3. Képernyő-specifikációk

### 3.1 Onboarding és Bejelentkezés

#### ONB-01 — Bemutató 1/3: Közműtérkép

- **Cél:** Az alkalmazás fő értékének bemutatása
- **UI elemek:** Középre igazított illusztráció/ikon. Főcím: „Közművezetékek a zsebében". Leírás: gáz, víz, csatorna, elektromos, telekom — valós időben, AR-ban. 3 pontos progress indicator (1. aktív). „Tovább" gomb → ONB-02. „Kihagyás" link → LOG-01.
- **Implementáció:** `PageView` + `PageController` (Flutter). Az onboarding csak első indításkor jelenik meg. Flag: `SharedPreferences` — `hasSeenOnboarding: true`.
- **Elfogadási kritérium:**
  - [ ] Swipe és gomb navigáció egyaránt működik
  - [ ] Kihagyás gomb a login képernyőre visz
  - [ ] Másodszori indításkor nem jelenik meg

#### ONB-02 — Bemutató 2/3: Mobil kérelmezés

- Struktúra azonos az ONB-01-gyel, más tartalommal. Progress indicator: 2. pont aktív.

#### ONB-03 — Engedélyek 3/3

- **Cél:** Szükséges rendszerengedélyek bemutatása (NEM bekérése!)
- **UI elemek:** 3 toggle (default BE): Helymeghatározás (GPS), Kamera (AR, fotó), Push értesítések. „Bejelentkezés" gomb → LOG-01.
- **Logika:** A togglek NEM kérik be az engedélyt. A valódi rendszer-engedélykérés az első használatkor történik (pl. `requestWhenInUseAuthorization()` az első MAP-01 megnyitáskor).
- **Elfogadási kritérium:**
  - [ ] Togglek vizuálisan működnek de nem triggerelnek OS permission dialogot
  - [ ] Toggle állapot mentődik és az első használatkor felhasználódik

#### LOG-01 — Bejelentkezés

- **Cél:** Felhasználó azonosítása állami rendszereken
- **UI elemek:** Alkalmazás logó és név. „Bejelentkezés Ügyfélkapu+-szal" gomb (elsődleges, kék). „Bejelentkezés DÁP-pal" gomb (másodlagos, outline). „Folytatás bejelentkezés nélkül" link (szürke) — csak tájékoztató térkép. ÁSZF és Adatkezelési tájékoztató linkek.
- **Integráció:** OpenID Connect flow (ÜK+ és DÁP egyaránt). Az app `flutter_appauth`-ot használ (ASWebAuthenticationSession iOS / Custom Tab Android). Az auth URL: `https://auth.ugyfelkapu.gov.hu/authorize` a standard OIDC paraméterekkel (`client_id=ekozmu-mobile`, `redirect_uri=ekozmu://auth/callback`, `response_type=code`, `scope=openid profile`). Sikeres autentikáció után a callback auth code-ot ad, amit az app a backend `/api/v1/auth/token` végpontra küld. A backend tokeneket ad vissza, amiket az app `flutter_secure_storage`-ban tárol (Keychain iOS / EncryptedSharedPreferences Android).
- **Session kezelés:** Access token TTL: 15 perc. Refresh token TTL: 30 nap. Inaktivitás timeout: 30 perc → újra-autentikáció (biometrikus, ha elérhető).
- **Elfogadási kritérium:**
  - [ ] ÜK+ login sikeresen azonosít és visszatér az appba
  - [ ] DÁP login sikeresen azonosít és visszatér az appba
  - [ ] Token megújul automatikusan
  - [ ] 30 perc inaktivitás után biometrikus újrahitelesítés
  - [ ] "Bejelentkezés nélkül" csak MAP-01-et teszi elérhetővé (korlátozott)
- **Negatív ágak és edge case-ek:**
  - [ ] ÜK+ szerver nem elérhető → hibaüzenet: „Az Ügyfélkapu+ jelenleg nem elérhető. Próbálja a DÁP-ot, vagy próbálja később." + DÁP gomb kiemelése
  - [ ] DÁP szerver nem elérhető → ugyanaz, fordítva
  - [ ] Mindkét provider nem elérhető → ERR-01 jellegű képernyő + „Bejelentkezés nélkül" opció továbbra is elérhető
  - [ ] Felhasználó megszakítja az auth flow-t (browser bezárás, back gomb) → visszatérés LOG-01-re, nincs hibaüzenet (nem hiba, felhasználói döntés)
  - [ ] Érvénytelen auth code (lejárt, manipulált) → „Sikertelen bejelentkezés. Kérjük próbálja újra." + retry gomb
  - [ ] Token refresh sikertelen (refresh token lejárt) → automatikus kijelentkezés, LOG-01-re navigáció, toast: „A munkamenet lejárt, kérjük jelentkezzen be újra."
  - [ ] Biometrikus újrahitelesítés sikertelen (3x hibás) → fallback: teljes ÜK+/DÁP újra-login
  - [ ] Biometrikus nem elérhető (nincs beállítva az eszközön) → kihagyás, jelszavas ÜK+/DÁP újra-login
  - [ ] Hálózat megszakad az auth flow közben → „Nincs internetkapcsolat. A bejelentkezéshez hálózat szükséges."
  - [ ] Felhasználó fiókja letiltva/törölt az ÜK+ rendszerben → API 403 → „A fiókja nem elérhető. Forduljon az Ügyfélkapu ügyfélszolgálatához."
  - [ ] Párhuzamos session más eszközön → a régebbi session invalidálódik (utolsó bejelentkezés nyer)

---

### 3.2 Fő képernyők

#### HOME-01 — Főoldal (Dashboard)

- **Cél:** Áttekintés az aktív ügyekről, gyors navigáció
- **UI elemek:** Fejléc: „Üdvözöljük" + értesítés ikon (badge olvasatlan számmal). 4 gyorselérési tile (2×2 grid): Közműtérkép → MAP-01, AR Mód → AR-01, Új egyeztetés → EGY-01, Ügyeim → UGY-01. Aktív ügyek lista (max 5 elem, görgethető). Figyelmeztetési kártya (hiánypótlás = piros, határidő = narancs).
- **ViewModel logika:** A `HomeCubit` párhuzamosan tölti be az aktív ügyeket (`CaseService.getActiveCases(limit: 5)`) és az olvasatlan értesítések számát (`NotificationService.getUnreadCount()`). A figyelmeztetéseket az ügyek státuszából generálja — ha egy ügy `supplement_needed` státuszú, a határidőtől függően `urgent` (≤5 nap) vagy `warning` jelzést kap.
- **API hívás:** `GET /api/v1/cases?status=active&limit=5`
- **Elfogadási kritérium:**
  - [ ] Képernyő betöltési ideje < 2 mp
  - [ ] Pull-to-refresh működik
  - [ ] Tile-ok az adott képernyőre navigálnak
  - [ ] Ügy kártyára koppintás → UGY-02
  - [ ] Értesítés badge frissül valós időben
  - [ ] Offline: cache-elt adatok jelennek meg, „Nincs kapcsolat" banner
- **Negatív ágak:**
  - [ ] API timeout (> 10 mp) → skeleton loading → timeout után cache-elt adatok + „Nem sikerült frissíteni" banner + „Újra" gomb
  - [ ] API 500 → cache-elt adatok + hibasáv (ugyanaz mint timeout)
  - [ ] Nincs internet → cache-elt adatok + kék „Offline mód" banner (felül, persistent)
  - [ ] Nincs cache és nincs internet → EMPTY-01 jellegű: „Nincs elérhető adat. Csatlakozzon az internethez."
  - [ ] 0 aktív ügy → ügylistánál: „Nincs aktív ügye" + CTA: „Új egyeztetés" (nem EMPTY-01, a dashboard többi eleme látszik)
  - [ ] Értesítés API hiba → badge nem jelenik meg (silent fail, nem kritikus)
  - [ ] Pull-to-refresh közben hálózat megszakad → refresh spinner megáll + „Frissítés sikertelen" toast

#### NOTIF-01 — Értesítések

- **Cél:** Kronologikus értesítési lista
- **UI elemek:** Vissza gomb → HOME-01. „Mind olvasott" akció gomb. Csoportosítás: Ma, Tegnap, Korábbi. Értesítés kártyák: ikon, cím, leírás, időbélyeg, olvasatlan jelölés.
- **Értesítés típusok és ikonok:**

| Típus | Ikon | Szín | Példa szöveg |
|---|---|---|---|
| `supplement_request` | ⚠️ | Piros | „Hiánypótlás szükséges — EK-04756" |
| `statement_received` | 📋 | Zöld | „Nyilatkozat beérkezett — FŐGÁZ" |
| `payment_confirmed` | 💳 | Kék | „Fizetés sikeres — 19.050 Ft" |
| `case_closed` | ✅ | Zöld | „Ügy lezárva — EK-04821" |
| `deadline_warning` | ⏰ | Narancs | „Határidő 3 nap múlva — EK-04756" |

- **Koppintás:** Az értesítés típusa alapján navigáció → UGY-02 / HPOT-01 / PDF-01
- **Elfogadási kritérium:**
  - [ ] „Mind olvasott" egy koppintással megjelöli
  - [ ] Infinite scroll paginációval
  - [ ] Olvasatlan kék ponttal jelölve

#### MAP-01 — Közműtérkép

- **Cél:** Interaktív térkép szakági rétegekkel, GPS pozícionálással
- **UI elemek:** Teljes képernyős térkép (OpenStreetMap, flutter_map). Felső kereső: „Cím vagy HRSZ keresés..." → SRCH-01. Jobb oldali gombsor: Rétegek, Pozíció, Mérés, Offline. Alsó info panel: aktuális helyszín, HRSZ, érintett szakágak.
- **Szakági rétegek:**

| Szakág | Szín | Hex | Vonalstílus | WMS réteg azonosító |
|---|---|---|---|---|
| Gáz | Sárga | `#F1C40F` | Szaggatott | `ekozmu:gaz_nyomvonal` |
| Víz | Kék | `#3498DB` | Folytonos | `ekozmu:viz_nyomvonal` |
| Csatorna | Lila | `#8E44AD` | Szaggatott | `ekozmu:csatorna_nyomvonal` |
| Elektromos | Piros | `#E74C3C` | Szaggatott | `ekozmu:elektromos_nyomvonal` |
| Telekom | Zöld | `#2ECC71` | Folytonos | `ekozmu:telekom_nyomvonal` |

- **Térképi interakció:** Vezetékre koppintás → alsó info panel kinyílik → PIPE-01. Long press → kontextus menü (mérés indítás, terület kijelölés). Pinch zoom: 1:500 — 1:50000 zoom range.
- **WMS tile lekérés:** `GET {BASE_URL}/wms?SERVICE=WMS&VERSION=1.3.0&REQUEST=GetMap&LAYERS={layer_id}&CRS=EPSG:3857&BBOX={bbox}&WIDTH=256&HEIGHT=256&FORMAT=image/png&TRANSPARENT=true`
- **Elfogadási kritérium:**
  - [ ] 5 réteg egyenként ki/bekapcsolható
  - [ ] GPS pozícionálás < 10m pontossággal
  - [ ] Vezetékre koppintás info panelt nyit
  - [ ] Tile betöltés < 1 mp (Wi-Fi)
  - [ ] Zoom range: 1:500 — 1:50000
- **Negatív ágak:**
  - [ ] GPS engedély megtagadva → banner: „Helymeghatározás szükséges a térkép használatához" + „Beállítások" gomb (deep link az OS Settings-be)
  - [ ] GPS nem elérhető (beltéri, alagút) → utolsó ismert pozíció használata + „Pontatlan pozíció" ikon a pozíció gombon
  - [ ] GPS pontosság > 50m → „Alacsony pontosságú GPS" figyelmeztetés + sugár vizualizáció a térképen
  - [ ] WMS tile nem töltődik (szerver hiba) → szürke placeholder tile + „A térképréteg nem elérhető" toast + offline réteg fallback ha van
  - [ ] Egy szakági réteg nem elérhető, de a többi igen → csak az érintett réteg ikonja szürkül ki, a többi működik
  - [ ] Offline és nincs letöltött terület → alap térkép (utca szint) + „Letöltse a területet offline használathoz" banner → OFFL-01
  - [ ] Offline és van letöltött terület → offline tile-ok, de keresés és vezetékre koppintás nem elérhető (nincs API) + „Korlátozott offline mód" banner
  - [ ] Vezetékre koppintás de nincs WMS attribútum (hiányos adat) → info panel üres mezőknél: „Nem elérhető" szürke szöveg
  - [ ] Nagyon sűrű vezetékhálózat (> 50 vezeték a viewport-ban) → clustering + „Nagyítson közelebb a részletekért" tooltip
  - [ ] Mérőeszköz: felhasználó nem fejezi be a mérést (app backgrounding) → mérés mentése, visszatéréskor folytatási lehetőség
  - [ ] Pinch zoom a megengedett tartományon túl → bounce-back animáció (nem engedi túlzoomolni)

#### SRCH-01 — Keresés

- **Cél:** Cím- és HRSZ-alapú keresés autocomplete-tel
- **Implementáció:** Debounce 300ms, minimum 3 karakter. Párhuzamos keresés cím API-n (`/api/v1/search/address?q=...&limit=10`) és HRSZ API-n (`/api/v1/search/hrsz?q=...&limit=5`), eredmények összefésülve.
- **Elfogadási kritérium:**
  - [ ] Autocomplete 300ms debounce után
  - [ ] Korábbi keresések megjelennek (max 10, lokális)
  - [ ] Eredmény koppintás → MAP-01 az adott koordinátára zoom

#### PIPE-01 — Vezeték részletek

- **Cél:** Részletes műszaki adatlap egy közművezetékről
- **Megjelenített adatok:** A Pipeline modell összes mezője (típus, anyag, átmérő, mélység, védőtávolság, üzemeltető, stb.)
- **Akció gombok:** „Egyeztetés indítása" → EGY-01 (terület automatikusan kitöltve), „Fénykép" → kamera (geotag)
- **Elfogadási kritérium:**
  - [ ] Minden elérhető WMS attribútum megjelenik
  - [ ] Védőtávolság figyelmeztetés, ha < jogszabályi minimum

---

### 3.3 Közműegyeztetés wizard

#### EGY-01 — 1. lépés: Típusválasztás

- **UI:** 3 radio card (típus, díj, rövid leírás). Progress bar: 4 lépés, 1. aktív.
- **Díjtáblázat:**

| Típus | Nettó díj | ÁFA (27%) | Bruttó |
|---|---|---|---|
| Közműnyilatkozat (általános) | 15.000 Ft | 4.050 Ft | 19.050 Ft |
| Közműnyilatkozat (sajátos) | 45.000 Ft | 12.150 Ft | 57.150 Ft |
| Közmű-állásfoglalás | 15.000 Ft | 4.050 Ft | 19.050 Ft |

- **Elfogadási kritérium:**
  - [ ] Egy típus választható (radio)
  - [ ] „Tovább" gomb csak választás után aktív
- **Negatív ágak:**
  - [ ] „Tovább" megnyomása választás nélkül → gomb disabled marad (szürke) + shake animáció
  - [ ] Session lejár a wizard közben → mentés lokálisan mint draft → redirect LOG-01 → bejelentkezés után wizard folytatás a mentett ponttól
  - [ ] Back gomb / swipe back → confirm dialog: „Biztosan kilép? A vázlat mentődik." → Kilépés / Maradok
  - [ ] App háttérbe kerül a wizard közben → állapot megőrzés (nincs adatvesztés), 30 perc után session lejár (ld. fent)

#### EGY-02 — 2. lépés: Terület kijelölése

- **UI:** Mini térkép polygon kijelöléssel (drag). Település mező (autocomplete). HRSZ beviteli mező. Érintett üzemeltetők lista (automatikus, zöld pipa, nem módosítható).
- **API:** `GET /api/v1/operators?hrsz={hrsz}&settlement={settlement}`
- **Elfogadási kritérium:**
  - [ ] Település autocomplete működik
  - [ ] HRSZ bevitel után automatikusan betöltődnek az üzemeltetők
  - [ ] Terület kijelölhető a mini térképen
  - [ ] „Tovább" csak ha HRSZ és település kitöltve
- **Negatív ágak:**
  - [ ] Érvénytelen HRSZ formátum → inline hibaüzenet a mező alatt: „Érvénytelen helyrajzi szám formátum (pl. 4523/1)"
  - [ ] HRSZ nem létezik a megadott településen → API 404 → „Ez a helyrajzi szám nem található {település} területén."
  - [ ] Település autocomplete API hiba → a mező szabad szöveges bevitelre vált (fallback), figyelmeztetés: „Az automatikus kiegészítés nem elérhető"
  - [ ] Üzemeltető API nem elérhető → „Az érintett üzemeltetők nem tölthetők be. Próbálja újra." + „Újra" gomb. A „Tovább" gomb disabled marad.
  - [ ] 0 érintett üzemeltető a területen → „Ezen a területen nem található regisztrált közműüzemeltető. Ellenőrizze a helyrajzi számot." + nem enged tovább
  - [ ] GPS-alapú terület kijelölés de GPS nem elérhető → a mini térkép kézi navigálható, de nincs automatikus pozícionálás
  - [ ] Terület túl nagy (> 10 ha) → „A kijelölt terület túl nagy. Maximum 10 hektár jelölhető ki egyetlen kérelemben."
  - [ ] Polygon önmagát metszi → „Érvénytelen terület. A kijelölés nem keresztezheti önmagát." + vizuális jelzés (piros polygon)

#### EGY-03 — 3. lépés: Dokumentumfeltöltés

- **UI:** Drag & drop / tap-to-upload zóna. Támogatott: PDF, DXF, JPG, PNG (max 50 MB/fájl, összesen max 200 MB). Feltöltött fájlok lista (állapotjelző: ✓ OK, ⚠️ figyelmeztetés). „Helyszíni fénykép" gomb (kamera, geotag).
- **Validáció:** Fájlméret ellenőrzés (50 MB/fájl). Képfájloknál (JPG, PNG) georeferencia ellenőrzés — ha a fájl nem georeferált, figyelmeztetés (nem blokkoló): „A fájl nem georeferált. Ez hiánypótlást okozhat." DXF fájloknál réteg-ellenőrzés — ha hiányos, figyelmeztetés (szintén nem blokkoló).
- **Elfogadási kritérium:**
  - [ ] Fájlok feltölthetők (PDF, DXF, JPG, PNG)
  - [ ] Méretkorlát ellenőrzés
  - [ ] Georeferencia figyelmeztetés (nem blokkol)
  - [ ] Kamera fénykép geotag-gel mentődik
  - [ ] „Tovább" minimum 1 fájl feltöltése után aktív
- **Negatív ágak:**
  - [ ] Nem támogatott fájlformátum (pl. .doc, .xlsx) → „Ez a fájlformátum nem támogatott. Elfogadott: PDF, DXF, JPG, PNG."
  - [ ] Fájl > 50 MB → „A fájl túl nagy (max 50 MB). Kérjük tömörítse a fájlt."
  - [ ] Összesített méret > 200 MB → „A feltöltött fájlok összmérete meghaladja a 200 MB-os limitet. Távolítson el fájlokat."
  - [ ] Feltöltés közben hálózat megszakad → progress bar megáll + „Feltöltés megszakadt. Újrapróbálkozás?" + automatikus retry 3x exponential backoff (2, 4, 8 mp)
  - [ ] Feltöltés közben app háttérbe kerül → background upload folytatódik
  - [ ] Sérült fájl (nem olvasható PDF/DXF) → szerver oldali validáció után: „A fájl sérült vagy nem olvasható: {fájlnév}"
  - [ ] DXF rétegkiosztás hiányos → figyelmeztetés (nem blokkol): „⚠️ A DXF fájlban nem találhatók szabványos rétegek. Ez hiánypótlást okozhat."
  - [ ] Kamera fénykép de GPS nem elérhető → fotó mentődik geotag nélkül + figyelmeztetés: „⚠️ A fénykép nem tartalmaz helymeghatározást (geotag). A helyszíni egyeztetésnél ez problémát okozhat."
  - [ ] Kamera engedély megtagadva → „Helyszíni fotó készítéséhez kamera hozzáférés szükséges" + „Beállítások" gomb
  - [ ] Fájl törlése a listából → confirm: „Biztosan törli a(z) {fájlnév} fájlt?" → Törlés / Mégse
  - [ ] Összes fájl törlése → „Tovább" gomb ismét disabled
  - [ ] Duplikált fájlnév → „Már van ilyen nevű fájl feltöltve. Felülírja?" → Felülírás / Átnevezés / Mégse
  - [ ] Eszköz tárhelye megtelt fotó készítéskor → „Nincs elegendő tárhely. Szabadítson fel helyet."

#### EGY-04 — 4. lépés: Összegzés és fizetés

- **UI:** Összegző kártya (típus, helyszín, üzemeltetők, dokumentumok). Figyelmeztetési kártya (ha van validációs probléma). SimplePay fizetési szekció (díj + ÁFA = összesen). Mentett / új bankkártya választás. ÁSZF checkbox (kötelező). „Fizetés és beküldés" gomb (összeggel).
- **SimplePay integráció:** Az app a backend `/api/v1/payments/init` végpontra küld kérést (összeg, pénznem, callbackUrl). A backend visszaad egy `paymentUrl`-t és `transactionId`-t. Az app a `paymentUrl`-t SFSafariViewController-ben / Custom Tab-ban nyitja meg. SimplePay fizetés után redirect a callback URL-re. Az app ellenőrzi a fizetés státuszát (`GET /api/v1/payments/{transactionId}/status`), és sikeres fizetés esetén beadja a kérelmet (`POST /api/v1/cases`).
- **Elfogadási kritérium:**
  - [ ] Összegzés minden adatot mutat
  - [ ] ÁSZF nélkül nem lehet fizetni
  - [ ] SimplePay átirányítás működik
  - [ ] Sikeres fizetés → PAY-OK
  - [ ] Sikertelen fizetés → hibaüzenet, újrapróbálkozás lehetőség
- **Negatív ágak:**
  - [ ] ÁSZF checkbox nincs bepipálva → „Fizetés" gomb disabled + shake animáció ha megpróbálják megnyomni
  - [ ] SimplePay init API hiba (500) → „A fizetési rendszer jelenleg nem elérhető. Próbálja később." + „Mentés vázlatként" gomb (draft, fizetés nélkül)
  - [ ] SimplePay init API timeout → ugyanaz mint 500
  - [ ] Kártyaelutasítás (insufficient funds) → SimplePay visszatér errorral → „A fizetés sikertelen: elégtelen fedezet. Próbáljon másik kártyát." + kártya csere lehetőség
  - [ ] Kártyaelutasítás (expired) → „A bankkártya lejárt. Adjon meg új kártyát."
  - [ ] Kártyaelutasítás (3DS auth failed) → „Az erős ügyfélhitelesítés (3D Secure) sikertelen. Próbálja újra."
  - [ ] Kártyaelutasítás (egyéb) → „A fizetés sikertelen. Kérjük próbálja másik kártyával, vagy vegye fel a kapcsolatot bankjával."
  - [ ] Felhasználó megszakítja a SimplePay oldalt (back gomb) → visszatérés EGY-04-re, „A fizetés megszakadt." toast + kérelem NEM kerül beküldésre
  - [ ] SimplePay timeout (felhasználó nem fejezi be 10 percen belül) → session lejár → visszatérés EGY-04 + „A fizetési munkamenet lejárt. Próbálja újra."
  - [ ] Dupla fizetés megelőzése: „Fizetés" gomb megnyomás után azonnal disabled + loading spinner. Nem enged újra megnyomni.
  - [ ] Hálózat megszakad a SimplePay redirect UTÁN de a callback ELŐTT → bizonytalan állapot → „A fizetés állapota nem ellenőrizhető. Kérjük ne indítson új fizetést." + „Állapot ellenőrzése" gomb (`GET /payments/{id}/status`) + 30 mp-enként automatikus retry
  - [ ] Fizetés sikeres de a kérelem beküldés (`POST /cases`) sikertelen → kritikus hiba kezelés: a fizetés megtörtént, a kérelem nem → „A fizetés sikeres, de a kérelem beküldése sikertelen. A rendszer automatikusan újrapróbálja. Ha 24 órán belül nem kap visszaigazolást, keresse ügyfélszolgálatunkat." + háttérben retry queue (exponential backoff, max 10x, 1 óráig)
  - [ ] Mentett kártya lejárt → „Ez a kártya lejárt" badge a kártya mellett + automatikus „Új kártya" felajánlás
  - [ ] Nincs mentett kártya → „Új kártya" opció automatikusan kiválasztva, a mentett kártya szekció nem jelenik meg
  - [ ] Összeg változás (díjtáblázat frissült a wizard közben) → figyelmeztetés: „A rendszerhasználati díj módosult az utolsó frissítés óta." + frissített összeg megjelenítés

#### PAY-OK — Sikeres fizetés

- **UI:** Zöld pipa animáció, ügyazonosító, tranzakciószám, „8 napon belül nyilatkoznak" info
- **Navigáció:** „Ügyeim" → UGY-01, „Főoldal" → HOME-01

---

### 3.4 Ügykezelés

#### UGY-01 — Ügyeim lista

- **UI:** Szűrő pill-ek: Összes / Aktív / Lezárt. Ügy kártyák: azonosító, típus, dátum, helyszín, státusz badge, progress bar. FAB gomb: + Új egyeztetés → EGY-01.
- **Státusz színkódolás:**

| Státusz | Szín | Badge szöveg |
|---|---|---|
| `submitted` | `#2E86C1` (kék) | Benyújtva |
| `awaiting_statement` | `#F5B041` (narancs) | Nyilatkozatra vár |
| `supplement_needed` | `#E74C3C` (piros) | Hiánypótlás |
| `closed_success` | `#27AE60` (zöld) | Lezárt |
| `closed_expired` | `#8B95A5` (szürke) | Lejárt |

- **Elfogadási kritérium:**
  - [ ] Szűrők működnek
  - [ ] Kártya koppintás → UGY-02
  - [ ] FAB → EGY-01
  - [ ] Pull-to-refresh

#### UGY-02 — Ügy részletei

- **UI:** Státusz kártya, progress bar, üzemeltetői nyilatkozatok lista (üzemeltetőnként), idővonal, akciók (PDF letöltés, Térkép nézet)
- **Elfogadási kritérium:**
  - [ ] Minden üzemeltető nyilatkozata látható
  - [ ] Hiánypótlás koppintás → HPOT-01
  - [ ] PDF letöltés → PDF-01

#### HPOT-01 — Hiánypótlás

- **Cél:** Hiánypótlási kérés megválaszolása a helyszínről
- **UI elemek:** Sürgősségi kártya: határidő számláló (piros). Üzemeltető kérése (pontos szöveg, diszpécser név, dátum). Javított tervrajz feltöltés (PDF, DXF). Helyszíni fotó gomb (geotag). Szöveges megjegyzés mező. „Hiánypótlás beküldése" gomb.
- **Határidő logika:** A határidő a kérés dátumától számított 30 nap. Sürgősségi szintek: ≤3 nap = critical (piros, push naponta), ≤5 nap = warning (narancs), egyébként normal (szürke). Push értesítések: 5, 3, 1 nappal lejárat előtt. Ha lejár: szerver automatikusan zárja (`closed_expired`).
- **API:** `POST /api/v1/cases/{id}/supplement` (multipart: JSON + fájlok)
- **Elfogadási kritérium:**
  - [ ] Határidő számláló valós időben frissül
  - [ ] Minimum 1 dokumentum feltöltése kötelező
  - [ ] Fotó geotag-gel mentődik
  - [ ] Sikeres beküldés → UGY-02 (frissült státusszal)
- **Negatív ágak:**
  - [ ] Határidő lejárt (0 nap) → piros banner: „A hiánypótlási határidő lejárt. A kérelem megszűnt." + feltöltés nem lehetséges + „Új kérelem indítása" CTA
  - [ ] Határidő lejár beküldés KÖZBEN → ha a POST request-et a szerver elfogadja, OK (grace period). Ha a szerver 422-vel visszautasítja → „A határidő az imént járt le. A beküldés nem lehetséges."
  - [ ] Beküldés API hiba → „A hiánypótlás beküldése sikertelen. Az adatok mentve, próbálja újra." + lokális draft mentés
  - [ ] Offline → dokumentumok feltölthetők lokálisan, de: „A beküldéshez internetkapcsolat szükséges. A vázlat mentve." + „Beküldés" gomb disabled
  - [ ] Fájl validációs hibák → ugyanaz mint EGY-03 (formátum, méret, stb.)
  - [ ] Ügy közben törölve/lezárva a szerveren → API 404 vagy 422 → „Ez az ügy már lezárásra került." + navigáció UGY-01
  - [ ] Push értesítés nem érkezett meg (FCM/APNs hiba) → a felhasználó az UGY-01 listából is láthatja a hiánypótlást (nem csak push-ból)
  - [ ] Több üzemeltető kér hiánypótlást → minden üzemeltető kérése külön szekció, mindegyikre külön válaszolhat (nem egy összevont)
  - [ ] Üzemeltető kérése üres/értelmetlen szöveg → a rendszer nem validálja, megjelenik ahogy van (üzemeltető felelőssége)

#### PDF-01 — PDF előnézet

- **UI:** Státusz badge, inline PDF renderelés, Letöltés és Megosztás gombok
- **Elfogadási kritérium:**
  - [ ] PDF renderelődik az alkalmazáson belül
  - [ ] Letöltés a Files/Downloads mappába
  - [ ] Megosztás iOS Share Sheet / Android Intent

---

### 3.5 Offline és terepi képernyők

#### OFFL-01 — Offline térképek

- **Cél:** Térkép letöltés Wi-Fi-n, használat terepen internet nélkül
- **UI elemek:** Letöltött területek lista (állapot: Aktuális / Frissítendő / Letöltés...). „Új terület" → térkép terület kijelölés. Rétegválasztó pill-ek (melyik szakágakat töltse le). Becsült méret megjelenítés.
- **Technikai:** MBTiles formátum (SQLite). TMS → MBTiles y-flip szükséges. Letöltés bbox és zoom range megadásával, rétegszűrőkkel.
- **Korlátok:** Maximum 500 MB offline tárhely. Automatikus frissítési javaslat 30 nap után.
- **Elfogadási kritérium:**
  - [ ] Terület kijelölés működik
  - [ ] Méret becslés pontos (±20%)
  - [ ] Letöltött térkép offline elérhető
  - [ ] 30 nap után frissítési emlékeztető
- **Negatív ágak:**
  - [ ] Nincs internet → „Az offline térképek letöltéséhez internetkapcsolat szükséges." + korábban letöltött területek továbbra is elérhetők
  - [ ] Letöltés közben hálózat megszakad → részlegesen letöltött csomag megmarad, „Letöltés folytatása" gomb ha visszajön a hálózat (HTTP Range resume)
  - [ ] Eszköz tárhelye kevés (< becsült méret) → „Nincs elegendő tárhely ({szükséges} MB szükséges, {elérhető} MB elérhető). Szabadítson fel helyet, vagy válasszon kisebb területet."
  - [ ] 500 MB offline limit elérve → „Az offline tárhelylimit (500 MB) elérve. Töröljön korábban letöltött területeket." + lista a törölhető területekkel (mérettel)
  - [ ] Letöltés közben app háttérbe kerül → background download folytatódik (URLSession background / DownloadManager)
  - [ ] Nagyon nagy terület kijelölve (becsült méret > 200 MB) → figyelmeztetés: „A terület letöltése {méret} MB és {idő} percet vesz igénybe. Wi-Fi kapcsolat javasolt."
  - [ ] MBTiles fájl sérül (adatbázis korrupció) → „Az offline térkép sérült. Töltse le újra." + automatikus törlés és újra letöltés felajánlás
  - [ ] Alap (nem Prémium) előfizetés, 1 terület limit → „Az Alap előfizetéssel 1 offline terület tölthető le. Frissítsen Prémiumra a korlátlan letöltéshez." + upgrade CTA

#### AR-01 — AR Mód

- **Cél:** Közművezetékek megjelenítése a kamera képére vetítve
- **UI elemek:** Teljes képernyős kamera nézet. Rávetített vezetékek színkódolva (azonos a térképi színekkel). Szakág szűrő badge-ek (felső sáv). Info popup vezetékre koppintáskor. Védőtávolság figyelmeztetés (piros banner). Akció gombok: Fénykép, Mérés.
- **Technikai:** Flutter + natív platform channel. ARKit (iOS) / ARCore (Android) natív AR, Flutter overlay a UI elemeknek. Az `ArController` platform channel-en keresztül kommunikál a natív AR engine-nel (pipeline adatok küldése, safety alert stream fogadása).
- **Elfogadási kritérium:**
  - [ ] Vezeték megjelenési pontosság < 1m nyílt területen
  - [ ] AR nézet min. 30 FPS
  - [ ] Védőtávolság figyelmeztetés automatikusan megjelenik
  - [ ] Fénykép EXIF-ben tartalmazza a geotag-et
  - [ ] Működik ARKit nélkül is (fallback: 2D overlay)
- **Negatív ágak:**
  - [ ] Kamera engedély megtagadva → teljes képernyős üzenet: „Az AR módhoz kamera hozzáférés szükséges" + „Beállítások megnyitása" gomb
  - [ ] Eszköz nem támogatja az ARKit-et/ARCore-t → fallback: 2D overlay mód (térkép rávetítés a kamera képre, pontosság nélkül) + banner: „Az Ön készüléke nem támogatja az AR-t. Korlátozott mód aktív."
  - [ ] GPS nem elérhető → AR képernyő megnyílik, de: „GPS szükséges a vezetékek pozícionálásához. Menjen nyílt térre." + AR overlay nem jelenik meg
  - [ ] GPS pontosság > 5m → figyelmeztetés: „⚠️ Alacsony GPS pontosság. A vezetékpozíciók pontatlanok lehetnek." (sárga banner, persistent)
  - [ ] Nincs internet és nincs offline adat az adott területre → „Nincs közműadat ezen a területen. Töltse le az offline csomagot." → OFFL-01
  - [ ] AR tracking elveszítése (gyors mozgás, rossz fényviszonyok) → „AR tracking elveszett. Tartsa stabilan a készüléket." + retry automatikusan
  - [ ] Eszköz túlmelegedés (hosszú AR használat) → „Az eszköz túlmelegedett. Az AR mód szünetel." + automatikus váltás MAP-01-re
  - [ ] Akkumulátor < 10% → figyelmeztető toast: „Alacsony töltöttség. Az AR mód gyorsan meríti az akkumulátort."
  - [ ] Fénykép mentése sikertelen (nincs tárhely) → „Nincs elegendő tárhely a fénykép mentéséhez. Szabadítson fel helyet."
  - [ ] Védőtávolság számítás: GPS pontatlanság > védőtávolság → „A védőtávolság nem számítható pontosan. Tartson nagyobb távolságot!" (piros, extra óvatos mód)
  - [ ] Premium előfizetés nélkül → AR-01 helyett: „AR Mód — Prémium funkció" + feature bemutató + „Előfizetés" CTA

---

### 3.6 Profil és állapot képernyők

#### PROF-01 — Profil

- **Menü:** Személyes adatok, Előfizetés kezelése (In-App Purchase), Statisztikák, Offline térképek → OFFL-01, Értesítés beállítások, Súgó/GY.I.K., Kijelentkezés, Adattörlés kérés (GDPR)

#### EMPTY-01 — Üres állapot

- Illusztráció + „Még nincs egyeztetési ügye" + CTA: „Új egyeztetés indítása" → EGY-01

#### ERR-01 — Hiba állapot (offline)

- Illusztráció + „Nincs internetkapcsolat" + „Az offline térképek elérhetők" link → OFFL-01 + „Újrapróbálkozás" gomb

---

## 4. Navigáció és állapotgép

### 4.1 TabBar struktúra

```
TabBar
├── Főoldal (Home icon)
│   ├── HOME-01 (root)
│   ├── NOTIF-01
│   └── EGY-01 → EGY-02 → EGY-03 → EGY-04 → PAY-OK
├── Térkép (Map icon)
│   ├── MAP-01 (root)
│   ├── SRCH-01
│   ├── PIPE-01
│   ├── OFFL-01
│   └── ERR-01
├── AR (Camera icon)
│   └── AR-01 (root)
├── Ügyeim (Folder icon)
│   ├── UGY-01 (root)
│   ├── UGY-02
│   ├── HPOT-01
│   ├── PDF-01
│   └── EMPTY-01
└── Profil (User icon)
    └── PROF-01 (root)
```

### 4.2 Navigációs szabályok

1. **Tab váltás:** mindig a tab gyökér képernyőjére ugrik (nem megőrzi a stack-et)
2. **Al-képernyők:** push navigáció, vissza gomb az előzőre
3. **Egyeztetés wizard:** lineáris flow, vissza gomb az előző lépésre, X gomb = confirm dismiss
4. **Deep link:** push értesítésből közvetlenül az érintett képernyőre (pl. `ekozmu://case/EK-04756/supplement`)
5. **Login wall:** bejelentkezés nélkül CSAK MAP-01 (korlátozott, no detail) érhető el

### 4.3 Állapotgép — Ügy lifecycle

```
                    ┌─────────────┐
                    │   draft     │  (lokális vázlat)
                    └──────┬──────┘
                           │ submit + pay
                    ┌──────▼──────┐
                    │  submitted  │
                    └──────┬──────┘
                           │ operators notified
                ┌──────────▼──────────┐
                │ awaiting_statement  │◄────────────────┐
                └──────────┬──────────┘                 │
                     ┌─────┴─────┐                      │
                     ▼           ▼                      │
           ┌─────────────┐  ┌───────────────┐           │
           │   all done  │  │ supplement    │           │
           │             │  │   _needed     │           │
           └──────┬──────┘  └───────┬───────┘           │
                  │            ┌────┴────┐              │
                  │            ▼         ▼              │
                  │   ┌────────────┐ ┌──────────┐      │
                  │   │ supplement │ │  expired  │      │
                  │   │ submitted  │ │ (30 nap)  │      │
                  │   └─────┬──────┘ └──────┬───┘      │
                  │         │               │           │
                  │         └───────────────┼───────────┘
                  │                         │
           ┌──────▼──────┐          ┌───────▼───────┐
           │   closed    │          │    closed     │
           │  _success   │          │   _expired    │
           └─────────────┘          └───────────────┘
```

### 4.4 Deep link séma

```
ekozmu://                           → HOME-01
ekozmu://map                        → MAP-01
ekozmu://map?hrsz=4523/1            → MAP-01 (zoom to HRSZ)
ekozmu://ar                         → AR-01
ekozmu://case/{id}                  → UGY-02
ekozmu://case/{id}/supplement       → HPOT-01
ekozmu://case/{id}/pdf              → PDF-01
ekozmu://new                        → EGY-01
ekozmu://auth/callback?code=...     → Auth flow callback
ekozmu://payment/result?...         → SimplePay callback
```

---

## 5. Adatmodellek

### 5.1 Case (Kérelem / Ügy)

| Mező | Típus | Leírás |
|---|---|---|
| id | String | Egyedi azonosító (pl. EK-2026-04821) |
| type | Enum | `nyilatkozat_altalanos`, `nyilatkozat_sajatos`, `allasfoglalas` |
| status | Enum | `draft`, `submitted`, `awaiting_statement`, `supplement_needed`, `closed_success`, `closed_expired`, `closed_rejected` |
| settlement | String | Település neve |
| district | String? | Kerület (Budapest) |
| hrsz | String | Helyrajzi szám |
| polygon | GeoJSON Polygon | Kijelölt terület koordinátái |
| operators | List\<CaseOperator\> | Érintett üzemeltetők és nyilatkozataik |
| documents | List\<Document\> | Feltöltött dokumentumok |
| payment | Payment? | Fizetési adatok |
| supplements | List\<Supplement\>? | Hiánypótlások |
| timeline | List\<TimelineEvent\> | Események időrendben |
| createdAt | DateTime | Létrehozás dátuma |
| updatedAt | DateTime | Utolsó módosítás |

### 5.2 Operator (Üzemeltető)

| Mező | Típus | Leírás |
|---|---|---|
| id | String | Üzemeltető azonosító |
| name | String | Név (pl. FŐGÁZ Zrt.) |
| utilityType | Enum | `gas`, `water`, `sewer`, `electric`, `telecom` |
| status | Enum | `pending`, `responded`, `no_infrastructure` |
| respondedAt | DateTime? | Válasz dátuma |
| documentUrl | String? | Nyilatkozat PDF URL |

### 5.3 Document (Dokumentum)

| Mező | Típus | Leírás |
|---|---|---|
| id | String | Dokumentum azonosító |
| filename | String | Fájlnév |
| mimeType | String | MIME típus (application/pdf, image/jpeg, stb.) |
| sizeBytes | int | Fájl mérete bájtban |
| uploadedAt | DateTime | Feltöltés dátuma |
| url | String | Letöltési URL |
| isGeoreferenced | bool? | Tartalmaz-e georeferenciát |

### 5.4 Supplement (Hiánypótlás)

| Mező | Típus | Leírás |
|---|---|---|
| id | String | Hiánypótlás azonosító |
| operatorId | String | Kérő üzemeltető |
| requestText | String | Kérés szövege |
| requestedAt | DateTime | Kérés dátuma |
| deadline | DateTime | Határidő (requestedAt + 30 nap) |
| status | Enum | `pending`, `submitted`, `expired` |
| responseComment | String? | Válasz szöveg |
| responseDocuments | List\<Document\>? | Válasz dokumentumok |

### 5.5 Payment (Fizetés)

| Mező | Típus | Leírás |
|---|---|---|
| transactionId | String | SimplePay tranzakció azonosító |
| amount | int | Összeg (Ft-ban) |
| currency | String | Pénznem (HUF) |
| status | Enum | `pending`, `success`, `failed`, `cancelled` |
| paidAt | DateTime? | Fizetés dátuma |
| receiptUrl | String? | Bizonylat URL |

### 5.6 Pipeline (Közművezeték)

| Mező | Típus | Leírás |
|---|---|---|
| id | String | Vezeték azonosító |
| utilityType | Enum | `gas`, `water`, `sewer`, `electric`, `telecom` |
| operatorId | String | Üzemeltető |
| material | String? | Anyag (pl. PE, acél, PVC) |
| diameter | double? | Átmérő (mm) |
| depth | double? | Mélység (m, becslés) |
| pressure | String? | Nyomás (bar) |
| safetyDistance | double? | Védőtávolság (m) |
| geometry | GeoJSON LineString | Nyomvonal koordináták |
| voltage | String? | Feszültség (elektromos) |

### 5.7 Notification (Értesítés)

| Mező | Típus | Leírás |
|---|---|---|
| id | String | Értesítés azonosító |
| type | Enum | `supplement_request`, `statement_received`, `payment_confirmed`, `case_closed`, `deadline_warning` |
| title | String | Cím |
| body | String | Leírás |
| isRead | bool | Olvasott-e |
| createdAt | DateTime | Értesítés dátuma |
| deepLink | String? | Navigáció (pl. ekozmu://case/EK-04756) |

### 5.8 User (Felhasználó)

| Mező | Típus | Leírás |
|---|---|---|
| id | String | Felhasználó azonosító |
| name | String | Teljes név |
| email | String | E-mail cím |
| authProvider | Enum | `ugyfelkapu`, `dap` |
| subscription | Enum | `free`, `basic`, `premium` |
| stats | UserStats | Ügyek statisztika (total, active, closed) |
| registeredAt | DateTime | Regisztráció dátuma |

### 5.9 Coordinate Transform (EOV ↔ WGS84)

Az e-közmű adatok EOV (EPSG:23700) koordináta-rendszerben érkeznek. A megjelenítéshez WGS84-re (EPSG:4326) kell konvertálni. A `proj4dart` csomag végzi a konverziót. Validáció: 3 ismert referencia ponttal ellenőrzött, < 1m eltérés.

---

## 6. API specifikáció

### 6.1 Alap konfiguráció

- **Base URL:** `https://api.ekozmu-mobil.hu/api/v1`
- **Content-Type:** `application/json` (kivéve multipart)
- **Authorization:** `Bearer {access_token}`
- **Accept-Language:** `hu-HU`

### 6.2 Endpointok

| Végpont | Metódus | Leírás | Request | Response |
|---|---|---|---|---|
| `/auth/token` | POST | Token csere | `{ code, redirect_uri, provider }` | `{ access_token, refresh_token, expires_in, user }` |
| `/auth/refresh` | POST | Token megújítás | `{ refresh_token }` | `{ access_token, expires_in }` |
| `/cases` | GET | Ügylista | Query: `?status=active&limit=5&offset=0` | `{ items: [...], total, limit, offset }` |
| `/cases` | POST | Új kérelem | Multipart: `caseData` (JSON) + `documents[]` (fájlok) | `{ id, status, createdAt }` |
| `/cases/{id}` | GET | Ügy részletek | — | Teljes Case objektum |
| `/cases/{id}/supplement` | POST | Hiánypótlás válasz | Multipart: `supplementData` (JSON) + `documents[]` | `{ status: "submitted" }` |
| `/cases/{id}/pdf` | GET | Nyilatkozat PDF | — | `application/pdf` binary |
| `/operators` | GET | Érintett üzemeltetők | Query: `?hrsz=...&settlement=...` | `{ operators: [...] }` |
| `/payments/init` | POST | Fizetés indítás | `{ amount, currency, caseType, callbackUrl }` | `{ transactionId, paymentUrl, timeout }` |
| `/payments/{id}/status` | GET | Fizetés státusz | — | `{ status, paidAt, receiptUrl }` |
| `/notifications` | GET | Értesítések | Query: `?limit=20&offset=0` | Lista |
| `/notifications/{id}/read` | PUT | Olvasottnak jelölés | — | — |
| `/search/address` | GET | Cím keresés | Query: `?q=...&limit=10` | `{ results: [{ type, label, settlement, lat, lng }] }` |
| `/search/hrsz` | GET | HRSZ keresés | Query: `?q=...&settlement=...&limit=5` | Ugyanaz |
| `/tiles/{layer}/{z}/{x}/{y}.png` | GET | Térkép tile proxy | — | `image/png` (256×256) |
| `/offline/{area}.mbtiles` | GET | Offline csomag | — | `application/x-sqlite3` (Accept-Ranges: bytes) |
| `/user/profile` | GET | Felhasználói profil | — | User objektum |
| `/user/subscription` | POST | Előfizetés kezelés | — | — |

### 6.3 Hibakezelés

Minden hiba egységes formátumban:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "A helyrajzi szám nem található.",
    "details": [
      { "field": "hrsz", "message": "Érvénytelen formátum" }
    ]
  }
}
```

| HTTP kód | Error code | Kliens viselkedés |
|---|---|---|
| 401 | `UNAUTHORIZED` | Token megújítás, ha sikertelen → kijelentkeztetés → LOG-01 |
| 403 | `FORBIDDEN` | Hibaüzenet megjelenítés |
| 404 | `NOT_FOUND` | Üres állapot képernyő |
| 413 | `FILE_TOO_LARGE` | Validációs hibaüzenet |
| 422 | `VALIDATION_ERROR` | Mezőszintű hibák megjelenítése |
| 429 | `RATE_LIMITED` | Retry-After header alapján várakozás |
| 500 | `SERVER_ERROR` | ERR-01 + újrapróbálkozás gomb |
| 0/timeout | — | ERR-01 (offline mód ajánlás) |

---

## 7. Külső integrációk

| Rendszer | Típus | Cél | Prioritás |
|---|---|---|---|
| e-közmű (Lechner) | WMS/WMTS + REST | Közművezeték adatok, kérelmek | P0 |
| Ügyfélkapu+ | OpenID Connect | Felhasználó azonosítás | P0 |
| DÁP | OpenID Connect | Alternatív azonosítás | P0 |
| OTP SimplePay | SDK + REST | Online fizetés | P0 |
| Lechner HRSZ | REST API | Helyrajzi szám keresés | P0 |
| Firebase / APNs | Push SDK | Értesítések | P0 |
| proj4dart | Lokális lib | EOV ↔ WGS84 konverzió | P0 |
| ARKit / ARCore | Platform channel | Kiterjesztett valóság | P1 |
| flutter_map | Flutter csomag | Térkép megjelenítés (ingyenes, nincs API key) | P0 |

---

## 8. Offline architektúra

### 8.1 Offline-képes funkciók

| Funkció | Offline viselkedés |
|---|---|
| Térkép (letöltött terület) | Teljes funkcionalitás, lokális MBTiles |
| AR mód | Működik lokális tile-okkal + GPS |
| Kérelem vázlat | Menthető lokálisan, szinkronizáció online-ra váltáskor |
| Fénykép | Mentődik lokálisan geotag-gel, feltöltés később |
| Ügylista | Utolsó szinkronizált állapot (cache) |
| Keresés | Csak korábbi keresések (lokális) |
| Fizetés | NEM elérhető offline |
| Hiánypótlás beküldés | Vázlat menthető, beküldés online |

### 8.2 Szinkronizáció

Amikor az internetkapcsolat visszatér, az alkalmazás automatikusan szinkronizál a következő sorrendben:
1. Várakozó fájl feltöltések (fotók, dokumentumok)
2. Draft kérelmek beküldése (ha `isReadyToSubmit`)
3. Aktív ügyek frissítése
4. Értesítések szinkronizálása

### 8.3 Conflict resolution

- **Last-write-wins:** szerver elsőbbség
- **Vázlatok:** soha nem felülíródnak szerver adattal
- **Feltöltés ütközés:** ha a szerver már újabb verziót tartalmaz, a felhasználó dönt

---

## 9. Globális hibakezelés és edge case-ek

Ez a fejezet a képernyő-specifikus hibákon túli, cross-cutting concerns jellegű viselkedéseket írja le.

### 9.1 Hálózati hibák (minden API hívásnál)

A hibatípusok és kezelésük:

| Hiba típus | Viselkedés |
|---|---|
| NoConnection (nincs internet) | Ha van cache → cache-elt adat + „Offline mód" banner. Ha nincs cache → ERR-01 (offline) képernyő. |
| Timeout | „A szerver nem válaszol. Próbálja újra." + újrapróbálkozás gomb |
| ServerError (5xx) | „Szerverhiba történt. Próbálja újra néhány perc múlva." + újrapróbálkozás gomb |
| Unauthorized (401) | Automatikus kijelentkeztetés → LOG-01, token törlés |
| Forbidden (403) | „Nincs jogosultsága ehhez a művelethez." |
| RateLimited (429) | Várakozás a `Retry-After` header alapján |
| ValidationError (422) | Mezőszintű hibák megjelenítése |

**Retry stratégia (minden retryable hiba esetén):**

| Próbálkozás | Várakozás |
|---|---|
| 1. | Azonnal |
| 2. | 2 mp múlva |
| 3. | 4 mp múlva |
| 4. | 8 mp múlva (max) |
| Mind sikertelen | Hibaüzenet + manuális „Újra" gomb |

### 9.2 Hálózatváltás és átmenetek

| Szcenárió | Viselkedés |
|---|---|
| Wi-Fi → mobilnet | Folyamatban lévő letöltés/feltöltés folytatódik (nem szakad meg) |
| Mobilnet → nincs hálózat | Pending requestek queue-ba kerülnek, hálózat visszatértekor automatikus szinkronizáció |
| Nincs hálózat → Wi-Fi | Szinkronizáció automatikusan elindul: pending uploads, draft kérelmek, ügy frissítések |
| Repülőgép mód → ki | Ugyanaz mint hálózat visszatérés |
| VPN bekapcsol | Ha certificate pinning sikertelen a VPN miatt → figyelmeztetés, nem blokkolás |

### 9.3 App lifecycle edge case-ek

| Szcenárió | Viselkedés |
|---|---|
| App háttérbe kerül wizard közben | Állapot megőrzés (minden input mező értéke). 30 perc után session lejár → draft mentés → LOG-01. |
| App force-quit wizard közben | Legutóbbi autosave pont visszaáll (2 percenként + lépés váltáskor). |
| App háttérbe kerül fizetés közben | SimplePay browser-ben folytatódik. Callback ugyanúgy működik (universal link / deep link). |
| App háttérbe kerül fájl feltöltés közben | Background upload folytatódik. |
| App háttérbe kerül térkép letöltés közben | Background download folytatódik. |
| Rendszer memória figyelmeztetés | AR mód: csökkentett minőség. Térkép: tile cache flush (offline tile-ok megmaradnak). |
| App update közben aktív session | Az új verzió indításakor: migráció ha szükséges, session megmarad ha a token még érvényes. |
| Eszköz újraindítás | Bejelentkezés szükséges (biometrikus ha volt session). Draft-ok megmaradnak. |

### 9.4 Autosave és draft kezelés

A wizard állapota automatikusan mentődik 2 percenként és minden lépésváltáskor. App indításkor ha van befejezetlen draft → `AlertDialog`: „Befejezetlen kérelem. Folytatja?" A vázlatok 7 napnál régebben automatikusan törlődnek.

### 9.5 Konkurencia és szinkronizáció

| Szcenárió | Viselkedés |
|---|---|
| Ugyanaz az ügy két eszközön nyitva | Last-write-wins (szerver elsőbbség). A második eszköz pull-to-refresh-nél kapja az új állapotot. |
| Üzemeltető közben lezárja az ügyet | A felhasználó az ügy megnyitásakor kapja a frissített státuszt. Ha épp hiánypótlást tölt → beküldéskor 422 → „Az ügy közben lezárásra került." |
| Szerver díjtáblázat frissül wizard közben | Az összegzés oldalon (EGY-04) újra lekéri a díjat. Ha változott → figyelmeztetés. |
| Üzemeltető API frissül (új üzemeltető regisztrál) | A terület kijelölés (EGY-02) mindig friss API-t hív, nem cache-elt. |

### 9.6 Rate limiting és abuse prevention

Korlátok:

| Művelet | Limit |
|---|---|
| API hívások | 100 request / perc / felhasználó |
| Fájl feltöltés | 10 request / perc / felhasználó |
| Keresés | 30 request / perc / felhasználó |
| Kérelem beküldés | 5 / óra / felhasználó |
| SimplePay init | 3 / 10 perc / felhasználó (dupla fizetés megelőzés) |

Rate limit túllépés → 429 Too Many Requests → Kliens: „Túl sok kérés. Kérjük várjon {retryAfter} másodpercet." → „Újra" gomb a visszaszámlálás után aktívvá válik.

### 9.7 Adatvédelem és GDPR edge case-ek

| Szcenárió | Viselkedés |
|---|---|
| Felhasználó adattörlést kér (PROF-01) | Confirm dialog (kétszintű) → 72 órás türelmi idő → végleges törlés. Aktív ügyek figyelmeztetés: „Aktív ügyei vannak, a törlés után nem férhet hozzájuk." |
| Felhasználó adatexportot kér | JSON export letöltés (ügyeim, dokumentumok, fizetések). 24 órán belül elkészül. |
| Screenshot/screen recording AR módban | Engedélyezett (felhasználó saját adata). Nem blokkoljuk. |
| Harmadik fél hozzáférés (megosztott eszköz) | Biometrikus zár véd. Ha nincs biometrikus → PIN kód opció a Profilban. |

### 9.8 Accessibility edge case-ek

| Szcenárió | Viselkedés |
|---|---|
| VoiceOver/TalkBack aktív a térképen | Térkép: „Térkép. Duplán koppintson és húzza a navigáláshoz." + vezetékeknél: „Gázvezeték, FŐGÁZ, 160mm, koppintson a részletekért." |
| VoiceOver/TalkBack aktív AR módban | AR nem akadálymentes → fallback: „Az AR mód vizuális. A térképen megtekintheti a vezeték adatokat." + navigáció MAP-01 |
| Dynamic Type: extra large text | Minden képernyő tesztelt 200%-os szövegmérettel. Horizontálisan nem csúszik ki. |
| Reduced Motion beállítás | Animációk kikapcsolva (onboarding swipe → tap only, lottie animációk → statikus kép). |
| Színvak mód | A szakági rétegek nemcsak színnel, hanem vonalstílussal is megkülönböztethetők (szaggatott/folytonos/pontozott). |

---

## 10. Biztonság

- **HTTPS** (TLS 1.3) minden kommunikációra
- **Certificate pinning** az e-közmű backend felé
- **Token tárolás:** `flutter_secure_storage` (Keychain iOS / EncryptedSharedPreferences Android)
- **Lokális adatok:** `drift` + `sqlcipher_flutter_libs` (titkosított SQLite)
- **Jailbreak/root detektálás:** figyelmeztetés (nem blokkolás)
- **Biometrikus zár:** Face ID / Touch ID / fingerprint (30 perc inaktivitás után)
- **Naplózás:** Tokenek, jelszavak, személyes adatok soha nem kerülnek a naplókba
- **API kulcsok:** Build paraméterként injektálva, soha nem a forráskódban
- **GDPR:** adattörlés kérés a Profilból, személyes adatok nem tárolódnak lokálisan
- **OWASP Mobile Top 10:** audit minden release előtt

---

## 11. Design system

### 11.1 Színpaletta

| Szín | Kód | Használat |
|---|---|---|
| Elsődleges kék | `#2E86C1` | Gombok, aktív elemek, linkek |
| Elsődleges kék világos | `#5DADE2` | Hover, pressed state |
| Másodlagos narancs | `#E67E22` | Kiemelések, figyelmeztetések |
| Narancs világos | `#F5B041` | Warning badges |
| Siker zöld | `#27AE60` | Sikeres műveletek |
| Hiba piros | `#E74C3C` | Hibák, törlés, sürgős figyelmeztetések |
| Lila | `#8E44AD` | Csatorna szín |
| Háttér | `#0A0E1A` | Fő háttérszín |
| Surface | `#0E1220` | Alsó rétegek |
| Kártya | `#141929` | Kártyák, panelek háttere |
| Border | `#2A3045` | Szegélyek |
| Szöveg elsődleges | `#F8F9FA` | Fő szöveg |
| Szöveg másodlagos | `#8B95A5` | Kiegészítő szöveg |
| Szöveg harmadlagos | `#4A5568` | Halvány szöveg |

**Szakági színek:** Gáz: `#F1C40F`, Víz: `#3498DB`, Csatorna: `#8E44AD`, Elektromos: `#E74C3C`, Telekom: `#2ECC71`

### 11.2 Tipográfia

- **Betűtípus:** Google Fonts Roboto (platform-adaptív)
- **Méretek:** Cím: 20px bold, Szöveg: 13–15px regular, Mező címke: 11px, Badge: 9–10px

### 11.3 Komponensek

- **Button:** primary (kitöltött), secondary (outline), text-only, destructive (piros)
- **Card:** border-radius 12–14px, 1px border, árnyék opcionális
- **TabBar:** 5 tab, ikon + label, aktív: primary szín
- **Progress:** lineáris sáv + lépésjelzők (wizard)
- **StatusBadge:** színkódolt lekerekített pill
- **Pill/Chip:** toggle-állapot szűrőkhöz
- **Toast/Snackbar:** rövid visszajelzések (3mp auto-dismiss)
- **Bottom Sheet:** térkép info panel, rétegkapcsoló

---

## 12. Nem-funkcionális követelmények

### 12.1 Teljesítmény

| Metrika | Célérték | Mérési mód |
|---|---|---|
| Cold start | < 3 mp | Splash-től első renderelésig |
| Képernyő betöltés | < 2 mp | API hívástól renderelésig |
| Tile betöltés | < 1 mp | Request-től megjelenésig |
| AR FPS | ≥ 30 FPS | Core AR loop |
| Keresés válaszidő | < 500 ms | Input-tól eredményig |
| Fájl feltöltés (10 MB) | < 15 mp | 4G hálózaton |
| Offline térkép megnyitás | < 500 ms | Lokális MBTiles olvasás |

### 12.2 Akadálymentesség

- WCAG 2.1 AA szint
- VoiceOver / TalkBack támogatás
- Min. érintési terület: 48×48 (Flutter Material default)
- Színkontraszt: ≥ 4.5:1
- Dynamic Type / font scaling

### 12.3 Lokalizáció

- Alapnyelv: magyar (hu-HU)
- Későbbi: angol (en-US), német (de-DE)
- Összes szöveg `app_hu.arb` / `app_en.arb` (Flutter intl)
- Dátum: 2026.02.12 (magyar formátum), Pénznem: Ft

---

## 13. Üzleti modell

### 13.1 Előfizetési szintek

| Funkció | Ingyenes | Alap (4.990 Ft/év) | Prémium (24.990 Ft/év) |
|---|---|---|---|
| Közműtérkép | ✓ (korlátozott) | ✓ | ✓ |
| Keresés | ✓ | ✓ | ✓ |
| Vezeték részletek | — | ✓ | ✓ |
| Kérelem indítás | — | ✓ | ✓ |
| Ügykövetés + push | — | ✓ | ✓ |
| Offline térképek | — | 1 terület | Korlátlan |
| AR mód | — | — | ✓ |
| Védőtávolság figyelmeztetés | — | — | ✓ |
| Mérőeszköz | — | — | ✓ |
| Statisztikák | — | — | ✓ |

Az előfizetések az App Store és Google Play felületén kezelhetők (in-app purchase). A közműegyeztetési díjak (19.050 Ft / 57.150 Ft) külön fizetendők, SimplePay-en keresztül — ezeket a 314/2012. Korm. rendelet határozza meg.

### 13.2 Bevételi források

- Előfizetési díjak (In-App Purchase: Apple / Google)
- Rendszerhasználati díjak (15.000 / 45.000 Ft per kérelem — jogszabályi)

---

## 14. Fejlesztési ütemterv

| Fázis | Időszak | Hetek | Fő deliverable-ök |
|---|---|---|---|
| **F1: Alap** | 2026 Q2–Q3 | 16 | Login (ÜK+/DÁP), térkép 5 réteggel, keresés, kérelem wizard, SimplePay, ügykövetés, push |
| **F2: Terepi** | 2026 Q3–Q4 | 12 | Hiánypótlás, offline cache, geotag fotó, mérőeszköz, profil |
| **F3: AR** | 2026 Q4–2027 Q1 | 12 | AR mód, védőtávolság, LiDAR, AR Premium |
| **F4: Skálázás** | 2027 Q1–Q2 | 8 | Teljesítmény, akadálymentesség, lokalizáció (EN/DE), publish |

### 14.1 Csapatstruktúra

| Szerep | Létszám | Kompetenciák |
|---|---|---|
| Flutter fejlesztő (senior) | 2–3 fő | Dart, flutter_map, BLoC/Cubit, platform channels (AR) |
| Backend fejlesztő | 2 fő | Node.js/TypeScript, PostgreSQL, REST API, integrációk |
| UX/UI designer | 1 fő | Mobil design, design system, prototípus |
| QA mérnök | 1 fő | Manuális és automatizált tesztelés |
| DevOps | 1 fő (részmunkaidő) | CI/CD, monitoring, App Store / Play Store deploy |
| Product Owner | 1 fő | Backlog kezelés, stakeholder management |

---

## 15. Teszt stratégia

### 15.1 Tesztelési szintek

- **Unit tesztek:** üzleti logika, EOV↔WGS84, validáció, deadline számítás
- **Integrációs tesztek:** API, SimplePay callback, ÜK+ flow
- **UI tesztek:** XCTest / Espresso — kritikus user journey-k
- **Teljesítmény tesztek:** térkép, AR FPS, offline
- **Biztonsági audit:** OWASP Mobile Top 10
- **UAT:** valós tervezőkkel, terepen

### 15.2 Globális elfogadási kritériumok

- Code coverage: ≥ 70%
- 0 kritikus (P0) bug élesítéskor
- Crash-free rate: ≥ 99.5%
- App Store rating: ≥ 4.0
- WCAG 2.1 AA teljesülés

---

## 16. Kockázatok

| Kockázat | Valószínűség | Hatás | Mitigáció |
|---|---|---|---|
| e-közmű API nem elérhető / változik | Közepes | Magas | Adapter layer, mockok, korai integrációs teszt |
| AR pontosság < 1m | Magas | Közepes | LiDAR preferálás, felhasználói figyelmeztetés |
| Ügyfélkapu+ API változás | Alacsony | Magas | OpenID Connect szabvány, DÁP fallback |
| SimplePay SDK inkompatibilitás | Alacsony | Magas | OTP egyeztetés, korai SDK integráció |
| EOV ↔ WGS84 transzformációs hiba | Közepes | Magas | proj4 validáció, referencia pontok |
| App Store elutasítás | Alacsony | Közepes | Apple/Google guidelines korai review |
| Offline adatok elavulnak | Közepes | Alacsony | 30 napos frissítési emlékeztető |
| Jogszabályi díjváltozás | Alacsony | Alacsony | Server-side konfiguráció |

---

## 17. Függelékek

### A. Képernyő-azonosítók

| ID | Név | Csoport | Tab |
|---|---|---|---|
| ONB-01 | Bemutató 1/3 | Onboarding | — |
| ONB-02 | Bemutató 2/3 | Onboarding | — |
| ONB-03 | Engedélyek 3/3 | Onboarding | — |
| LOG-01 | Bejelentkezés | Onboarding | — |
| HOME-01 | Főoldal | Fő | Főoldal |
| NOTIF-01 | Értesítések | Fő | Főoldal |
| MAP-01 | Közműtérkép | Fő | Térkép |
| SRCH-01 | Keresés | Fő | Térkép |
| PIPE-01 | Vezeték részletek | Fő | Térkép |
| OFFL-01 | Offline térképek | Fő | Térkép |
| AR-01 | AR Mód | Fő | AR |
| EGY-01 | Típusválasztás | Egyeztetés | Főoldal |
| EGY-02 | Terület | Egyeztetés | Főoldal |
| EGY-03 | Dokumentumok | Egyeztetés | Főoldal |
| EGY-04 | Összegzés + fizetés | Egyeztetés | Főoldal |
| PAY-OK | Sikeres fizetés | Egyeztetés | — |
| UGY-01 | Ügyeim lista | Ügykezelés | Ügyeim |
| UGY-02 | Ügy részletei | Ügykezelés | Ügyeim |
| HPOT-01 | Hiánypótlás | Ügykezelés | Ügyeim |
| PDF-01 | PDF előnézet | Ügykezelés | Ügyeim |
| PROF-01 | Profil | Profil | Profil |
| EMPTY-01 | Üres állapot | Állapot | Ügyeim |
| ERR-01 | Hiba (offline) | Állapot | Térkép |

### B. Kapcsolódó fájlok

- `ekozmu-wireframe-standalone.html` — Interaktív wireframe (22 képernyő)
- `E-Kozmu_Mobil_CEO_Prezentacio.html` — CEO prezentáció (6 mockup + BPMN)
- `E-Kozmu_Mobil_Koncepcio.docx` — Koncepció dokumentum

# E-Közmű Mobil — Wireframe képernyő térkép

> Ez a dokumentum a specifikáció képernyő-azonosítóit köti össze a wireframe prototípussal.
> A wireframe fájl: `ekozmu-wireframe-standalone.html` (interaktív, 22 képernyő)
>
> **AI fejlesztőknek:** Ha képernyőt implementálsz, keresd meg az adott ID-t ebben a dokumentumban,
> és implementáld az összes felsorolt UI elemet. A wireframe-et a böngészőben nyisd meg a vizuális referenciáért.

---

## Wireframe navigáció struktúra

```
ekozmu-wireframe-standalone.html
├── Onboarding (4 képernyő)
│   ├── „Bemutató 1/3"        → ONB-01
│   ├── „Bemutató 2/3"        → ONB-02
│   ├── „Engedélyek 3/3"      → ONB-03
│   └── „Bejelentkezés"       → LOG-01
├── Főképernyők (7 képernyő)
│   ├── „Főoldal"             → HOME-01
│   ├── „Értesítések"         → NOTIF-01
│   ├── „Közműtérkép"         → MAP-01
│   ├── „Keresés"             → SRCH-01
│   ├── „Vezeték részletek"   → PIPE-01
│   ├── „Offline térképek"    → OFFL-01
│   └── „AR Mód"             → AR-01
├── Workflow (8 képernyő)
│   ├── „1. Típusválasztás"   → EGY-01
│   ├── „2. Terület"          → EGY-02
│   ├── „3. Dokumentumok"     → EGY-03
│   ├── „4. Összegzés + fizetés" → EGY-04
│   ├── „Fizetés sikeres"     → PAY-OK
│   ├── „Ügyeim lista"        → UGY-01
│   ├── „Ügy részletei"       → UGY-02
│   └── „Hiánypótlás"        → HPOT-01
├── Állapotok (3 képernyő)
│   ├── „PDF előnézet"        → PDF-01
│   ├── „Üres állapot"        → EMPTY-01
│   └── „Hiba állapot"        → ERR-01
└── (Profil)
    └── „Profil"              → PROF-01
```

---

## Részletes UI elem leltár képernyőnként

### ONB-01 — Bemutató 1/3: „Közművezetékek a zsebében"

| # | UI elem | Típus | Wireframe viselkedés |
|---|---------|-------|---------------------|
| 1 | Háttér illusztráció | Image | Térkép ikon vonalakkal |
| 2 | Főcím | Text (20px bold) | „Közművezetékek a zsebében" |
| 3 | Leírás | Text (14px) | Gáz, víz, csatorna, elektromos, telekom szöveg |
| 4 | Progress dots | 3 dot indicator | 1. aktív (kitöltött), 2-3 üres |
| 5 | „Tovább" gomb | Button (primary) | → ONB-02 |
| 6 | „Kihagyás" link | Text button (szürke) | → LOG-01 |

### ONB-02 — Bemutató 2/3: „Kérelmezzen mobilról"

| # | UI elem | Típus | Wireframe viselkedés |
|---|---------|-------|---------------------|
| 1 | Illusztráció | Image | Telefon push notification ikonnal |
| 2 | Főcím | Text (20px bold) | „Kérelmezzen mobilról" |
| 3 | Leírás | Text (14px) | 4 lépéses folyamat, push értesítések |
| 4 | Progress dots | 3 dot indicator | 2. aktív |
| 5 | „Tovább" gomb | Button (primary) | → ONB-03 |
| 6 | „Kihagyás" link | Text button | → LOG-01 |

### ONB-03 — Engedélyek 3/3

| # | UI elem | Típus | Wireframe viselkedés |
|---|---------|-------|---------------------|
| 1 | Cím | Text (20px bold) | „Engedélyek" |
| 2 | Helymeghatározás toggle | Toggle + ikon + leírás | Default: BE |
| 3 | Kamera toggle | Toggle + ikon + leírás | Default: BE |
| 4 | Push értesítések toggle | Toggle + ikon + leírás | Default: BE |
| 5 | Progress dots | 3 dot indicator | 3. aktív |
| 6 | „Bejelentkezés" gomb | Button (primary) | → LOG-01 |

### LOG-01 — Bejelentkezés

| # | UI elem | Típus | Wireframe viselkedés |
|---|---------|-------|---------------------|
| 1 | App logó | Image | E-Közmű Mobil logó |
| 2 | App név | Text (24px bold) | „E-Közmű Mobil" |
| 3 | ÜK+ gomb | Button (primary, kék) | „Bejelentkezés Ügyfélkapu+-szal" |
| 4 | DÁP gomb | Button (secondary, outline) | „Bejelentkezés DÁP-pal" |
| 5 | „Folytatás bejelentkezés nélkül" | Text link (szürke) | → MAP-01 (korlátozott) |
| 6 | ÁSZF link | Text link (kis betű) | Külső URL |
| 7 | Adatkezelési tájékoztató link | Text link (kis betű) | Külső URL |

### HOME-01 — Főoldal (Dashboard)

| # | UI elem | Típus | Wireframe viselkedés |
|---|---------|-------|---------------------|
| 1 | „Üdvözöljük" fejléc | Text (20px bold) | Felhasználó név nélkül a wireframe-ben |
| 2 | Értesítés ikon | Icon button + badge | 🔔 badge-dzsel (szám) |
| 3 | Gyorselérési tile: Közműtérkép | Card (2×2 grid) | Ikon + cím, → MAP-01 |
| 4 | Gyorselérési tile: AR Mód | Card | Ikon + cím, → AR-01 |
| 5 | Gyorselérési tile: Új egyeztetés | Card | Ikon + cím, → EGY-01 |
| 6 | Gyorselérési tile: Ügyeim | Card | Ikon + cím, → UGY-01 |
| 7 | „Aktív ügyek" szekció cím | Text (16px bold) | |
| 8 | Ügy kártya (× max 5) | List item: ID, típus, helyszín, státusz badge | → UGY-02 |
| 9 | Figyelmeztetési kártya | Card (narancs/piros szegély) | Hiánypótlási határidő |
| 10 | TabBar | 5 tab (Főoldal aktív) | Lent, fix |

### NOTIF-01 — Értesítések

| # | UI elem | Típus | Wireframe viselkedés |
|---|---------|-------|---------------------|
| 1 | Fejléc: „Értesítések" | Text + vissza gomb | ← HOME-01 |
| 2 | „Mind olvasott" | Text button (jobb felső) | Minden olvasottnak jelöl |
| 3 | „Ma" csoport fejléc | Section header | |
| 4 | Értesítés kártya (×N) | Card: ikon, cím, leírás, időbélyeg | Olvasatlan: kék pont |
| 5 | „Tegnap" csoport fejléc | Section header | |
| 6 | „Korábbi" csoport fejléc | Section header | |

### MAP-01 — Közműtérkép

| # | UI elem | Típus | Wireframe viselkedés |
|---|---------|-------|---------------------|
| 1 | Teljes képernyős térkép | MapView | Sötét alaptérkép |
| 2 | Keresősáv (felül) | Search bar | „Cím vagy HRSZ keresés..." → SRCH-01 |
| 3 | Rétegek gomb | FAB (jobb) | Rétegválasztó megnyitás |
| 4 | Pozíció gomb | FAB (jobb) | GPS-re centerezés |
| 5 | Mérés gomb | FAB (jobb) | Mérőeszköz aktiválás |
| 6 | Offline gomb | FAB (jobb) | → OFFL-01 |
| 7 | Szakági rétegek (overlay) | Színezett vonalak | Sárga/kék/lila/piros/zöld |
| 8 | Alsó info panel | Bottom sheet | Helyszín + HRSZ + érintett szakágak |
| 9 | TabBar | 5 tab (Térkép aktív) | |

### SRCH-01 — Keresés

| # | UI elem | Típus | Wireframe viselkedés |
|---|---------|-------|---------------------|
| 1 | Keresőmező | TextInput (auto-focus) | Billentyűzet megjelenik |
| 2 | Találati lista | List: cím, HRSZ, kerület | Típus badge: „Cím" / „HRSZ" |
| 3 | „Korábbi keresések" szekció | Section | Max 10 elem |
| 4 | Találat koppintás | Navigation | → MAP-01 (zoom to) |

### PIPE-01 — Vezeték részletek

| # | UI elem | Típus | Wireframe viselkedés |
|---|---------|-------|---------------------|
| 1 | Fejléc + vissza gomb | Nav bar | Szakág ikon + név |
| 2 | Szakág badge | Colored pill | „Gáz — NKP" |
| 3 | Műszaki adatok tábla | Key-value list | Átmérő, anyag, nyomás, mélység, stb. |
| 4 | Üzemeltető szekció | Card | Név, telefon, email |
| 5 | Védőtávolság kártya | Card (sárga/piros) | Távolság + figyelmeztetés szöveg |
| 6 | „Egyeztetés indítása" gomb | Button (primary) | → EGY-01 |
| 7 | „Fénykép" gomb | Button (secondary) | Kamera (geotag) |

### OFFL-01 — Offline térképek

| # | UI elem | Típus | Wireframe viselkedés |
|---|---------|-------|---------------------|
| 1 | Fejléc + vissza gomb | Nav bar | „Offline térképek" |
| 2 | Letöltött területek lista | List | Név, méret, állapot badge |
| 3 | Állapot badge | Pill | „Aktuális" (zöld) / „Frissítendő" (narancs) |
| 4 | Terület törlése | Swipe action | Piros törlés gomb |
| 5 | „Új terület letöltése" gomb | Button (primary) | Térkép kijelölés |

### AR-01 — AR Mód

| # | UI elem | Típus | Wireframe viselkedés |
|---|---------|-------|---------------------|
| 1 | Kamera nézet (teljes képernyő) | ARView / Camera | |
| 2 | Szűrő badge-ek (felül) | Horizontal scroll chips | Gáz, víz, csatorna, stb. |
| 3 | Overlay vezetékek | 3D/2D vonalak | Színkódolva |
| 4 | Info popup | Floating card | Vezeték adatok (koppintásra) |
| 5 | Védőtávolság figyelmeztetés | Banner (piros, felül) | „⚠ Nagynomyású vezeték — 2.3m" |
| 6 | Fénykép gomb | FAB (alul jobb) | Geotag-elt fotó |
| 7 | Bezárás gomb | Icon button (bal felső) | ← Előző képernyő |

### EGY-01 — 1. Típusválasztás

| # | UI elem | Típus | Wireframe viselkedés |
|---|---------|-------|---------------------|
| 1 | Fejléc: „Új egyeztetés" | Nav bar + X bezárás | |
| 2 | Progress bar | 4 lépés, 1. aktív | |
| 3 | Típus kártyák (×3) | Radio card | Típus + díj + leírás |
| 4 | „Tovább" gomb | Button (primary) | Csak kiválasztás után aktív |

### EGY-02 — 2. Terület kijelölése

| # | UI elem | Típus | Wireframe viselkedés |
|---|---------|-------|---------------------|
| 1 | Progress bar | 4 lépés, 2. aktív | |
| 2 | Mini térkép | MapView (kisebb) | Polygon kijelölés |
| 3 | Település mező | TextInput + autocomplete | |
| 4 | HRSZ mező | TextInput | |
| 5 | „Érintett üzemeltetők" lista | List (auto, nem szerkeszthető) | Zöld pipa ikonnal |
| 6 | „Vissza" / „Tovább" gombok | Button pair | |

### EGY-03 — 3. Dokumentumfeltöltés

| # | UI elem | Típus | Wireframe viselkedés |
|---|---------|-------|---------------------|
| 1 | Progress bar | 4 lépés, 3. aktív | |
| 2 | Upload zóna | Dashed border area | Tap to upload |
| 3 | Támogatott formátumok | Text (szürke) | „PDF, DXF, JPG, PNG (max 50MB)" |
| 4 | Feltöltött fájlok lista | List: fájlnév, méret, státusz | ✓ / ⚠️ ikon |
| 5 | „Helyszíni fénykép" gomb | Button (secondary + kamera ikon) | Kamera megnyitás |
| 6 | „Vissza" / „Tovább" gombok | Button pair | Min 1 fájl kell |

### EGY-04 — 4. Összegzés + fizetés

| # | UI elem | Típus | Wireframe viselkedés |
|---|---------|-------|---------------------|
| 1 | Progress bar | 4 lépés, 4. aktív | |
| 2 | Összegző kártya | Card | Típus, helyszín, HRSZ, üzemeltetők, dokumentumok |
| 3 | Figyelmeztetési kártya | Card (narancs) | Ha van validációs warning |
| 4 | Rendszerhasználati díj | Text | „15.000 Ft" |
| 5 | ÁFA (27%) | Text | „4.050 Ft" |
| 6 | Összesen | Text (bold, nagy) | „19.050 Ft" |
| 7 | Kártyaválasztó | Selector | Mentett / új kártya |
| 8 | ÁSZF checkbox | Checkbox + link | Kötelező |
| 9 | „Fizetés és beküldés" gomb | Button (primary, accent) | Összeggel: „Fizetés: 19.050 Ft" |

### PAY-OK — Fizetés sikeres

| # | UI elem | Típus | Wireframe viselkedés |
|---|---------|-------|---------------------|
| 1 | Zöld pipa ikon | Animation / Image | Nagy, középen |
| 2 | „Fizetés sikeres" | Text (20px bold, zöld) | |
| 3 | Ügyazonosító | Text (mono) | „EK-2026-04852" |
| 4 | Tranzakciószám | Text | SimplePay ID |
| 5 | Tájékoztatás | Text (szürke) | „8 napon belül nyilatkoznak" |
| 6 | „Ügyeim" gomb | Button (primary) | → UGY-01 |
| 7 | „Főoldal" gomb | Button (secondary) | → HOME-01 |

### UGY-01 — Ügyeim lista

| # | UI elem | Típus | Wireframe viselkedés |
|---|---------|-------|---------------------|
| 1 | Fejléc: „Ügyeim" | Nav bar | |
| 2 | Szűrő pill-ek | Horizontal chips | Összes / Aktív / Lezárt |
| 3 | Ügy kártya (×N) | Card | ID, típus, dátum, helyszín, státusz badge, progress bar |
| 4 | FAB: „+" gomb | Floating action button | → EGY-01 |
| 5 | TabBar | 5 tab (Ügyeim aktív) | |

### UGY-02 — Ügy részletei

| # | UI elem | Típus | Wireframe viselkedés |
|---|---------|-------|---------------------|
| 1 | Fejléc + vissza gomb | Nav bar | Ügyazonosító |
| 2 | Státusz kártya | Card | Státusz badge + progress bar + hátralévő napok |
| 3 | Üzemeltetői nyilatkozatok | List | Üzemeltetőnként: név, szakág ikon, státusz, dátum |
| 4 | „Hiánypótlás" action | List item (piros) | → HPOT-01 (ha supplement_needed) |
| 5 | Idővonal (timeline) | Vertical timeline | Kronologikus események |
| 6 | „PDF letöltés" gomb | Button | → PDF-01 (ha closed_success) |
| 7 | „Térkép nézet" gomb | Button (secondary) | → MAP-01 (zoom to area) |

### HPOT-01 — Hiánypótlás

| # | UI elem | Típus | Wireframe viselkedés |
|---|---------|-------|---------------------|
| 1 | Fejléc + vissza gomb | Nav bar | „Hiánypótlás" |
| 2 | Sürgősségi kártya | Card (piros szegély) | Határidő számláló: „Még 12 nap" |
| 3 | Üzemeltető kérése | Card | Kérés szöveg, diszpécser név, dátum |
| 4 | Dokumentumfeltöltés zóna | Upload area | Ugyanaz mint EGY-03 |
| 5 | „Helyszíni fotó" gomb | Button + kamera ikon | Geotag-elt fotó |
| 6 | Megjegyzés mező | TextArea | Szabad szöveg |
| 7 | „Hiánypótlás beküldése" gomb | Button (primary) | POST /supplement |

### PDF-01 — PDF előnézet

| # | UI elem | Típus | Wireframe viselkedés |
|---|---------|-------|---------------------|
| 1 | Fejléc + vissza gomb | Nav bar | „Nyilatkozat" |
| 2 | Státusz badge | Pill (zöld) | „Lezárt — Nyilatkozat kiadva" |
| 3 | Érvényesség | Text | „Érvényes: 2025.12.15 — 2026.12.15" |
| 4 | PDF megjelenítő | PDFView (görgethető) | Inline renderelés |
| 5 | „Letöltés" gomb | Button (primary) | Files / Downloads |
| 6 | „Megosztás" gomb | Button (secondary) | Share Sheet / Intent |

### PROF-01 — Profil

| # | UI elem | Típus | Wireframe viselkedés |
|---|---------|-------|---------------------|
| 1 | Felhasználó név + monogram | Avatar + text | |
| 2 | Előfizetés típus | Badge | „Prémium" / „Alap" / „Ingyenes" |
| 3 | Menü lista | Settings list | 7 elem (ld. spec) |
| 4 | „Kijelentkezés" gomb | Button (destructive) | Confirm → LOG-01 |
| 5 | Verzió szám | Text (szürke, alul) | „v1.0.0 (build 42)" |

### EMPTY-01 — Üres állapot

| # | UI elem | Típus | Wireframe viselkedés |
|---|---------|-------|---------------------|
| 1 | Illusztráció | Image | Üres mappa ikon |
| 2 | Szöveg | Text | „Még nincs egyeztetési ügye" |
| 3 | CTA gomb | Button (primary) | → EGY-01 |

### ERR-01 — Hiba állapot (offline)

| # | UI elem | Típus | Wireframe viselkedés |
|---|---------|-------|---------------------|
| 1 | Illusztráció | Image | Wi-Fi off ikon |
| 2 | Főszöveg | Text (bold) | „Nincs internetkapcsolat" |
| 3 | Alszöveg | Text (szürke) | „Az offline térképek továbbra is elérhetők" |
| 4 | „Offline térképek" link | Text button | → OFFL-01 |
| 5 | „Újrapróbálkozás" gomb | Button (primary) | Hálózat újra ellenőrzés |

---

## Használati útmutató AI fejlesztőknek

### Képernyő implementálásakor:

1. Keresd meg a **képernyő ID-t** (pl. `EGY-03`) ebben a dokumentumban
2. Nézd meg az **UI elem leltárt** — minden felsorolt elemet implementálj
3. Nyisd meg a `ekozmu-wireframe-standalone.html` fájlt böngészőben a **vizuális referenciáért**
4. Olvasd el a **specifikáció** megfelelő szekciójét az üzleti logikáért és negatív ágakért
5. Használd a **mock-data.json** fájlt fejlesztés közbeni teszteléshez
6. Kövesd a **CLAUDE.md** kódolási szabályokat

### Fájl hivatkozások:

| Dokumentum | Elérés | Mit tartalmaz |
|-----------|--------|--------------|
| Ez a fájl | `docs/WIREFRAME_MAP.md` | Képernyő → UI elem mapping |
| Specifikáció | `docs/E-Kozmu_Mobil_Specifikacio.md` | Logika, API, negatív ágak |
| Sequence diagramok | `docs/SEQUENCE_DIAGRAMS.md` | Rendszer-interakciók időrendje |
| CLAUDE.md | `docs/CLAUDE.md` | Kódolási szabályok |
| Mock adatok | `fixtures/mock-data.json` | Teszt adatok |
| Függőségek | `docs/DEPENDENCIES.md` | Pontos verziók |
| Wireframe (interaktív) | `ekozmu-wireframe-standalone.html` | Vizuális referencia |
| CEO prezentáció | `E-Kozmu_Mobil_CEO_Prezentacio.html` | Kontextus, vision |

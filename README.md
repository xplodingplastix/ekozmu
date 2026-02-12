# E-Közmű Mobil — Specifikációs csomag

> AI-alapú fejlesztéshez optimalizált dokumentáció csomag.

## Fájlstruktúra

```
ekozmu-spec-pack/
├── docs/
│   ├── E-Kozmu_Mobil_Specifikacio.md   ← FŐ DOKUMENTUM (2000+ sor)
│   │   Teljes specifikáció: adatmodellek, 22 képernyő,
│   │   API endpointok, negatív ágak, offline architektúra
│   │
│   ├── SEQUENCE_DIAGRAMS.md            ← Mermaid diagramok (7 db)
│   │   Auth flow, token refresh, wizard, fizetés,
│   │   hiánypótlás, offline sync, push deep link
│   │
│   ├── CLAUDE.md                       ← Projekt szabályok AI-nak
│   │   Coding standards, architektúra, git workflow,
│   │   képernyő implementáció checklist
│   │
│   ├── DEPENDENCIES.md                 ← Függőségek pontos verziókkal
│   │   iOS SPM, Android Gradle, Backend npm
│   │
│   └── WIREFRAME_MAP.md               ← Képernyő → UI elem leltár
│       22 képernyő minden UI elemével,
│       wireframe hivatkozásokkal
│
├── fixtures/
│   └── mock-data.json                  ← Teszt adatok (minden modell)
│       3 user, 5 operator, 3 case (aktív/hiánypótlás/lezárt),
│       6 notification, 5 pipeline, keresési eredmények,
│       díjtáblázat, EOV referencia pontok, API hibaválaszok
│
└── README.md                           ← Ez a fájl
```

## Használat AI fejlesztőeszközökkel

### Claude Code
```bash
# A CLAUDE.md-t másold a projekt gyökerébe
cp docs/CLAUDE.md /path/to/project/CLAUDE.md

# A specifikációt és a mock adatokat add kontextusba
claude "Implementáld a HOME-01 képernyőt iOS SwiftUI-ban. 
       Olvasd el a docs/E-Kozmu_Mobil_Specifikacio.md HOME-01 szekciót,
       a docs/WIREFRAME_MAP.md HOME-01 UI elem leltárt,
       és használd a fixtures/mock-data.json teszt adatokat."
```

### Cursor
1. Nyisd meg a projektet Cursorban
2. A `docs/` mappa tartalmát `.cursorrules`-ba vagy kontextusba add
3. Képernyőnként adj promptot a specifikáció hivatkozásával

### Copilot Workspace
1. Add hozzá a `docs/E-Kozmu_Mobil_Specifikacio.md` fájlt az Issue-hoz
2. A Workspace automatikusan feldolgozza

## Javasolt fejlesztési sorrend

1. **Projekt setup:** `DEPENDENCIES.md` alapján konfiguráld a buildet
2. **Core réteg:** Adatmodellek + API kliens + Token kezelés
3. **F1 képernyők:** LOG-01 → HOME-01 → MAP-01 → EGY-01..04 → UGY-01..02
4. **F2 képernyők:** HPOT-01 → OFFL-01 → PROF-01
5. **F3 képernyők:** AR-01
6. **Állapotok:** EMPTY-01, ERR-01

## Összefoglaló számok

| Metrika | Érték |
|---------|-------|
| Képernyők | 22 (+ 3 állapot) |
| API endpointok | 15 |
| Adatmodellek | 8 |
| Sequence diagramok | 7 |
| Elfogadási kritériumok | 165 checkbox |
| Negatív ágak | ~100 edge case |
| Mock adat entitások | 25+ |
| Teljes dokumentáció | ~4000 sor |

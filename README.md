# E-Közmű Mobil

Közműegyeztetési mobilalkalmazás — a 314/2012. (XI. 8.) Korm. rendelet szerinti e-közmű rendszer mobil interfésze.

**Tech stack:** Flutter/Dart (cross-platform iOS + Android)

## 🔗 Élő demók

- **[CEO Prezentáció](https://xplodingplastix.github.io/ekozmu/)** — 6 phone mockup + BPMN folyamat
- **[Wireframe prototípus](https://xplodingplastix.github.io/ekozmu/wireframe)** — 22 interaktív képernyő

## 📁 Projekt struktúra

```
ekozmu/
├── CLAUDE.md                     ← AI fejlesztőeszköz szabályok (Claude Code, Cursor)
├── index.html                    ← GitHub Pages: CEO prezentáció
├── wireframe/
│   └── index.html                ← GitHub Pages: interaktív wireframe (22 képernyő)
├── docs/
│   ├── spec/
│   │   ├── E-Kozmu_Mobil_Specifikacio.md   ← Fő specifikáció (2000+ sor)
│   │   ├── SEQUENCE_DIAGRAMS.md            ← 7 Mermaid sequence diagram
│   │   ├── WIREFRAME_MAP.md                ← Képernyő ID → UI elem leltár
│   │   └── DEPENDENCIES.md                 ← pubspec.yaml pontos verziókkal
│   └── presentation/
│       └── E-Kozmu_Mobil_CEO_Prezentacio.html
├── fixtures/
│   └── mock-data.json            ← Mock API adatok teszteléshez
└── README.md
```

## 📋 Specifikáció összefoglaló

| Metrika | Érték |
|---------|-------|
| Képernyők | 22 (+ 3 állapot: loading, empty, error) |
| API endpointok | 15 REST endpoint, teljes JSON sémával |
| Adatmodellek | 8 Freezed data class |
| Sequence diagramok | 7 (auth, fizetés, hiánypótlás, offline sync, push) |
| Elfogadási kritériumok | 165 tesztelhető checkbox |
| Negatív ágak / edge case | ~100 dokumentált hiba-szcenárió |
| Mock adat entitások | 25+ (3 user, 5 operator, 3 case, 5 pipeline, 6 notif) |

## 🚀 AI-alapú fejlesztés indítása

```bash
# 1. Flutter projekt létrehozása
flutter create ekozmu_mobil
cd ekozmu_mobil

# 2. CLAUDE.md másolása (AI eszközök szabályai)
cp ../ekozmu/CLAUDE.md .

# 3. pubspec.yaml felülírása a DEPENDENCIES.md alapján

# 4. Képernyőnkénti fejlesztés Claude Code-dal
claude "Implementáld a HOME-01 képernyőt.
       Spec: docs/spec/E-Kozmu_Mobil_Specifikacio.md (HOME-01 szekció)
       UI elemek: docs/spec/WIREFRAME_MAP.md (HOME-01)
       Teszt adat: fixtures/mock-data.json"
```

## 📱 Főbb funkciók

1. **Közműtérkép** — 5 szakági réteg (gáz, víz, csatorna, elektromos, telekom) WMS overlay-jel
2. **AR mód** — Kiterjesztett valóság: föld alatti vezetékek megjelenítése kamerán keresztül
3. **Online kérelmezés** — 4 lépéses wizard: típus → terület → dokumentumok → SimplePay fizetés
4. **Hiánypótlás** — Push értesítés + 30 napos határidő countdown + dokumentum feltöltés
5. **Offline térképek** — MBTiles letöltés, offline használat terepen

## 📅 Fejlesztési ütemterv

| Fázis | Időszak | Tartalom |
|-------|---------|----------|
| F1 Alap | Q2–Q3 2026 (16 hét) | Login, térkép, wizard, fizetés, push |
| F2 Terepi | Q3–Q4 2026 (12 hét) | Hiánypótlás, offline, mérés, profil |
| F3 AR | Q4 2026–Q1 2027 (12 hét) | AR mód, védőtávolság, LiDAR |
| F4 Skálázás | Q1–Q2 2027 (8 hét) | Teljesítmény, a11y, EN/DE lokalizáció |

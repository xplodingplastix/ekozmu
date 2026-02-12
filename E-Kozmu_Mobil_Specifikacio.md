# E-Közmű Mobil — Szoftver Specifikáció

> **Verzió:** 1.0 | **Dátum:** 2026.02.12 | **Státusz:** Tervezet
>
> Ez a dokumentum az E-Közmű Mobil alkalmazás teljes specifikációja. AI-alapú fejlesztőeszközök (Claude Code, Cursor, Copilot) számára optimalizált — tartalmaz adatmodelleket, API sémákat, fájlstruktúrát és tesztelhető elfogadási kritériumokat.

---

## Tartalomjegyzék

1. [Bevezetés](#1-bevezetés)
2. [Termék áttekintés](#2-termék-áttekintés)
3. [Projekt struktúra](#3-projekt-struktúra)
4. [Adatmodellek](#4-adatmodellek)
5. [Képernyő-specifikációk](#5-képernyő-specifikációk)
6. [Navigáció és állapotgép](#6-navigáció-és-állapotgép)
7. [API specifikáció](#7-api-specifikáció)
8. [Külső integrációk](#8-külső-integrációk)
9. [Offline architektúra](#9-offline-architektúra)
10. [Biztonság](#10-biztonság)
11. [Design system](#11-design-system)
12. [Nem-funkcionális követelmények](#12-nem-funkcionális-követelmények)
13. [Üzleti modell](#13-üzleti-modell)
14. [Fejlesztési ütemterv](#14-fejlesztési-ütemterv)
15. [Teszt stratégia](#15-teszt-stratégia)
16. [Kockázatok](#16-kockázatok)

---

## 1. Bevezetés

### 1.1 Cél

Az E-Közmű Mobil a meglévő e-közmű webes rendszer (Lechner Tudásközpont) mobil kiegészítője. Célja: a közműegyeztetési folyamat mobilizálása — tervezők, kivitelezők és önkormányzati szakemberek a helyszínen, mobiltelefonról képesek legyenek megtekinteni a közművezetékeket, kérelmet indítani, dokumentumot feltölteni és fizetni.

### 1.2 Fogalomjegyzék

| Rövidítés | Jelentés |
|-----------|---------|
| HRSZ | Helyrajzi szám — ingatlan-nyilvántartási azonosító |
| NKP | Nagyközépnyomású (gázvezeték kategória) |
| EOV | Egységes Országos Vetületi rendszer (magyar koordináta-rendszer, EPSG:23700) |
| WGS84 | World Geodetic System 1984 (GPS koordináta-rendszer, EPSG:4326) |
| WMS/WMTS | Web Map Service / Web Map Tile Service |
| DÁP | Digitális Állampolgárság Program |
| ÜK+ | Ügyfélkapu+ (magyar állami elektronikus azonosítás) |
| AR | Augmented Reality (kiterjesztett valóság) |
| SimplePay | OTP SimplePay online fizetési rendszer |
| DXF | Drawing Exchange Format (CAD fájlformátum) |

### 1.3 Hivatkozások

- **Wireframe prototípus:** `ekozmu-wireframe-standalone.html` (22 képernyő, React)
- **Wireframe képernyő térkép:** `docs/WIREFRAME_MAP.md` (képernyő ID → UI elem leltár)
- **Sequence diagramok:** `docs/SEQUENCE_DIAGRAMS.md` (auth, fizetés, hiánypótlás, offline sync, push)
- **Projekt szabályok (AI):** `docs/CLAUDE.md` (coding standards, teszt parancsok)
- **Mock adatok:** `fixtures/mock-data.json` (minden modell test fixture-rel)
- **Függőségek:** `docs/DEPENDENCIES.md` (iOS/Android/Backend pontos verziók)
- **CEO Prezentáció:** `E-Kozmu_Mobil_CEO_Prezentacio.html` (6 phone mockup + BPMN)
- **Koncepció:** `E-Kozmu_Mobil_Koncepcio.docx`
- **Jogszabály:** 314/2012. (XI. 8.) Korm. rendelet a közműegyeztetési eljárásról
- **e-közmű API:** Lechner Tudásközpont dokumentáció

---

## 2. Termék áttekintés

### 2.1 Felhasználói szegmensek

| Szegmens | Leírás | Kulcs funkciók |
|----------|--------|---------------|
| Tervező | Kamarai tervezők (É, G, V jogosítvány) | Kérelem indítás, térkép, AR, hiánypótlás |
| Kivitelező | Helyszíni építésvezetők | AR, offline térkép, védőtávolság, fotó |
| Önkormányzat | Jegyzői hivatal, hatósági referensek | Ügykövetés, nyilatkozat letöltés |
| Üzemeltető | Közmű szolgáltatók (jövőbeli) | Nyilatkozattétel, hiánypótlás kérés |

### 2.2 Platformkövetelmények

- **iOS:** 16.0+ (iPhone SE 2 és újabb) — Swift 5.9+, SwiftUI, ARKit 6+
- **Android:** 10.0+ (API 29) — Kotlin 1.9+, Jetpack Compose, ARCore 1.40+
- **Natív fejlesztés** (nem cross-platform) az AR teljesítmény és offline képességek miatt
- **Minimum kijelző:** 4.7" (iPhone SE méret)
- **Tárhely:** ~150 MB alkalmazás + offline térképek (területenként 20–80 MB)

---

## 3. Projekt struktúra

### 3.1 iOS projekt (Xcode)

```
EKozmuMobil-iOS/
├── EKozmuMobil.xcodeproj
├── EKozmuMobil/
│   ├── App/
│   │   ├── EKozmuMobilApp.swift          # @main, app lifecycle
│   │   ├── AppDelegate.swift              # Push notification setup
│   │   └── DependencyContainer.swift      # Swinject DI container
│   ├── Core/
│   │   ├── Models/                        # Shared data models (Codable structs)
│   │   │   ├── Case.swift
│   │   │   ├── Operator.swift
│   │   │   ├── Notification.swift
│   │   │   ├── Payment.swift
│   │   │   ├── Pipeline.swift
│   │   │   └── User.swift
│   │   ├── Network/
│   │   │   ├── APIClient.swift            # URLSession wrapper, auth header injection
│   │   │   ├── APIEndpoints.swift         # Endpoint enum with paths
│   │   │   ├── APIError.swift             # Error types
│   │   │   └── TokenManager.swift         # Keychain token storage + refresh
│   │   ├── Services/
│   │   │   ├── AuthService.swift          # ÜK+/DÁP OpenID Connect flow
│   │   │   ├── CaseService.swift          # CRUD for cases
│   │   │   ├── MapService.swift           # WMS/WMTS tile fetching
│   │   │   ├── PaymentService.swift       # SimplePay SDK wrapper
│   │   │   ├── NotificationService.swift  # FCM/APNs handling
│   │   │   ├── OfflineService.swift       # MBTiles download/manage
│   │   │   ├── LocationService.swift      # CLLocationManager wrapper
│   │   │   └── CoordinateService.swift    # EOV ↔ WGS84 (proj4)
│   │   ├── Database/
│   │   │   ├── CoreDataStack.swift
│   │   │   ├── EKozmu.xcdatamodeld       # Core Data schema
│   │   │   └── OfflineTileStore.swift     # MBTiles SQLite reader
│   │   └── Utils/
│   │       ├── Constants.swift            # Colors, sizes, API base URL
│   │       ├── Extensions/
│   │       └── Formatters.swift           # Date, currency formatters
│   ├── Features/
│   │   ├── Onboarding/
│   │   │   ├── OnboardingView.swift       # PageTabView with 3 pages
│   │   │   ├── PermissionsView.swift      # ONB-03
│   │   │   └── LoginView.swift            # LOG-01
│   │   ├── Home/
│   │   │   ├── HomeView.swift             # HOME-01
│   │   │   ├── HomeViewModel.swift
│   │   │   └── NotificationsView.swift    # NOTIF-01
│   │   ├── Map/
│   │   │   ├── MapView.swift              # MAP-01 (MapKit)
│   │   │   ├── MapViewModel.swift
│   │   │   ├── MapLayerToggle.swift       # Layer switches
│   │   │   ├── SearchView.swift           # SRCH-01
│   │   │   ├── PipelineDetailView.swift   # PIPE-01
│   │   │   └── OfflineMapsView.swift      # OFFL-01
│   │   ├── AR/
│   │   │   ├── ARView.swift               # AR-01 (ARKit)
│   │   │   ├── ARViewModel.swift
│   │   │   ├── PipelineOverlay.swift      # 3D pipeline rendering
│   │   │   └── SafetyZoneAlert.swift      # Proximity warning
│   │   ├── Consultation/                  # "Egyeztetés" wizard
│   │   │   ├── ConsultationFlowView.swift # Container for 4 steps
│   │   │   ├── Step1TypeView.swift        # EGY-01
│   │   │   ├── Step2AreaView.swift        # EGY-02
│   │   │   ├── Step3DocumentsView.swift   # EGY-03
│   │   │   ├── Step4SummaryView.swift     # EGY-04
│   │   │   ├── PaymentSuccessView.swift   # PAY-OK
│   │   │   └── ConsultationViewModel.swift
│   │   ├── Cases/                         # "Ügyeim"
│   │   │   ├── CaseListView.swift         # UGY-01
│   │   │   ├── CaseDetailView.swift       # UGY-02
│   │   │   ├── SupplementView.swift       # HPOT-01
│   │   │   ├── PDFPreviewView.swift       # PDF-01
│   │   │   └── CasesViewModel.swift
│   │   ├── Profile/
│   │   │   └── ProfileView.swift          # PROF-01
│   │   └── Shared/
│   │       ├── EmptyStateView.swift       # EMPTY-01
│   │       ├── ErrorStateView.swift       # ERR-01
│   │       ├── PhoneFrameView.swift       # Tab bar container
│   │       ├── LoadingView.swift
│   │       └── Components/
│   │           ├── StatusBadge.swift
│   │           ├── UtilityLayerChip.swift
│   │           └── ProgressSteps.swift
│   └── Resources/
│       ├── Assets.xcassets
│       ├── Localizable.strings            # hu-HU
│       └── Info.plist
├── EKozmuMobilTests/
│   ├── Services/
│   │   ├── CoordinateServiceTests.swift   # EOV ↔ WGS84 validation
│   │   ├── CaseServiceTests.swift
│   │   └── PaymentServiceTests.swift
│   └── ViewModels/
│       ├── HomeViewModelTests.swift
│       └── ConsultationViewModelTests.swift
└── EKozmuMobilUITests/
    ├── OnboardingFlowTests.swift
    ├── ConsultationFlowTests.swift
    └── MapInteractionTests.swift
```

### 3.2 Android projekt (Gradle)

```
EKozmuMobil-Android/
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/hu/ekozmu/mobile/
│       │   ├── EKozmuApp.kt                    # Application class, Hilt
│       │   ├── MainActivity.kt                  # Single activity
│       │   ├── core/
│       │   │   ├── model/                       # Data classes (same as iOS models)
│       │   │   │   ├── Case.kt
│       │   │   │   ├── Operator.kt
│       │   │   │   ├── Notification.kt
│       │   │   │   ├── Payment.kt
│       │   │   │   ├── Pipeline.kt
│       │   │   │   └── User.kt
│       │   │   ├── network/
│       │   │   │   ├── ApiClient.kt             # Retrofit instance
│       │   │   │   ├── ApiService.kt            # Retrofit interface
│       │   │   │   ├── AuthInterceptor.kt       # Bearer token injection
│       │   │   │   └── TokenManager.kt          # EncryptedSharedPreferences
│       │   │   ├── service/                     # Same as iOS Services/
│       │   │   ├── database/
│       │   │   │   ├── AppDatabase.kt           # Room database
│       │   │   │   ├── CaseDao.kt
│       │   │   │   └── OfflineTileDao.kt
│       │   │   └── util/
│       │   │       ├── Constants.kt
│       │   │       └── CoordinateTransform.kt   # proj4 wrapper
│       │   ├── feature/                         # Same structure as iOS Features/
│       │   │   ├── onboarding/
│       │   │   ├── home/
│       │   │   ├── map/
│       │   │   ├── ar/
│       │   │   ├── consultation/
│       │   │   ├── cases/
│       │   │   ├── profile/
│       │   │   └── shared/
│       │   └── navigation/
│       │       └── NavGraph.kt                  # Compose Navigation
│       └── res/
│           ├── values/strings.xml               # hu-HU
│           └── values-en/strings.xml            # en-US (later)
├── app/src/test/                                # Unit tests
└── app/src/androidTest/                         # Instrumented tests
```

### 3.3 Backend projekt (javasolt)

```
ekozmu-backend/
├── docker-compose.yml
├── gateway/                    # Kong / nginx config
├── services/
│   ├── case-service/           # Kérelem CRUD, hiánypótlás
│   ├── payment-service/        # SimplePay integration
│   ├── notification-service/   # FCM/APNs push
│   ├── map-proxy/              # WMS/WMTS tile proxy + cache
│   └── auth-service/           # ÜK+/DÁP OIDC broker
├── shared/
│   ├── models/                 # Shared DB schemas
│   └── middleware/             # Auth, rate limiting, logging
└── infrastructure/
    ├── terraform/
    └── kubernetes/
```

---

## 4. Adatmodellek

### 4.1 Case (Kérelem / Ügy)

```typescript
// Használható TypeScript / Swift Codable / Kotlin data class alapjaként

interface Case {
  id: string;                          // "EK-2026-04821"
  type: "nyilatkozat_altalanos"        // Közműnyilatkozat (általános)
       | "nyilatkozat_sajatos"         // Közműnyilatkozat (sajátos)
       | "allasfoglalas";              // Közmű-állásfoglalás
  status: CaseStatus;
  createdAt: string;                   // ISO 8601
  updatedAt: string;
  
  // Terület
  settlement: string;                  // "Budapest"
  district?: string;                   // "XI. ker."
  hrsz: string;                        // "4523/1"
  polygon?: GeoPolygon;               // Kijelölt terület koordináták (WGS84)
  
  // Üzemeltetők
  operators: OperatorResponse[];
  
  // Dokumentumok
  documents: Document[];
  
  // Fizetés
  payment?: PaymentInfo;
  
  // Hiánypótlás
  supplements?: Supplement[];
  
  // Nyilatkozat (ha lezárt)
  certificate?: CertificateInfo;
  
  // Idővonal
  timeline: TimelineEvent[];
}

type CaseStatus = 
  | "draft"              // Mentett vázlat (offline)
  | "submitted"          // Benyújtva, feldolgozás alatt
  | "awaiting_statement" // Nyilatkozatra vár (legalább 1 üzemeltető)
  | "supplement_needed"  // Hiánypótlás szükséges
  | "closed_success"     // Lezárt — nyilatkozat kiadva
  | "closed_expired"     // Lezárt — lejárt (hiánypótlás nem teljesült)
  | "closed_rejected";   // Lezárt — elutasítva
```

### 4.2 Operator (Üzemeltető)

```typescript
interface Operator {
  id: string;
  name: string;                        // "FŐGÁZ Zrt."
  utilityType: UtilityType;
  contactEmail?: string;
  contactPhone?: string;
}

interface OperatorResponse {
  operator: Operator;
  status: "pending" | "responded" | "supplement_requested";
  respondedAt?: string;
  statementPdfUrl?: string;
  supplementRequest?: SupplementRequest;
}

type UtilityType = "gas" | "water" | "sewer" | "electric" | "telecom";
```

### 4.3 Document (Dokumentum)

```typescript
interface Document {
  id: string;
  filename: string;                    // "helyszinrajz.pdf"
  mimeType: string;                    // "application/pdf"
  sizeBytes: number;
  uploadedAt: string;
  
  // Validáció
  isGeoreferenced?: boolean;           // EOV georeferencia van-e
  validationWarnings?: string[];       // ["Nem georeferált kép"]
  
  // Geotag (fotóknál)
  geoTag?: {
    latitude: number;
    longitude: number;
    accuracy: number;                  // méterben
    timestamp: string;
  };
}
```

### 4.4 Supplement (Hiánypótlás)

```typescript
interface SupplementRequest {
  id: string;
  operatorId: string;
  operatorName: string;
  requestedAt: string;
  deadline: string;                    // requestedAt + 30 nap
  description: string;                 // Üzemeltető kérése szövegesen
  contactPerson: string;               // "Tóth Anna"
}

interface SupplementResponse {
  id: string;
  requestId: string;
  submittedAt: string;
  documents: Document[];
  comment?: string;                    // Szöveges megjegyzés
}
```

### 4.5 Payment (Fizetés)

```typescript
interface PaymentInfo {
  transactionId: string;               // SimplePay tranzakciószám
  amount: number;                      // Összeg Ft-ban (ÁFA-val)
  amountNet: number;                   // Nettó összeg
  vatRate: number;                     // 0.27
  status: "pending" | "success" | "failed" | "refunded";
  paidAt?: string;
  cardLast4?: string;                  // "4821"
}

// Díjtáblázat (314/2012. Korm. rendelet)
const FEES = {
  nyilatkozat_altalanos: 15_000,       // Ft (nettó)
  nyilatkozat_sajatos: 45_000,
  allasfoglalas: 15_000,
  VAT_RATE: 0.27,
} as const;
```

### 4.6 Pipeline (Közművezeték)

```typescript
interface Pipeline {
  id: string;
  utilityType: UtilityType;
  
  // Műszaki adatok
  material?: string;                   // "PE 100 SDR 11"
  diameter?: number;                   // mm
  pressure?: number;                   // bar (gáznál)
  depthEstimate?: number;              // méter
  installYear?: number;
  status: "active" | "inactive" | "planned";
  
  // Üzemeltetés
  operatorId: string;
  operatorName: string;
  
  // Szabályozás
  safetyDistance: number;              // méter (jogszabályi védőtávolság)
  safetyNote?: string;                // "Kézi ásás kötelező!"
  
  // Geometria
  geometry: GeoLineString;            // WGS84 koordináták
}

interface GeoLineString {
  type: "LineString";
  coordinates: [number, number][];     // [lng, lat] pairs
}

interface GeoPolygon {
  type: "Polygon";
  coordinates: [number, number][][];
}
```

### 4.7 Notification (Értesítés)

```typescript
interface AppNotification {
  id: string;
  type: "supplement_request"           // Hiánypótlási felszólítás
      | "statement_received"           // Nyilatkozat beérkezett
      | "payment_confirmed"            // Fizetés megerősítve
      | "case_closed"                  // Ügy lezárva
      | "deadline_warning"             // Határidő közelít
      | "system";                      // Rendszerüzenet
  title: string;
  body: string;
  caseId?: string;                     // Deep link target
  isRead: boolean;
  createdAt: string;
}
```

### 4.8 User (Felhasználó)

```typescript
interface User {
  id: string;
  name: string;
  email?: string;
  authProvider: "ugyfélkapu" | "dap";
  subscription: "free" | "basic" | "premium";
  subscriptionExpiresAt?: string;
  createdAt: string;
  
  // Statisztikák
  stats: {
    totalCases: number;
    activeCases: number;
    closedCases: number;
  };
}
```

### 4.9 Coordinate Transform

```typescript
// EOV (EPSG:23700) ↔ WGS84 (EPSG:4326) konverzió
// Használandó lib: proj4js (JS), proj4-swift (iOS), proj4j (Android)

// Proj4 definíció az EOV-hoz:
const EOV_PROJ = "+proj=somerc +lat_0=47.14439372222222 +lon_0=19.04857177777778 " +
  "+k_0=0.99993 +x_0=650000 +y_0=200000 +ellps=GRS67 " +
  "+towgs84=52.17,-71.82,-14.9,0,0,0,0 +units=m +no_defs";

// Példa konverzió:
function eovToWgs84(easting: number, northing: number): [number, number] {
  // [easting, northing] → [longitude, latitude]
  return proj4(EOV_PROJ, "EPSG:4326", [easting, northing]);
}

function wgs84ToEov(lon: number, lat: number): [number, number] {
  return proj4("EPSG:4326", EOV_PROJ, [lon, lat]);
}

// Teszt referencia pontok (validáláshoz):
// Budapest Gellért-hegy: EOV(649254, 238374) ≈ WGS84(47.4856, 19.0453)
// Debrecen Nagytemplom: EOV(858134, 237818) ≈ WGS84(47.5314, 21.6249)
// Sopron Tűztorony: EOV(463866, 262917) ≈ WGS84(47.6865, 16.5918)
```

---

## 5. Képernyő-specifikációk

### 5.1 Onboarding és Bejelentkezés

#### ONB-01 — Bemutató 1/3: Közműtérkép

- **Cél:** Az alkalmazás fő értékének bemutatása
- **UI elemek:**
  - Középre igazított illusztráció/ikon
  - Főcím: „Közművezetékek a zsebében"
  - Leírás: gáz, víz, csatorna, elektromos, telekom — valós időben, AR-ban
  - 3 pontos progress indicator (1. aktív)
  - „Tovább" gomb → ONB-02
  - „Kihagyás" link → LOG-01
- **Implementáció:** `UIPageViewController` (iOS) / `HorizontalPager` (Android)
- **Logika:** Az onboarding csak első indításkor jelenik meg. Flag: `UserDefaults.hasSeenOnboarding` / `SharedPreferences("onboarding_complete")`
- **Elfogadási kritérium:**
  - [ ] Swipe és gomb navigáció egyaránt működik
  - [ ] Kihagyás gomb a login képernyőre visz
  - [ ] Másodszori indításkor nem jelenik meg

#### ONB-02 — Bemutató 2/3: Mobil kérelmezés

- Struktúra azonos az ONB-01-gyel, más tartalommal
- Progress indicator: 2. pont aktív

#### ONB-03 — Engedélyek 3/3

- **Cél:** Szükséges rendszerengedélyek bemutatása (nem bekérése!)
- **UI elemek:**
  - 3 toggle (default: BE):
    - Helymeghatározás (GPS) — `CLLocationManager` / `FusedLocationProvider`
    - Kamera (AR, fotó) — `AVCaptureDevice` / `CameraX`
    - Push értesítések — APNs / FCM
  - „Bejelentkezés" gomb → LOG-01
- **Logika:** A togglek NEM kérik be az engedélyt. A valódi rendszerengedély-kérés az első használatkor történik (`requestWhenInUseAuthorization()` az első MAP-01 megnyitáskor, stb.)
- **Elfogadási kritérium:**
  - [ ] Togglek vizuálisan működnek de nem triggerelnek OS permission dialogot
  - [ ] Toggle állapot mentődik és az első használatkor felhasználódik

#### LOG-01 — Bejelentkezés

- **Cél:** Felhasználó azonosítása állami rendszereken
- **UI elemek:**
  - Alkalmazás logó és név
  - „Bejelentkezés Ügyfélkapu+-szal" gomb (elsődleges, kék)
  - „Bejelentkezés DÁP-pal" gomb (másodlagos, outline)
  - „Folytatás bejelentkezés nélkül" link (szürke) — csak tájékoztató térkép
  - ÁSZF és Adatkezelési tájékoztató linkek
- **Integráció:**

```
// OpenID Connect flow (ÜK+ és DÁP egyaránt):
1. App → ASWebAuthenticationSession (iOS) / Custom Tab (Android)
   URL: https://auth.ugyfelkapu.gov.hu/authorize
   ?client_id=ekozmu-mobile
   &redirect_uri=ekozmu://auth/callback
   &response_type=code
   &scope=openid profile
   &state={random_state}

2. User authenticates in browser

3. Callback: ekozmu://auth/callback?code={auth_code}&state={state}

4. App → Backend: POST /api/v1/auth/token
   Body: { code, redirect_uri, provider: "ugyfelkapu" | "dap" }

5. Backend exchanges code for tokens, returns:
   { access_token, refresh_token, expires_in, user: User }

6. App stores tokens in Keychain / EncryptedSharedPreferences
```

- **Session kezelés:**
  - Access token TTL: 15 perc
  - Refresh token TTL: 30 nap
  - Inaktivitás timeout: 30 perc → újra-autentikáció (biometrikus, ha elérhető)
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

### 5.2 Fő képernyők

#### HOME-01 — Főoldal (Dashboard)

- **Cél:** Áttekintés az aktív ügyekről, gyors navigáció
- **UI elemek:**
  - Fejléc: „Üdvözöljük" + értesítés ikon (badge olvasatlan számmal)
  - 4 gyorselérési tile (2×2 grid):
    - 🗺️ Közműtérkép → MAP-01
    - 📱 AR Mód → AR-01
    - 📋 Új egyeztetés → EGY-01
    - 📂 Ügyeim → UGY-01
  - Aktív ügyek lista (max 5 elem, görgethető)
  - Figyelmeztetési kártya (hiánypótlás = piros, határidő = narancs)
- **ViewModel logika:**

```swift
class HomeViewModel: ObservableObject {
    @Published var activeCases: [Case] = []
    @Published var unreadNotificationCount: Int = 0
    @Published var warnings: [Warning] = []
    @Published var isLoading: Bool = false
    
    func loadDashboard() async {
        isLoading = true
        async let cases = caseService.getActiveCases(limit: 5)
        async let notifCount = notificationService.getUnreadCount()
        
        activeCases = try await cases
        unreadNotificationCount = try await notifCount
        
        // Figyelmeztetések generálása
        warnings = activeCases.compactMap { c in
            if c.status == .supplement_needed,
               let deadline = c.supplements?.first?.deadline {
                let daysLeft = Calendar.current.dateComponents([.day], 
                    from: Date(), to: deadline).day ?? 0
                return Warning(
                    type: daysLeft <= 5 ? .urgent : .warning,
                    title: "Hiánypótlási határidő",
                    subtitle: "\(c.id) — Még \(daysLeft) nap",
                    caseId: c.id
                )
            }
            return nil
        }
        isLoading = false
    }
}
```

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
- **UI elemek:**
  - Vissza gomb → HOME-01
  - „Mind olvasott" akció gomb
  - Csoportosítás: Ma, Tegnap, Korábbi
  - Értesítés kártyák: ikon, cím, leírás, időbélyeg, olvasatlan jelölés
- **Értesítés típusok és ikonok:**

| Típus | Ikon | Szín | Példa szöveg |
|-------|------|------|-------------|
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
- **UI elemek:**
  - Teljes képernyős térkép
  - Felső kereső: „Cím vagy HRSZ keresés..." → SRCH-01
  - Jobb oldali gombsor: Rétegek 📑, Pozíció 📍, Mérés 📏, Offline ⬇️
  - Alsó info panel: aktuális helyszín, HRSZ, érintett szakágak
- **Szakági rétegek:**

| Szakág | Szín | Hex | Vonalstílus | WMS réteg azonosító |
|--------|------|-----|-------------|---------------------|
| Gáz | Sárga | `#F1C40F` | Szaggatott | `ekozmu:gaz_nyomvonal` |
| Víz | Kék | `#3498DB` | Folytonos | `ekozmu:viz_nyomvonal` |
| Csatorna | Lila | `#8E44AD` | Szaggatott | `ekozmu:csatorna_nyomvonal` |
| Elektromos | Piros | `#E74C3C` | Szaggatott | `ekozmu:elektromos_nyomvonal` |
| Telekom | Zöld | `#2ECC71` | Folytonos | `ekozmu:telekom_nyomvonal` |

- **Térképi interakció:**
  - Vezetékre koppintás → alsó info panel kinyílik → PIPE-01
  - Long press → kontextus menü (mérés indítás, terület kijelölés)
  - Pinch zoom: 1:500 — 1:50000 zoom range
- **WMS tile lekérés:**

```
// Tile URL sablon:
GET {BASE_URL}/wms?
  SERVICE=WMS&
  VERSION=1.3.0&
  REQUEST=GetMap&
  LAYERS={layer_id}&
  CRS=EPSG:3857&
  BBOX={bbox}&
  WIDTH=256&HEIGHT=256&
  FORMAT=image/png&
  TRANSPARENT=true
```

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
  - [ ] Offline és nincs letöltött terület → alap MapKit/Google Maps térkép (utca szint) + „Letöltse a területet offline használathoz" banner → OFFL-01
  - [ ] Offline és van letöltött terület → offline tile-ok, de keresés és vezetékre koppintás nem elérhető (nincs API) + „Korlátozott offline mód" banner
  - [ ] Vezetékre koppintás de nincs WMS attribútum (hiányos adat) → info panel üres mezőknél: „Nem elérhető" szürke szöveg
  - [ ] Nagyon sűrű vezetékhálózat (> 50 vezeték a viewport-ban) → clustering + „Nagyítson közelebb a részletekért" tooltip
  - [ ] Mérőeszköz: felhasználó nem fejezi be a mérést (app backgrounding) → mérés mentése, visszatéréskor folytatási lehetőség
  - [ ] Pinch zoom a megengedett tartományon túl → bounce-back animáció (nem engedi túlzoomolni)

#### SRCH-01 — Keresés

- **Cél:** Cím- és HRSZ-alapú keresés autocomplete-tel
- **Implementáció:**

```swift
// Debounce 300ms, minimum 3 karakter
func search(query: String) async -> [SearchResult] {
    guard query.count >= 3 else { return recentSearches }
    
    // Párhuzamos keresés cím és HRSZ API-n
    async let addressResults = apiClient.get("/api/v1/search/address", 
        params: ["q": query, "limit": "10"])
    async let hrszResults = apiClient.get("/api/v1/search/hrsz", 
        params: ["q": query, "limit": "5"])
    
    return merge(try await addressResults, try await hrszResults)
}
```

- **Elfogadási kritérium:**
  - [ ] Autocomplete 300ms debounce után
  - [ ] Korábbi keresések megjelennek (max 10, lokális)
  - [ ] Eredmény koppintás → MAP-01 az adott koordinátára zoom

#### PIPE-01 — Vezeték részletek

- **Cél:** Részletes műszaki adatlap egy közművezetékről
- **Megjelenített adatok:** A `Pipeline` modell összes mezője (ld. 4.6)
- **Akció gombok:** „Egyeztetés indítása" → EGY-01 (terület automatikusan kitöltve), „Fénykép" → kamera (geotag)
- **Elfogadási kritérium:**
  - [ ] Minden elérhető WMS attribútum megjelenik
  - [ ] Védőtávolság figyelmeztetés, ha < jogszabályi minimum

#### OFFL-01 — Offline térképek

- **Cél:** Térkép letöltés Wi-Fi-n, használat terepen internet nélkül
- **UI elemek:**
  - Letöltött területek lista (állapot: Aktuális / Frissítendő / Letöltés...)
  - „Új terület" → térkép terület kijelölés
  - Rétegválasztó pill-ek (melyik szakágakat töltse le)
  - Becsült méret megjelenítés
- **Technikai implementáció:**

```swift
// MBTiles struktúra (SQLite):
// CREATE TABLE tiles (zoom_level INT, tile_column INT, tile_row INT, tile_data BLOB);
// CREATE TABLE metadata (name TEXT, value TEXT);

class OfflineTileStore {
    let db: SQLiteDatabase  // MBTiles file
    
    func getTile(z: Int, x: Int, y: Int) -> Data? {
        // TMS → MBTiles y-flip: y = (2^z - 1) - y
        let flippedY = (1 << z) - 1 - y
        return db.query(
            "SELECT tile_data FROM tiles WHERE zoom_level=? AND tile_column=? AND tile_row=?",
            [z, x, flippedY]
        ).first?.data
    }
    
    // Letöltés: bbox és zoom range megadásával
    func downloadArea(bbox: BBox, zoomRange: ClosedRange<Int>, layers: [UtilityType]) async {
        for z in zoomRange {
            let tiles = calculateTiles(bbox: bbox, zoom: z)
            for tile in tiles {
                for layer in layers {
                    let data = try await mapService.fetchTile(layer: layer, z: z, x: tile.x, y: tile.y)
                    store(z: z, x: tile.x, y: tile.y, layer: layer, data: data)
                }
            }
        }
    }
}
```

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
  - [ ] 500 MB offline limit elérve → „Az offline tárhelylimit (500 MB) elérve. Töröljön korábban letöltött területeket." + lista a törlhető területekkel (mérettel)
  - [ ] Letöltés közben app háttérbe kerül → background download folytatódik (URLSession background / DownloadManager)
  - [ ] Nagyon nagy terület kijelölve (becsült méret > 200 MB) → figyelmeztetés: „A terület letöltése {méret} MB és {idő} percet vesz igénybe. Wi-Fi kapcsolat javasolt."
  - [ ] MBTiles fájl sérül (adatbázis korrupció) → „Az offline térkép sérült. Töltse le újra." + automatikus törlés és újra letöltés felajánlás
  - [ ] Alap (nem Prémium) előfizetés, 1 terület limit → „Az Alap előfizetéssel 1 offline terület tölthető le. Frissítsen Prémiumra a korlátlan letöltéshez." + upgrade CTA

#### AR-01 — AR Mód

- **Cél:** Közművezetékek megjelenítése a kamera képére vetítve
- **UI elemek:**
  - Teljes képernyős kamera nézet
  - Rávetített vezetékek színkódolva (azonos a térképi színekkel)
  - Szakág szűrő badge-ek (felső sáv)
  - Info popup vezetékre koppintáskor
  - Védőtávolság figyelmeztetés (piros banner)
  - Akció gombok: Fénykép 📸, Mérés 📍
- **Technikai implementáció (iOS, vázlat):**

```swift
class ARPipelineViewController: UIViewController, ARSessionDelegate {
    let arView = ARSCNView()
    var pipelines: [Pipeline] = []
    
    func session(_ session: ARSession, didUpdate frame: ARFrame) {
        let userLocation = locationService.currentLocation
        
        for pipeline in pipelines {
            // WGS84 → local AR coordinate
            let arPositions = pipeline.geometry.coordinates.map { coord in
                let distance = userLocation.distance(to: CLLocation(
                    latitude: coord[1], longitude: coord[0]))
                let bearing = userLocation.bearing(to: coord)
                
                return SCNVector3(
                    x: Float(distance * sin(bearing)),
                    y: Float(-pipeline.depthEstimate ?? 1.0),  // Negatív = föld alatt
                    z: Float(-distance * cos(bearing))
                )
            }
            
            // Vezeték rajzolás (cylinder/tube geometria)
            let tubeNode = createTubeNode(
                positions: arPositions,
                color: colorForUtility(pipeline.utilityType),
                diameter: Float(pipeline.diameter ?? 100) / 1000.0  // mm → m
            )
            arView.scene.rootNode.addChildNode(tubeNode)
            
            // Védőtávolság ellenőrzés
            let userDistance = minimumDistance(from: userLocation, to: pipeline)
            if userDistance < pipeline.safetyDistance {
                showSafetyWarning(pipeline: pipeline, distance: userDistance)
            }
        }
    }
}
```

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

### 5.3 Közműegyeztetés wizard

#### EGY-01 — 1. lépés: Típusválasztás

- **UI:** 3 radio card (típus, díj, rövid leírás)
- **Díjtáblázat:**

| Típus | Nettó díj | ÁFA (27%) | Bruttó |
|-------|----------|-----------|--------|
| Közműnyilatkozat (általános) | 15.000 Ft | 4.050 Ft | 19.050 Ft |
| Közműnyilatkozat (sajátos) | 45.000 Ft | 12.150 Ft | 57.150 Ft |
| Közmű-állásfoglalás | 15.000 Ft | 4.050 Ft | 19.050 Ft |

- **Progress bar:** 4 lépés, 1. aktív
- **Elfogadási kritérium:**
  - [ ] Egy típus választható (radio)
  - [ ] „Tovább" gomb csak választás után aktív
- **Negatív ágak:**
  - [ ] „Tovább" megnyomása választás nélkül → gomb disabled marad (szürke) + shake animáció
  - [ ] Session lejár a wizard közben → mentés lokálisan mint draft → redirect LOG-01 → bejelentkezés után wizard folytatás a mentett ponttól
  - [ ] Back gomb / swipe back → confirm dialog: „Biztosan kilép? A vázlat mentődik." → Kilépés / Maradok
  - [ ] App háttérbe kerül a wizard közben → állapot megőrzés (nincs adatvesztés), 30 perc után session lejár (ld. fent)

#### EGY-02 — 2. lépés: Terület kijelölése

- **UI:**
  - Mini térkép polygon kijelöléssel (drag)
  - Település mező (autocomplete)
  - HRSZ beviteli mező
  - Érintett üzemeltetők lista (automatikus, zöld pipa, nem módosítható)
- **API:** `GET /api/v1/operators?hrsz={hrsz}&settlement={settlement}`
- **Elfogadási kritérium:**
  - [ ] Település autocomplete működik
  - [ ] HRSZ bevitel utasn automatikusan betöltődnek az üzemeltetők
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

- **UI:**
  - Drag & drop / tap-to-upload zóna
  - Támogatott: PDF, DXF, JPG, PNG (max 50 MB/fájl, összesen max 200 MB)
  - Feltöltött fájlok lista (állapotjelző: ✓ OK, ⚠️ figyelmeztetés)
  - „Helyszíni fénykép" gomb (kamera, geotag)
- **Validáció:**

```swift
func validateDocument(_ document: Document) -> [ValidationWarning] {
    var warnings: [ValidationWarning] = []
    
    // Fájlméret
    if document.sizeBytes > 50_000_000 {
        warnings.append(.fileTooLarge(maxMB: 50))
    }
    
    // EOV georeferencia (kép fájloknál)
    if ["jpg", "png"].contains(document.extension) {
        if !document.isGeoreferenced {
            warnings.append(.notGeoreferenced(
                message: "A fájl nem georeferált. Ez hiánypótlást okozhat."
            ))
        }
    }
    
    // DXF réteg ellenőrzés
    if document.extension == "dxf" {
        if !validateDXFLayers(document) {
            warnings.append(.invalidDXFLayers)
        }
    }
    
    return warnings  // Figyelmeztetés, nem blokkoló!
}
```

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
  - [ ] Feltöltés közben app háttérbe kerül → background upload folytatódik (NSURLSession background / WorkManager)
  - [ ] Sérült fájl (nem olvasható PDF/DXF) → szerver oldali validáció után: „A fájl sérült vagy nem olvasható: {fájlnév}"
  - [ ] DXF rétegkiosztás hiányos → figyelmeztetés (nem blokkol): „⚠️ A DXF fájlban nem találhatók szabványos rétegek. Ez hiánypótlást okozhat."
  - [ ] Kamera fénykép de GPS nem elérhető → fotó mentődik geotag nélkül + figyelmeztetés: „⚠️ A fénykép nem tartalmaz helymeghatározást (geotag). A helyszíni egyeztetésnél ez problémát okozhat."
  - [ ] Kamera engedély megtagadva → „Helyszíni fotó készítéséhez kamera hozzáférés szükséges" + „Beállítások" gomb
  - [ ] Fájl törlése a listából → confirm: „Biztosan törli a(z) {fájlnév} fájlt?" → Törlés / Mégse
  - [ ] Összes fájl törlése → „Tovább" gomb ismét disabled
  - [ ] Duplikált fájlnév → „Már van ilyen nevű fájl feltöltve. Felülírja?" → Felülírás / Átnevezés / Mégse
  - [ ] Eszköz tárhelye megtelt fotó készítéskor → „Nincs elegendő tárhely. Szabadítson fel helyet."

#### EGY-04 — 4. lépés: Összegzés és fizetés

- **UI:**
  - Összegző kártya (típus, helyszín, üzemeltetők, dokumentumok)
  - Figyelmeztetési kártya (ha van validációs probléma)
  - SimplePay fizetési szekció (díj + ÁFA = összesen)
  - Mentett / új bankkártya választás
  - ÁSZF checkbox (kötelező)
  - „Fizetés és beküldés" gomb (összeggel)
- **SimplePay integráció:**

```swift
// SimplePay SDK flow:
1. App → Backend: POST /api/v1/payments/init
   Body: { caseId, amount, currency: "HUF", callbackUrl: "ekozmu://payment/result" }
   Response: { paymentUrl, transactionId }

2. App opens paymentUrl in SFSafariViewController / Custom Tab

3. SimplePay payment completed → redirect to callbackUrl

4. App receives callback: ekozmu://payment/result?transactionId=xxx&status=success

5. App → Backend: GET /api/v1/payments/{transactionId}/status
   Response: { status: "success", paidAt, receiptUrl }

6. On success → App submits case: POST /api/v1/cases
   Body: multipart { caseData: JSON, documents: files }
```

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
  - [ ] Hálózat megszakad a SimplePay redirect UTÁN de a callback ELŐTT → bizonytalan állapot → „A fizetés állapota nem ellenőrizhető. Kérjük ne indítson új fizetést." + „Állapot ellenőrzése" gomb (GET /payments/{id}/status) + 30 mp-enként automatikus retry
  - [ ] Fizetés sikeres de a kérelem beküldés (POST /cases) sikertelen → kritikus hiba kezelés: a fizetés megtörtént, a kérelem nem → „A fizetés sikeres, de a kérelem beküldése sikertelen. A rendszer automatikusan újrapróbálja. Ha 24 órán belül nem kap visszaigazolást, keresse ügyfélszolgálatunkat." + háttérben retry queue (exponential backoff, max 10x, 1 óráig)
  - [ ] Mentett kártya lejárt → „Ez a kártya lejárt" badge a kártya mellett + automatikus „Új kártya" felajánlás
  - [ ] Nincs mentett kártya → „Új kártya" opció automatikusan kiválasztva, a mentett kártya szekció nem jelenik meg
  - [ ] Összeg változás (díjtáblázat frissült a wizard közben) → figyelmeztetés: „A rendszerhasználati díj módosult az utolsó frissítés óta." + frissített összeg megjelenítés

#### PAY-OK — Sikeres fizetés

- **UI:** Zöld pipa animáció, ügyazonosító, tranzakciószám, „8 napon belül nyilatkoznak" info
- **Navigáció:** „Ügyeim" → UGY-01, „Főoldal" → HOME-01

---

### 5.4 Ügykezelés

#### UGY-01 — Ügyeim lista

- **UI:**
  - Szűrő pill-ek: Összes / Aktív / Lezárt
  - Ügy kártyák: azonosító, típus, dátum, helyszín, státusz badge, progress bar
  - FAB gomb: + Új egyeztetés → EGY-01
- **Státusz színkódolás:**

| Státusz | Szín | Badge szöveg |
|---------|------|-------------|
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
- **UI elemek:**
  - Sürgősségi kártya: határidő számláló (piros)
  - Üzemeltető kérése (pontos szöveg, diszpécser név, dátum)
  - Javított tervrajz feltöltés (PDF, DXF)
  - Helyszíni fotó gomb (geotag)
  - Szöveges megjegyzés mező
  - „Hiánypótlás beküldése" gomb
- **Határidő logika:**

```swift
func calculateDeadline(request: SupplementRequest) -> DeadlineInfo {
    let deadline = request.requestedAt.addingTimeInterval(30 * 24 * 3600) // +30 nap
    let daysLeft = Calendar.current.dateComponents([.day], from: Date(), to: deadline).day ?? 0
    
    return DeadlineInfo(
        deadline: deadline,
        daysLeft: max(0, daysLeft),
        urgency: daysLeft <= 3 ? .critical :    // Piros, push naponta
                 daysLeft <= 5 ? .warning :      // Narancs
                 .normal                          // Szürke
    )
}

// Push értesítések: 5, 3, 1 nappal lejárat előtt
// Ha lejár: szerver automatikusan zárja (closed_expired)
```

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

### 5.5 Profil és állapot képernyők

#### PROF-01 — Profil

- **Menü:** Személyes adatok, Előfizetés kezelése (In-App Purchase), Statisztikák, Offline térképek → OFFL-01, Értesítés beállítások, Súgó/GY.I.K., Kijelentkezés, Adattörlés kérés (GDPR)

#### EMPTY-01 — Üres állapot

- Illusztráció + „Még nincs egyeztetési ügye" + CTA: „Új egyeztetés indítása" → EGY-01

#### ERR-01 — Hiba állapot (offline)

- Illusztráció + „Nincs internetkapcsolat" + „Az offline térképek elérhető" link → OFFL-01 + „Újrapróbálkozás" gomb

---

## 6. Navigáció és állapotgép

### 6.1 TabBar struktúra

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

### 6.2 Navigációs szabályok

1. **Tab váltás:** mindig a tab gyökér képernyőjére ugrik (nem megőrzi a stack-et)
2. **Al-képernyők:** push navigáció, vissza gomb az előzőre
3. **Egyeztetés wizard:** lineáris flow, vissza gomb az előző lépésre, X gomb = confirm dismiss
4. **Deep link:** push értesítésből közvetlenül az érintett képernyőre (pl. `ekozmu://case/EK-04756/supplement`)
5. **Login wall:** bejelentkezés nélkül CSAK MAP-01 (korlátozott, no detail) érhető el

### 6.3 Állapotgép — Ügy lifecycle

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

### 6.4 Deep link séma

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

## 7. API specifikáció

### 7.1 Alap konfiguráció

```
Base URL: https://api.ekozmu-mobil.hu/api/v1
Content-Type: application/json (kivéve multipart)
Authorization: Bearer {access_token}
Accept-Language: hu-HU
```

### 7.2 Endpointok

#### `POST /auth/token` — Token csere

```json
// Request
{
  "code": "auth_code_from_oidc",
  "redirect_uri": "ekozmu://auth/callback",
  "provider": "ugyfelkapu"  // | "dap"
}

// Response 200
{
  "access_token": "eyJ...",
  "refresh_token": "dGhpcyBpcyBh...",
  "expires_in": 900,
  "user": {
    "id": "usr_abc123",
    "name": "Kovács István",
    "email": "kovacs@example.hu",
    "authProvider": "ugyfelkapu",
    "subscription": "basic",
    "stats": { "totalCases": 12, "activeCases": 3, "closedCases": 9 }
  }
}
```

#### `POST /auth/refresh` — Token megújítás

```json
// Request
{ "refresh_token": "dGhpcyBpcyBh..." }

// Response 200
{ "access_token": "eyJ...", "expires_in": 900 }
```

#### `GET /cases` — Ügylista

```
Query params: ?status=active&limit=5&offset=0
```

```json
// Response 200
{
  "items": [
    {
      "id": "EK-2026-04821",
      "type": "nyilatkozat_altalanos",
      "status": "awaiting_statement",
      "createdAt": "2026-02-01T10:30:00Z",
      "updatedAt": "2026-02-10T14:20:00Z",
      "settlement": "Budapest",
      "district": "XI. ker.",
      "hrsz": "4523/1",
      "operators": [
        {
          "operator": { "id": "op_fogaz", "name": "FŐGÁZ Zrt.", "utilityType": "gas" },
          "status": "responded",
          "respondedAt": "2026-02-08T09:00:00Z"
        },
        {
          "operator": { "id": "op_fvm", "name": "Fővárosi Vízművek", "utilityType": "water" },
          "status": "pending"
        }
      ],
      "payment": {
        "transactionId": "SP-123456",
        "amount": 19050,
        "status": "success"
      }
    }
  ],
  "total": 3,
  "limit": 5,
  "offset": 0
}
```

#### `POST /cases` — Új kérelem (multipart)

```
Content-Type: multipart/form-data

Parts:
  - "caseData" (application/json):
    {
      "type": "nyilatkozat_altalanos",
      "settlement": "Budapest",
      "district": "XI. ker.",
      "hrsz": "4523/1",
      "polygon": { "type": "Polygon", "coordinates": [...] },
      "paymentTransactionId": "SP-123456"
    }
  - "documents[]" (application/pdf, image/jpeg, etc.):
    [binary file data]
```

```json
// Response 201
{
  "id": "EK-2026-04852",
  "status": "submitted",
  "createdAt": "2026-02-12T15:30:00Z"
}
```

#### `GET /cases/{id}` — Ügy részletek

```json
// Response 200: Full Case object (ld. 4.1 adatmodell)
```

#### `POST /cases/{id}/supplement` — Hiánypótlás (multipart)

```
Parts:
  - "supplementData" (application/json):
    { "requestId": "supp_req_1", "comment": "Javított tervrajz mellékelve." }
  - "documents[]": [binary files]
```

#### `GET /operators` — Érintett üzemeltetők

```
Query: ?hrsz=4523/1&settlement=Budapest
```

```json
// Response 200
{
  "operators": [
    { "id": "op_fogaz", "name": "FŐGÁZ Zrt.", "utilityType": "gas" },
    { "id": "op_fvm", "name": "Fővárosi Vízművek Zrt.", "utilityType": "water" },
    { "id": "op_fcsm", "name": "Fővárosi Csatornázási Művek", "utilityType": "sewer" },
    { "id": "op_elmu", "name": "ELMŰ-ÉMÁSZ Hálózati Kft.", "utilityType": "electric" }
  ]
}
```

#### `POST /payments/init` — Fizetés indítás

```json
// Request
{
  "amount": 19050,
  "currency": "HUF",
  "caseType": "nyilatkozat_altalanos",
  "callbackUrl": "ekozmu://payment/result"
}

// Response 200
{
  "transactionId": "SP-789012",
  "paymentUrl": "https://sandbox.simplepay.hu/pay/...",
  "timeout": 600  // másodperc
}
```

#### `GET /notifications` — Értesítések

```
Query: ?limit=20&offset=0
```

#### `PUT /notifications/{id}/read` — Olvasottnak jelölés

#### `GET /search/address` — Cím keresés

```
Query: ?q=Budapest+Bartók&limit=10
```

```json
// Response 200
{
  "results": [
    {
      "type": "address",
      "label": "Budapest, XI. ker., Bartók Béla út 1.",
      "settlement": "Budapest",
      "district": "XI. ker.",
      "latitude": 47.4735,
      "longitude": 19.0524
    }
  ]
}
```

#### `GET /search/hrsz` — HRSZ keresés

```
Query: ?q=4523&settlement=Budapest&limit=5
```

#### `GET /cases/{id}/pdf` — Nyilatkozat PDF letöltés

```
Response: application/pdf (binary)
Headers: Content-Disposition: attachment; filename="EK-2026-04821_nyilatkozat.pdf"
```

#### `GET /tiles/{layer}/{z}/{x}/{y}.png` — Térkép tile proxy

```
Response: image/png (256×256)
Cache-Control: public, max-age=86400
```

#### `GET /offline/{area}.mbtiles` — Offline csomag letöltés

```
Response: application/x-sqlite3
Content-Length: 45000000
Accept-Ranges: bytes  (resume support)
```

### 7.3 Hibakezelés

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
|----------|-----------|------------------|
| 401 | `UNAUTHORIZED` | Redirect → LOG-01, token törlés |
| 403 | `FORBIDDEN` | Hibaüzenet megjelenítés |
| 404 | `NOT_FOUND` | Üres állapot képernyő |
| 413 | `FILE_TOO_LARGE` | Validációs hibaüzenet |
| 422 | `VALIDATION_ERROR` | Mezőszintű hibák megjelenítése |
| 429 | `RATE_LIMITED` | Retry-After header alapján várakozás |
| 500 | `SERVER_ERROR` | ERR-01 + újrapróbálkozás gomb |
| 0/timeout | — | ERR-01 (offline mód ajánlás) |

---

## 8. Külső integrációk

| Rendszer | Típus | Cél | Prioritás |
|----------|-------|-----|-----------|
| e-közmű (Lechner) | WMS/WMTS + REST | Közművezeték adatok, kérelmek | P0 |
| Ügyfélkapu+ | OpenID Connect | Felhasználó azonosítás | P0 |
| DÁP | OpenID Connect | Alternatív azonosítás | P0 |
| OTP SimplePay | SDK + REST | Online fizetés | P0 |
| Lechner HRSZ | REST API | Helyrajzi szám keresés | P0 |
| Firebase / APNs | Push SDK | Értesítések | P0 |
| proj4js / Proj4 | Lokális lib | EOV ↔ WGS84 | P0 |
| ARKit / ARCore | Natív SDK | Kiterjesztett valóság | P1 |
| MapKit / Google Maps | Natív SDK | Térkép megjelenítés | P0 |

---

## 9. Offline architektúra

### 9.1 Offline-képes funkciók

| Funkció | Offline viselkedés |
|---------|-------------------|
| Térkép (letöltött terület) | Teljes funkcionalitás, lokális MBTiles |
| AR mód | Működik lokális tile-okkal + GPS |
| Kérelem vázlat | Menthető lokálisan, szinkronizáció online-ra váltáskor |
| Fénykép | Mentődik lokálisan geotag-gel, feltöltés később |
| Ügylista | Utolsó szinkronizált állapot (cache) |
| Keresés | Csak korábbi keresések (lokális) |
| Fizetés | NEM elérhető offline |
| Hiánypótlás beküldés | Vázlat menthető, beküldés online |

### 9.2 Szinkronizáció

```swift
class SyncManager {
    // Hálózat állapot figyelés
    let monitor = NWPathMonitor()
    
    func onNetworkAvailable() async {
        // 1. Pending uploads (fotók, dokumentumok)
        let pendingUploads = database.getPendingUploads()
        for upload in pendingUploads {
            try await apiClient.upload(upload)
            database.markUploaded(upload.id)
        }
        
        // 2. Draft kérelmek beküldése
        let drafts = database.getDraftCases()
        for draft in drafts {
            if draft.isReadyToSubmit {
                try await caseService.submit(draft)
            }
        }
        
        // 3. Aktív ügyek frissítése
        let activeCases = try await caseService.getActiveCases()
        database.updateCases(activeCases)
        
        // 4. Értesítések szinkronizálása
        let notifications = try await notificationService.getNew()
        database.insertNotifications(notifications)
    }
}
```

### 9.3 Conflict resolution

- **Last-write-wins**: szerver elsőbbség
- **Vázlatok**: soha nem felülíródnak szerver adattal
- **Feltöltés ütközés**: ha a szerver már újabb verziót tartalmaz, a felhasználó dönt

---

## 10. Globális hibakezlés és edge case-ek

Ez a fejezet a képernyő-specifikus hibákon túli, cross-cutting concerns jellegű viselkedéseket írja le.

### 10.1 Hálózati hibák (minden API hívásnál)

```swift
enum NetworkErrorHandler {
    /// Minden API hívásra érvényes hibakezelési stratégia
    static func handle(_ error: NetworkError, context: ScreenContext) -> ErrorAction {
        switch error {
        case .noConnection:
            // Nincs internet
            if context.hasCachedData {
                return .showBannerAndUseCachedData("Offline mód — az adatok nem feltétlenül aktuálisak")
            } else {
                return .showErrorScreen(.offline)  // ERR-01
            }
            
        case .timeout:
            // Szerver nem válaszol (> 15 mp)
            return .showRetryableError("A szerver nem válaszol. Próbálja újra.")
            
        case .serverError(500...599):
            // Szerver oldali hiba
            return .showRetryableError("Szerverhiba történt. Próbálja újra néhány perc múlva.")
            
        case .unauthorized(401):
            // Token lejárt és refresh is sikertelen
            return .logoutAndRedirect  // → LOG-01
            
        case .forbidden(403):
            return .showError("Nincs jogosultsága ehhez a művelethez.")
            
        case .rateLimited(429, retryAfter: let seconds):
            // Automatikus retry a megadott idő után
            return .retryAfter(seconds: seconds)
            
        case .clientError(400...499):
            // Validációs hiba → kiolvassa a response body-t
            return .showValidationErrors(error.details)
        }
    }
}
```

**Retry stratégia (minden retryable hiba esetén):**

```
Attempt 1: Azonnal
Attempt 2: 2 mp múlva
Attempt 3: 4 mp múlva
Attempt 4: 8 mp múlva (max)
Ha mind sikertelen → hibaüzenet + manuális „Újra" gomb
```

### 10.2 Hálózatváltás és átmenetek

| Szcenárió | Viselkedés |
|-----------|-----------|
| Wi-Fi → mobilnet | Folyamatban lévő letöltés/feltöltés folytatódik (nem szakad meg) |
| Mobilnet → nincs hálózat | Pending requestek queue-ba kerülnek, hálózat visszatértekor automatikus szinkronizáció |
| Nincs hálózat → Wi-Fi | Szinkronizáció automatikusan elindul: pending uploads, draft kérelmek, ügy frissítések |
| Repülőgép mód → ki | Ugyanaz mint hálózat visszatérés |
| VPN bekapcsol | Ha certificate pinning sikertelen a VPN miatt → figyelmeztetés, nem blokkolás |

### 10.3 App lifecycle edge case-ek

| Szcenárió | Viselkedés |
|-----------|-----------|
| App háttérbe kerül wizard közben | Állapot megőrzés (minden input mező értéke). 30 perc után session lejár → draft mentés → LOG-01. |
| App force-quit wizard közben | Legutóbbi autosave pont visszaáll (2 percenként + lépés váltáskor). |
| App háttérbe kerül fizetés közben | SimplePay browser-ben folytatódik. Callback ugyan úgy működik (universal link / deep link). |
| App háttérbe kerül fájl feltöltés közben | Background upload (NSURLSession / WorkManager) folytatódik. |
| App háttérbe kerül térkép letöltés közben | Background download folytatódik. |
| iOS memória figyelmeztetés | AR mód: csökkentett minőség. Térkép: tile cache flush (offline tile-ok megmaradnak). |
| App update közben aktív session | Az új verzió indításakor: migráció ha szükséges, session megmarad ha a token még érvényes. |
| Eszköz újraindítás | Bejelentkezés szükséges (biometrikus ha volt session). Draft-ok megmaradnak. |

### 10.4 Autosave és draft kezelés

```swift
class AutosaveManager {
    private var timer: Timer?
    
    /// Wizard lépés változáskor és 2 percenként
    func startAutosave(for wizardState: ConsultationWizardState) {
        // Azonnal mentés lépésváltáskor
        saveDraft(wizardState)
        
        // 2 percenként automatikus mentés
        timer = Timer.scheduledTimer(withTimeInterval: 120, repeats: true) { _ in
            self.saveDraft(wizardState)
        }
    }
    
    func saveDraft(_ state: ConsultationWizardState) {
        let draft = CaseDraft(
            id: state.draftId ?? UUID().uuidString,
            type: state.selectedType,
            settlement: state.settlement,
            hrsz: state.hrsz,
            polygon: state.polygon,
            documents: state.uploadedDocuments.map { $0.localPath },
            currentStep: state.currentStep,
            savedAt: Date()
        )
        database.saveDraft(draft)
    }
    
    /// App indításkor: van-e befejezetlen draft?
    func checkForDrafts() -> CaseDraft? {
        let drafts = database.getDrafts()
        guard let latest = drafts.first else { return nil }
        
        // 7 napnál régebbi draft → törlés
        if latest.savedAt.addingTimeInterval(7 * 24 * 3600) < Date() {
            database.deleteDraft(latest.id)
            return nil
        }
        return latest
    }
}

// HOME-01 induláskor:
if let draft = autosaveManager.checkForDrafts() {
    showAlert(
        title: "Befejezetlen kérelem",
        message: "Van egy mentett vázlata (\(draft.settlement), \(draft.hrsz)). Folytatja?",
        actions: [
            ("Folytatás", { navigateToWizard(step: draft.currentStep, prefill: draft) }),
            ("Elvetés", { autosaveManager.deleteDraft(draft.id) })
        ]
    )
}
```

### 10.5 Konkurencia és szinkronizáció

| Szcenárió | Viselkedés |
|-----------|-----------|
| Ugyanaz az ügy két eszközön nyitva | Last-write-wins (szerver elsőbbség). A második eszköz pull-to-refresh-nél kapja az új állapotot. |
| Üzemeltető közben lezárja az ügyet | A felhasználó az ügy megnyitásakor kapja az frissített státuszt. Ha épp hiánypótlást tölt → beküldéskor 422 → „Az ügy közben lezárásra került." |
| Szerver díjtáblázat frissül wizard közben | Az összegzés oldalon (EGY-04) újra lekéri a díjat. Ha változott → figyelmeztetés. |
| Üzemeltető API frissül (új üzemeltető regisztrál) | A terület kijelölés (EGY-02) mindig friss API-t hív, nem cache-elt. |

### 10.6 Rate limiting és abuse prevention

```
Korlátok:
- API hívások: 100 request / perc / felhasználó
- Fájl feltöltés: 10 request / perc / felhasználó
- Keresés: 30 request / perc / felhasználó
- Kérelem beküldés: 5 / óra / felhasználó
- SimplePay init: 3 / 10 perc / felhasználó (dupla fizetés megelőzés)

Rate limit túllépés → 429 Too Many Requests
→ Kliens: „Túl sok kérés. Kérjük várjon {retryAfter} másodpercet."
→ „Újra" gomb a visszaszámlálás után aktívvá válik
```

### 10.7 Adatvédelem és GDPR edge case-ek

| Szcenárió | Viselkedés |
|-----------|-----------|
| Felhasználó adattörlést kér (PROF-01) | Confirm dialog (kétszintű) → 72 órás türelmi idő → végleges törlés. Aktív ügyek figyelmeztetés: „Aktív ügyei vannak, a törlés után nem férhet hozzájuk." |
| Felhasználó adatexportot kér | JSON export letöltés (ügyeim, dokumentumok, fizetések). 24 órán belül elkészül. |
| Screenshot/screen recording AR módban | Engedélyezett (felhasználó saját adata). Nem blokkoljuk. |
| Harmadik fél hozzáférés (megosztott eszköz) | Biometrikus zár véd. Ha nincs biometrikus → PIN kód opció a Profilban. |

### 10.8 Accessibility edge case-ek

| Szcenárió | Viselkedés |
|-----------|-----------|
| VoiceOver/TalkBack aktív a térképen | Térkép: „Térkép. Duplán koppintson és húzza a navigáláshoz." + vezetékeknél: „Gázvezeték, FŐGÁZ, 160mm, koppintson a részletekért." |
| VoiceOver/TalkBack aktív AR módban | AR nem akadálymentes → fallback: „Az AR mód vizuális. A térképen megtekintheti a vezeték adatokat." + navigáció MAP-01 |
| Dynamic Type: extra large text | Minden képernyő tesztelt 200%-os szövegmérettel. Horizontálisan nem csúszik ki. |
| Reduced Motion beállítás | Animációk kikapcsolva (onboarding swipe → tap only, lottie animációk → statikus kép). |
| Színvak mód | A szakági rétegek nemcsak színnel, hanem vonalstílussal is megkülönböztethetők (szaggatott/folytonos/pontozott). |

---

## 11. Biztonság

- **HTTPS** (TLS 1.3) minden kommunikációra
- **Certificate pinning** az e-közmű backend felé
- **Token tárolás:** iOS Keychain / Android EncryptedSharedPreferences
- **Lokális adatok:** SQLCipher titkosítás (offline térképek, cache)
- **Jailbreak/root detektálás:** figyelmeztetés (nem blokkolás)
- **Biometrikus zár:** Face ID / Touch ID / fingerprint (30 perc inaktivitás után)
- **GDPR:** adattörlés kérés a Profilból, személyes adatok nem tárolódnak lokálisan
- **OWASP Mobile Top 10:** audit minden release előtt

---

## 11. Design system

### 11.1 Színpaletta

```swift
// iOS - Constants.swift
enum AppColors {
    static let primary      = Color(hex: "#2E86C1")
    static let primaryLight = Color(hex: "#5DADE2")
    static let accent       = Color(hex: "#E67E22")
    static let accentLight  = Color(hex: "#F5B041")
    static let green        = Color(hex: "#27AE60")
    static let red          = Color(hex: "#E74C3C")
    static let purple       = Color(hex: "#8E44AD")
    
    static let background   = Color(hex: "#0A0E1A")
    static let surface      = Color(hex: "#0E1220")
    static let card         = Color(hex: "#141929")
    static let border       = Color(hex: "#2A3045")
    
    static let textPrimary  = Color(hex: "#F8F9FA")
    static let textSecondary = Color(hex: "#8B95A5")
    static let textTertiary = Color(hex: "#4A5568")
    
    // Szakági színek
    static let gas          = Color(hex: "#F1C40F")
    static let water        = Color(hex: "#3498DB")
    static let sewer        = Color(hex: "#8E44AD")
    static let electric     = Color(hex: "#E74C3C")
    static let telecom      = Color(hex: "#2ECC71")
}
```

### 11.2 Tipográfia

- **iOS:** SF Pro Display / SF Pro Text (rendszer)
- **Android:** Roboto / Google Sans (rendszer)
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
|---------|---------|-----------|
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
- Min. érintési terület: 44×44pt (iOS) / 48×48dp (Android)
- Színkontraszt: ≥ 4.5:1
- Dynamic Type / font scaling

### 12.3 Lokalizáció

- Alapnyelv: magyar (hu-HU)
- Későbbi: angol (en-US), német (de-DE)
- Összes szöveg Localizable.strings / strings.xml
- Dátum: 2026.02.12 (magyar formátum), Pénznem: Ft

---

## 13. Üzleti modell

### 13.1 Előfizetési szintek

| Funkció | Ingyenes | Alap (4.990 Ft/év) | Prémium (24.990 Ft/év) |
|---------|----------|---------------------|----------------------|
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

### 13.2 Bevételi források

- Előfizetési díjak (In-App Purchase: Apple / Google)
- Rendszerhasználati díjak (15.000 / 45.000 Ft per kérelem — jogszabályi)

---

## 14. Fejlesztési ütemterv

| Fázis | Időszak | Fő deliverable-ök |
|-------|---------|-------------------|
| **F1: Alap** | 2026 Q2–Q3 (16 hét) | Login (ÜK+/DÁP), térkép 5 réteggel, keresés, kérelem wizard, SimplePay, ügykövetés, push |
| **F2: Terepi** | 2026 Q3–Q4 (12 hét) | Hiánypótlás, offline cache, geotag fotó, mérőeszköz, profil |
| **F3: AR** | 2026 Q4–2027 Q1 (12 hét) | AR mód, védőtávolság, LiDAR, AR Premium |
| **F4: Skálázás** | 2027 Q1–Q2 (8 hét) | Teljesítmény, akadálymentesség, lokalizáció (EN/DE), publish |

### 14.1 Csapatstruktúra

| Szerep | Létszám | Feladat |
|--------|---------|---------|
| iOS fejlesztő (senior) | 2 | SwiftUI, ARKit, MapKit |
| Android fejlesztő (senior) | 2 | Compose, ARCore, Maps SDK |
| Backend fejlesztő | 2 | API, integrációk, SimplePay |
| UX/UI designer | 1 | Design system, prototípus |
| QA mérnök | 1 | Manuális + automata tesztek |
| DevOps | 1 (rész) | CI/CD, monitoring |
| Product Owner | 1 | Backlog, stakeholder mgmt |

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
|----------|-------------|-------|-----------|
| e-közmű API nem elérhető / változik | Közepes | Magas | Adapter layer, mockok, korai integrációs teszt |
| AR pontosság < 1m | Magas | Közepes | LiDAR preferálás, felhasználói figyelmeztetés |
| Ügyfélkapu+ API változás | Alacsony | Magas | OpenID Connect szabvány, DÁP fallback |
| SimplePay SDK inkompatibilitás | Alacsony | Magas | OTP egyeztetés, korai SDK integráció |
| EOV ↔ WGS84 transzformációs hiba | Közepes | Magas | proj4 validáció, referencia pontok |
| App Store elutasítás | Alacsony | Közepes | Apple/Google guidelines korai review |
| Offline adatok elavulnak | Közepes | Alacsony | 30 napos frissítési emlékeztető |
| Jogszabályi díjváltozás | Alacsony | Alacsony | Server-side konfiguráció |

---

## Függelékek

### A. Képernyő-azonosítók

| ID | Név | Csoport | Tab |
|----|-----|---------|-----|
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
- `ekozmu-wireframes.jsx` — Wireframe React forráskód

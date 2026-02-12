# CLAUDE.md — E-Közmű Mobil projekt szabályok

> Ez a fájl AI fejlesztőeszközök (Claude Code, Cursor, Copilot) számára tartalmaz projekt-szintű utasításokat.
> Minden kódgenerálás során kövesd ezeket a szabályokat.

## Projekt áttekintés

E-Közmű Mobil: közműegyeztetési mobil alkalmazás. Natív iOS (SwiftUI) és Android (Jetpack Compose) alkalmazás, közös backend API-val.

**Fő dokumentumok:**
- `docs/E-Kozmu_Mobil_Specifikacio.md` — Teljes specifikáció (képernyők, API, adatmodellek, negatív ágak)
- `docs/SEQUENCE_DIAGRAMS.md` — Mermaid sequence diagramok a kritikus flow-khoz
- `docs/DEPENDENCIES.md` — Dependency lista pontos verziókkal
- `docs/WIREFRAME_MAP.md` — Képernyő-azonosító → wireframe mapping
- `fixtures/` — Mock adatok teszteléshez

---

## Általános szabályok

### Nyelv és lokalizáció
- **Kód:** angol (változók, függvények, kommentek)
- **UI szövegek:** magyar (hu-HU), MINDIG lokalizációs fájlból (`Localizable.strings` / `strings.xml`)
- **Soha ne hardcode-olj magyar szöveget a kódba** — mindig string resource-ot használj
- **Commit üzenetek:** angol, imperative mood (`Add payment flow`, nem `Added payment flow`)
- **Dokumentáció:** magyar (a megrendelő nyelve)

### Kódstílus
- **Sorhossz:** max 120 karakter
- **Indentálás:** 4 space (nem tab)
- **Zárójelek:** same-line (K&R stílus)
- **Elnevezések:**
  - Swift: `camelCase` változók, `PascalCase` típusok, `SCREAMING_SNAKE` konstansok
  - Kotlin: ugyanaz mint Swift
  - Fájlok: `PascalCase.swift` / `PascalCase.kt`

### Architektúra
- **MVVM** pattern mindkét platformon
- **Dependency Injection:** Swinject (iOS) / Hilt (Android)
- **Reactive:** Combine (iOS) / Kotlin Flow (Android)
- **Navigáció:** SwiftUI NavigationStack (iOS) / Compose Navigation (Android)
- **Egy ViewModel per képernyő** (kivéve shared ViewModelek mint `AuthViewModel`)

---

## iOS-specifikus szabályok

### SwiftUI
```swift
// ✅ HELYES: Strukturált View
struct HomeView: View {
    @StateObject private var viewModel = HomeViewModel()
    
    var body: some View {
        // Prefer smaller extracted views
        ScrollView {
            dashboardHeader
            quickAccessGrid
            activeCasesList
        }
        .task { await viewModel.loadDashboard() }
        .refreshable { await viewModel.loadDashboard() }
    }
    
    private var dashboardHeader: some View { ... }
}

// ❌ HELYTELEN: Mindent egy body-ba
struct HomeView: View {
    var body: some View {
        ScrollView {
            // 200 soros body...
        }
    }
}
```

### Hálózati hívások
```swift
// ✅ HELYES: Strukturált error handling
func loadCases() async {
    isLoading = true
    defer { isLoading = false }
    
    do {
        let response = try await apiClient.get(CasesResponse.self, from: .cases(status: .active, limit: 5))
        self.cases = response.items
        self.error = nil
    } catch let error as APIError {
        switch error {
        case .unauthorized:
            authService.logout()
        case .networkUnavailable:
            self.cases = try? await cacheService.getCachedCases()
            self.error = .offline
        default:
            self.error = .general(error.localizedDescription)
        }
    }
}

// ❌ HELYTELEN: try? mindent elnyel
func loadCases() async {
    let cases = try? await apiClient.get(...)
    self.cases = cases ?? []
}
```

### Token kezelés
```swift
// Keychain-t használj, SOHA nem UserDefaults-ot tokenekhez
// ✅
KeychainService.store(key: "access_token", value: token)

// ❌
UserDefaults.standard.set(token, forKey: "access_token")
```

### Tesztelés
```bash
# Unit tesztek futtatása
xcodebuild test -scheme EKozmuMobil -destination 'platform=iOS Simulator,name=iPhone 15'

# Egyetlen teszt class
xcodebuild test -scheme EKozmuMobil -only-testing:EKozmuMobilTests/CoordinateServiceTests
```

---

## Android-specifikus szabályok

### Jetpack Compose
```kotlin
// ✅ HELYES: State hoisting, ViewModel-ből
@Composable
fun HomeScreen(viewModel: HomeViewModel = hiltViewModel()) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    
    HomeContent(
        cases = uiState.cases,
        isLoading = uiState.isLoading,
        onRefresh = viewModel::loadDashboard,
        onCaseTap = { id -> navController.navigate("case/$id") }
    )
}

// ✅ Stateless composable (tesztelhető)
@Composable
fun HomeContent(
    cases: List<Case>,
    isLoading: Boolean,
    onRefresh: () -> Unit,
    onCaseTap: (String) -> Unit
) { ... }

// ❌ HELYTELEN: ViewModel közvetlenül a composable-ben
@Composable
fun HomeScreen() {
    val viewModel = viewModel<HomeViewModel>()
    // Nem tesztelhető, nem preview-zható
}
```

### Hálózat
```kotlin
// ✅ Retrofit + sealed class
sealed class ApiResult<out T> {
    data class Success<T>(val data: T) : ApiResult<T>()
    data class Error(val code: Int, val message: String) : ApiResult<Nothing>()
    data object NetworkError : ApiResult<Nothing>()
    data object Loading : ApiResult<Nothing>()
}
```

### Tesztelés
```bash
# Unit tesztek
./gradlew testDebugUnitTest

# Instrumented tesztek
./gradlew connectedDebugAndroidTest

# Egyetlen teszt class
./gradlew testDebugUnitTest --tests "hu.ekozmu.mobile.core.service.CoordinateServiceTest"
```

---

## Közös szabályok mindkét platformra

### Képernyő implementáció checklist

Minden képernyő implementálásakor kövesd ezt a sorrendet:

1. **Model:** Data class / struct a specifikáció 4. fejezete alapján
2. **Service:** API hívás a specifikáció 7. fejezete alapján
3. **ViewModel:** Üzleti logika + állapotkezelés
4. **View:** UI a wireframe és design system alapján
5. **Happy path tesztelés:** Unit test a ViewModel-re
6. **Negatív ágak:** A specifikáció „Negatív ágak" szekciója alapján error handling
7. **Offline viselkedés:** A specifikáció 9. fejezete (Offline architektúra) alapján
8. **Accessibility:** VoiceOver / TalkBack label-ek, minimum tap target 44pt/48dp

### Error handling minta

```
// Minden képernyőn legyen:
// 1. Loading state (skeleton / spinner)
// 2. Error state (hibaüzenet + retry gomb)
// 3. Empty state (ha nincs adat)
// 4. Offline state (cache + offline banner)
// 5. Success state (normál megjelenítés)

enum ScreenState<T> {
    case loading
    case success(T)
    case error(AppError)
    case empty
    case offline(cached: T?)
}
```

### EOV ↔ WGS84 koordináta transzformáció

```
// KRITIKUS: Mindig validáld a referencia pontokkal!
// Budapest Gellért-hegy: EOV(649254, 238374) ≈ WGS84(47.4856, 19.0453)
// Debrecen Nagytemplom: EOV(858134, 237818) ≈ WGS84(47.5314, 21.6249)
// Sopron Tűztorony: EOV(463866, 262917) ≈ WGS84(47.6865, 16.5918)
//
// Megengedett eltérés: < 1 méter
// Ha a teszt referencia pontok > 1m eltérést mutatnak, a proj4 definíció hibás!
```

### Biztonsági szabályok

- **SOHA ne logolj:** access_token, refresh_token, password, személyes adat
- **SOHA ne tárold plain text-ben:** tokenek, PIN, biometrikus adat
- **MINDIG használj:** HTTPS, certificate pinning (production), input sanitization
- **API kulcsok:** environment variable / build configuration, SOHA nem source code-ban

### Git workflow

```
main          ← production release
├── develop   ← integrációs branch
│   ├── feature/EGY-01-type-selection    ← képernyőnkénti feature branch
│   ├── feature/MAP-01-map-view
│   ├── fix/HPOT-01-deadline-calculation
│   └── ...

Branch naming: feature/{SCREEN_ID}-{short-description}
                fix/{SCREEN_ID}-{short-description}
                chore/{description}

PR: legalább 1 review, CI zöld, tesztek passz
```

### CI/CD

```yaml
# Minden PR-nél:
- Lint (SwiftLint / ktlint)
- Unit tesztek
- Build (debug)

# Develop merge-nél:
- Teljes tesztkészlet
- UI tesztek
- Build (release)
- TestFlight / Firebase App Distribution deploy

# Main merge-nél (release):
- Teljes tesztkészlet
- Security scan
- App Store / Play Store upload
```

---

## Hasznos parancsok

```bash
# Mock szerver indítása (fejlesztés közben)
cd fixtures && npx json-server --watch mock-api.json --port 3001

# iOS szimulátorban futtatás
open -a Simulator && xcodebuild -scheme EKozmuMobil -destination 'platform=iOS Simulator,name=iPhone 15' build

# Android emulátoron futtatás
./gradlew installDebug && adb shell am start -n hu.ekozmu.mobile/.MainActivity
```

---

## Tudnivalók erről a projektről

- A **314/2012. Korm. rendelet** szabályozza a közműegyeztetési díjakat — ezek nem módosíthatók kliens oldalon
- Az **e-közmű rendszer** (Lechner Tudásközpont) WMS/WMTS szolgáltatása lehet lassú — mindig legyen timeout és fallback
- Az **Ügyfélkapu+** és **DÁP** rendszerek állami infrastruktúra — számíts időszakos karbantartásra (hétvégén)
- A **SimplePay SDK** nem open source — az OTP-vel külön SDK hozzáférési szerződés szükséges
- **EOV koordináta rendszer** magyar sajátosság — a legtöbb globális lib nem ismeri, proj4 definíció kell

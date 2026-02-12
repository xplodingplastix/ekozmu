# E-Közmű Mobil — Függőségek (Flutter/Dart)

> Pontos verziók, hogy az AI fejlesztőeszköz ne válasszon inkompatibilis csomagokat.
> Utolsó frissítés: 2026.02.12

---

## pubspec.yaml

```yaml
name: ekozmu_mobil
description: E-Közmű Mobil — közműegyeztetési alkalmazás
version: 1.0.0+1
publish_to: none

environment:
  sdk: ">=3.5.0 <4.0.0"
  flutter: ">=3.24.0"

dependencies:
  flutter:
    sdk: flutter
  flutter_localizations:
    sdk: flutter

  # --- State Management ---
  flutter_bloc: ^8.1.6              # BLoC/Cubit
  equatable: ^2.0.5                 # Value equality (state-ekhez)

  # --- Navigáció ---
  go_router: ^14.2.0               # Declarative routing + deep links

  # --- Dependency Injection ---
  get_it: ^7.7.0                   # Service locator
  injectable: ^2.4.2               # Kód generálás DI-hoz

  # --- Hálózat ---
  dio: ^5.5.0                      # HTTP kliens (interceptors, multipart)
  pretty_dio_logger: ^1.4.0        # Debug logging (csak dev)
  connectivity_plus: ^6.0.3        # Online/offline detektálás

  # --- Auth ---
  flutter_appauth: ^7.0.1          # OpenID Connect (ÜK+/DÁP)
  flutter_secure_storage: ^9.2.2   # Keychain (iOS) / EncryptedSharedPrefs (Android)

  # --- Lokális adatbázis ---
  drift: ^2.19.0                   # SQLite ORM (type-safe queries)
  sqlite3_flutter_libs: ^0.5.24    # SQLite natív lib
  # sqlcipher_flutter_libs: ^0.6.0 # Titkosított SQLite (production-ben!)

  # --- Modell generálás ---
  freezed_annotation: ^2.4.4       # Immutable data classes
  json_annotation: ^4.9.0          # JSON serialization

  # --- Térkép ---
  flutter_map: ^7.0.2              # OpenStreetMap térkép (ingyenes!)
  flutter_map_tile_caching: ^9.1.0 # Offline tile cache (MBTiles)
  latlong2: ^0.9.1                 # LatLng típusok
  proj4dart: ^2.1.0                # EOV ↔ WGS84 koordináta transzformáció

  # --- Helymeghatározás ---
  geolocator: ^12.0.0              # GPS
  permission_handler: ^11.3.1      # Rendszerengedélyek (kamera, GPS, push)

  # --- AR (platform channel bridge) ---
  # Az AR natív kód, nincs Flutter csomag — platform channel-en keresztül
  # iOS: ARKit (natív Swift a ios/ mappában)
  # Android: ARCore (natív Kotlin az android/ mappában)

  # --- Push értesítések ---
  firebase_core: ^3.3.0
  firebase_messaging: ^15.0.4      # FCM push
  flutter_local_notifications: ^17.2.1  # Lokális értesítések

  # --- Analytics ---
  firebase_analytics: ^11.2.1
  firebase_crashlytics: ^4.0.4

  # --- Fizetés ---
  url_launcher: ^6.3.0             # SimplePay redirect (külső böngésző)
  uni_links: ^0.5.1                # Deep link callback (ekozmu://payment/result)

  # --- Fájl kezelés ---
  file_picker: ^8.0.6              # Fájl kiválasztás (PDF, DXF, JPG, PNG)
  image_picker: ^1.1.2             # Kamera fotó
  path_provider: ^2.1.3            # App document directory
  share_plus: ^9.0.0               # Megosztás (PDF)
  
  # --- PDF ---
  flutter_pdfview: ^1.3.2          # PDF megjelenítés (PDF-01)

  # --- UI ---
  cached_network_image: ^3.3.1     # Kép cache
  shimmer: ^3.0.0                  # Loading skeleton
  lottie: ^3.1.2                   # Animációk (onboarding, success)
  google_fonts: ^6.2.1             # Tipográfia
  intl: ^0.19.0                    # Dátum/szám formázás (HU)

  # --- Biometria ---
  local_auth: ^2.2.0               # Face ID / Touch ID / fingerprint

  # --- In-App Purchase ---
  in_app_purchase: ^3.2.0          # App Store / Play Store előfizetés

  # --- Background ---
  workmanager: ^0.5.2              # Background sync
  flutter_background_downloader: ^0.1.0  # Offline térkép letöltés

  # --- Egyéb ---
  uuid: ^4.4.2                     # Draft ID generálás
  shared_preferences: ^2.3.0       # Egyszerű key-value (onboarding flag, stb.)
  logger: ^2.4.0                   # Strukturált logging

dev_dependencies:
  flutter_test:
    sdk: flutter

  # --- Kód generálás ---
  build_runner: ^2.4.11
  freezed: ^2.5.2                  # Immutable class generátor
  json_serializable: ^6.8.0        # JSON generátor
  injectable_generator: ^2.6.1     # DI generátor
  drift_dev: ^2.19.0               # Drift tábla generátor

  # --- Lint ---
  very_good_analysis: ^6.0.0       # Strict lint szabályok

  # --- Tesztelés ---
  bloc_test: ^9.1.7                # Cubit/BLoC tesztelés
  mocktail: ^1.0.4                 # Mock generálás
  golden_toolkit: ^0.15.0          # UI snapshot tesztek

  # --- Integration test ---
  integration_test:
    sdk: flutter

flutter:
  generate: true                   # flutter_localizations generálás
  uses-material-design: true
```

---

## Platform-specifikus (csak AR-hoz)

### iOS — Podfile kiegészítés

```ruby
# ios/Podfile — minimum target
platform :ios, '16.0'

# ARKit a Runner target-ben automatikusan elérhető (rendszer framework)
```

### iOS — Info.plist engedélyek

```xml
<key>NSCameraUsageDescription</key>
<string>Kamera hozzáférés szükséges az AR módhoz és helyszíni fotók készítéséhez.</string>
<key>NSLocationWhenInUseUsageDescription</key>
<string>Helymeghatározás szükséges a közművezetékek megjelenítéséhez.</string>
<key>CFBundleURLTypes</key>
<array>
  <dict>
    <key>CFBundleURLSchemes</key>
    <array><string>ekozmu</string></array>
  </dict>
</array>
```

### Android — build.gradle.kts

```kotlin
android {
    compileSdk = 35
    defaultConfig {
        minSdk = 29          // Android 10
        targetSdk = 35
    }
}

dependencies {
    // ARCore (csak az android/ natív kódban, nem a Flutter részben)
    implementation("com.google.ar:core:1.43.0")
}
```

---

## Backend (javasolt) — Node.js/TypeScript

```json
{
  "engines": { "node": ">=20.0.0" },
  "dependencies": {
    "express": "^4.19.0",
    "cors": "^2.8.5",
    "helmet": "^7.1.0",
    "jsonwebtoken": "^9.0.2",
    "jwks-rsa": "^3.1.0",
    "multer": "^1.4.5-lts.1",
    "pg": "^8.12.0",
    "redis": "^4.6.0",
    "firebase-admin": "^12.2.0",
    "zod": "^3.23.0"
  },
  "devDependencies": {
    "typescript": "^5.5.0",
    "vitest": "^1.6.0",
    "json-server": "^1.0.0-beta.1"
  }
}
```

---

## Fejlesztői eszközök

| Eszköz | Verzió | Cél |
|--------|--------|-----|
| Flutter SDK | 3.24+ | Build + run |
| Dart SDK | 3.5+ | Kód generálás, tesztek |
| Android Studio / VS Code | Latest | IDE |
| Xcode | 15.4+ | iOS build (macOS-en) |
| Node.js | 20 LTS | Mock szerver, backend |
| json-server | 1.0.0-beta | Mock API |

---

## Kód generálás — parancsok

```bash
# FONTOS: Minden freezed/drift/injectable módosítás után futtasd:
dart run build_runner build --delete-conflicting-outputs

# Fejlesztés közben (automatikus újragenerálás):
dart run build_runner watch --delete-conflicting-outputs

# Lokalizáció generálás (app_hu.arb módosítás után):
flutter gen-l10n
```

## Verzió frissítési szabályok

1. **Patch** (x.y.Z): automatikus
2. **Minor** (x.Y.0): teszteléssel
3. **Major** (X.0.0): breaking change review
4. **Firebase BOM**: mindig együtt frissítsd az összes firebase csomagot

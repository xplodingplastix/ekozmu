# E-Közmű Mobil — Függőségek (Dependencies)

> Pontos verziók, hogy az AI fejlesztőeszköz ne válasszon inkompatibilis csomagokat.
> Utolsó frissítés: 2026.02.12

---

## iOS — Swift Package Manager

```swift
// Package.swift / Xcode SPM dependencies

dependencies: [
    // MARK: - Hálózat
    .package(url: "https://github.com/Alamofire/Alamofire.git", from: "5.9.0"),
    // HTTP kliens, interceptor-ok, request retry, multipart upload
    
    // MARK: - Biztonság
    .package(url: "https://github.com/evgenyneu/keychain-swift.git", from: "24.0.0"),
    // Keychain wrapper — token tárolás
    
    // MARK: - Dependency Injection
    .package(url: "https://github.com/Swinject/Swinject.git", from: "2.9.0"),
    // DI container
    
    // MARK: - Koordináta transzformáció
    .package(url: "https://github.com/paxswill/SwiftProj.git", from: "1.2.0"),
    // proj4 wrapper — EOV ↔ WGS84
    // FONTOS: Ha SwiftProj nem elérhető, alternatíva:
    // JavaScript proj4js bridge, vagy saját implementáció a specben megadott definícióval
    
    // MARK: - Képkezelés
    .package(url: "https://github.com/kean/Nuke.git", from: "12.7.0"),
    // Async image loading + cache — tile-ok, profilkép, dokumentum thumbnail
    
    // MARK: - Adatbázis (offline)
    // Core Data (rendszer, nincs külső dep)
    // SQLite MBTiles olvasáshoz:
    .package(url: "https://github.com/nicklockwood/FMDB.git", from: "2.7.0"),
    // Vagy natív SQLite3 (C API, rendszer)
    
    // MARK: - Analytics
    .package(url: "https://github.com/firebase/firebase-ios-sdk.git", from: "11.0.0"),
    // FirebaseAnalytics, FirebaseCrashlytics, FirebaseMessaging (push)
    
    // MARK: - PDF megjelenítés
    // PDFKit (rendszer, nincs külső dep)
    
    // MARK: - AR
    // ARKit (rendszer, nincs külső dep)
    
    // MARK: - Térkép
    // MapKit (rendszer, nincs külső dep)
    
    // MARK: - Lottie (animációk — opcionális)
    .package(url: "https://github.com/airbnb/lottie-spm.git", from: "4.4.0"),
    // Onboarding animációk, success checkmark
]
```

### iOS minimum deployment target

```
iOS 16.0
Swift 5.9
Xcode 15.4+
```

### iOS rendszer framework-ök (nem kell telepíteni)

| Framework | Használat |
|-----------|----------|
| SwiftUI | UI |
| Combine | Reactive programming |
| MapKit | Térkép |
| ARKit | Kiterjesztett valóság |
| CoreLocation | GPS |
| AVFoundation | Kamera (fotó, AR) |
| PDFKit | PDF megjelenítés |
| CoreData | Lokális adatbázis |
| LocalAuthentication | Face ID / Touch ID |
| UserNotifications | Push értesítések |
| StoreKit 2 | In-App Purchase |
| WebKit | SimplePay SFSafariViewController |
| CryptoKit | Token kezelés |

---

## Android — Gradle (Kotlin DSL)

```kotlin
// app/build.gradle.kts

plugins {
    id("com.android.application") version "8.5.0"
    id("org.jetbrains.kotlin.android") version "1.9.24"
    id("com.google.dagger.hilt.android") version "2.51"
    id("com.google.gms.google-services") version "4.4.2"
    id("com.google.firebase.crashlytics") version "3.0.1"
}

android {
    compileSdk = 35
    defaultConfig {
        minSdk = 29          // Android 10
        targetSdk = 35       // Android 15
    }
    composeOptions {
        kotlinCompilerExtensionVersion = "1.5.14"
    }
}

dependencies {
    // MARK: - Compose UI
    val composeBom = platform("androidx.compose:compose-bom:2024.06.00")
    implementation(composeBom)
    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.material3:material3")
    implementation("androidx.compose.ui:ui-tooling-preview")
    implementation("androidx.activity:activity-compose:1.9.0")
    implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.8.2")
    implementation("androidx.lifecycle:lifecycle-runtime-compose:2.8.2")
    implementation("androidx.navigation:navigation-compose:2.7.7")
    
    // MARK: - Hálózat
    implementation("com.squareup.retrofit2:retrofit:2.11.0")
    implementation("com.squareup.retrofit2:converter-gson:2.11.0")
    implementation("com.squareup.okhttp3:okhttp:4.12.0")
    implementation("com.squareup.okhttp3:logging-interceptor:4.12.0")
    // HTTP kliens, interceptor-ok, multipart upload
    
    // MARK: - JSON
    implementation("com.google.code.gson:gson:2.11.0")
    
    // MARK: - Dependency Injection
    implementation("com.google.dagger:hilt-android:2.51")
    kapt("com.google.dagger:hilt-compiler:2.51")
    implementation("androidx.hilt:hilt-navigation-compose:1.2.0")
    
    // MARK: - Adatbázis (offline)
    implementation("androidx.room:room-runtime:2.6.1")
    implementation("androidx.room:room-ktx:2.6.1")
    kapt("androidx.room:room-compiler:2.6.1")
    // Room — offline case cache, notification cache
    
    // MARK: - Koordináta transzformáció
    implementation("org.locationtech.proj4j:proj4j:1.3.0")
    // EOV ↔ WGS84 — EPSG:23700 definíció a specben
    
    // MARK: - Képkezelés
    implementation("io.coil-kt:coil-compose:2.7.0")
    // Async image loading + cache
    
    // MARK: - Biztonság
    implementation("androidx.security:security-crypto:1.1.0-alpha06")
    // EncryptedSharedPreferences — token tárolás
    
    // MARK: - Biometria
    implementation("androidx.biometric:biometric:1.2.0-alpha05")
    
    // MARK: - Firebase
    implementation(platform("com.google.firebase:firebase-bom:33.1.0"))
    implementation("com.google.firebase:firebase-analytics")
    implementation("com.google.firebase:firebase-crashlytics")
    implementation("com.google.firebase:firebase-messaging")
    // Analytics, crash reporting, push notifications
    
    // MARK: - Térkép
    implementation("com.google.android.gms:play-services-maps:18.2.0")
    implementation("com.google.maps.android:maps-compose:5.0.1")
    implementation("com.google.android.gms:play-services-location:21.3.0")
    
    // MARK: - AR
    implementation("com.google.ar:core:1.43.0")
    implementation("io.github.sceneview:arsceneview:2.2.0")
    // ARCore + SceneView (Compose-kompatibilis AR)
    
    // MARK: - PDF megjelenítés
    implementation("io.github.nicehash:android-pdf-viewer:3.2.0-beta.3")
    // Vagy: AndroidX PDF (ha elérhető)
    
    // MARK: - Animáció (opcionális)
    implementation("com.airbnb.android:lottie-compose:6.4.0")
    
    // MARK: - In-App Purchase
    implementation("com.android.billingclient:billing-ktx:6.2.1")
    
    // MARK: - Background work
    implementation("androidx.work:work-runtime-ktx:2.9.0")
    // Background upload, offline sync
    
    // MARK: - Tesztelés
    testImplementation("junit:junit:4.13.2")
    testImplementation("org.jetbrains.kotlinx:kotlinx-coroutines-test:1.8.1")
    testImplementation("io.mockk:mockk:1.13.11")
    testImplementation("app.cash.turbine:turbine:1.1.0")  // Flow tesztelés
    
    androidTestImplementation(composeBom)
    androidTestImplementation("androidx.compose.ui:ui-test-junit4")
    androidTestImplementation("androidx.test.espresso:espresso-core:3.5.1")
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
    "amqplib": "^0.10.0",
    "firebase-admin": "^12.2.0",
    "axios": "^1.7.0",
    "winston": "^3.13.0",
    "zod": "^3.23.0"
  },
  "devDependencies": {
    "typescript": "^5.5.0",
    "tsx": "^4.15.0",
    "vitest": "^1.6.0",
    "@types/express": "^4.17.0",
    "json-server": "^1.0.0-beta.1"
  }
}
```

---

## Fejlesztői eszközök

| Eszköz | Verzió | Cél |
|--------|--------|-----|
| Xcode | 15.4+ | iOS build |
| Android Studio | Iguana (2024.1.1)+ | Android build |
| Node.js | 20 LTS | Backend, mock szerver |
| Docker | 24+ | Backend konténerizáció |
| json-server | 1.0.0-beta.1 | Mock API (fejlesztés közben) |
| SwiftLint | 0.55+ | iOS lint |
| ktlint | 1.3+ | Android lint |

---

## Verzió frissítési szabályok

1. **Patch verziók** (x.y.Z): automatikusan frissíthetők
2. **Minor verziók** (x.Y.0): frissítés teszteléssel
3. **Major verziók** (X.0.0): külön döntés szükséges, breaking change review
4. **Firebase BOM**: mindig a teljes BOM-ot frissítsd egyszerre
5. **Compose BOM**: mindig a teljes BOM-ot frissítsd egyszerre

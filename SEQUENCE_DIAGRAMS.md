# E-Közmű Mobil — Sequence diagramok

> Mermaid formátum — a GitHub automatikusan rendereli `.md` fájlokban.
> Minden diagram egy kritikus rendszer-interakciót ír le, amit az AI fejlesztőnek implementálnia kell.

---

## 1. Autentikáció (Ügyfélkapu+ / DÁP)

```mermaid
sequenceDiagram
    actor User
    participant App as E-Közmű App
    participant Browser as System Browser
    participant Backend as E-Közmű Backend
    participant IDP as Ügyfélkapu+ / DÁP

    User->>App: „Bejelentkezés Ügyfélkapu+-szal" tap
    App->>App: Generate state + PKCE code_verifier
    App->>Browser: Open authorize URL<br/>(ASWebAuthenticationSession / Custom Tab)
    Browser->>IDP: GET /authorize?client_id=ekozmu-mobile<br/>&redirect_uri=ekozmu://auth/callback<br/>&response_type=code&scope=openid profile<br/>&state={state}&code_challenge={challenge}
    
    IDP->>User: Login form (ÜK+ / DÁP)
    
    alt Sikeres bejelentkezés
        User->>IDP: Credentials megadása
        IDP->>Browser: 302 Redirect → ekozmu://auth/callback?code={code}&state={state}
        Browser->>App: Deep link callback
        App->>App: Validate state
        App->>Backend: POST /api/v1/auth/token<br/>{ code, redirect_uri, provider, code_verifier }
        Backend->>IDP: POST /token (code exchange)
        IDP-->>Backend: { id_token, access_token }
        Backend->>Backend: Validate id_token, create/find user
        Backend-->>App: { access_token, refresh_token, expires_in, user }
        App->>App: Store tokens in Keychain / EncryptedSharedPrefs
        App->>User: Navigate → HOME-01
    
    else Felhasználó megszakítja
        User->>Browser: Back / Cancel
        Browser->>App: Cancelled callback
        App->>User: Visszatérés LOG-01 (nincs hibaüzenet)
    
    else IDP nem elérhető
        Browser->>Browser: Connection error / timeout
        Browser->>App: Error callback
        App->>User: „Az Ügyfélkapu+ jelenleg nem elérhető.<br/>Próbálja a DÁP-ot, vagy próbálja később."
    
    else Érvénytelen auth code
        App->>Backend: POST /api/v1/auth/token { invalid_code }
        Backend->>IDP: POST /token
        IDP-->>Backend: 400 invalid_grant
        Backend-->>App: 401 { error: "INVALID_AUTH_CODE" }
        App->>User: „Sikertelen bejelentkezés. Kérjük próbálja újra."
    end
```

## 2. Token refresh és session kezelés

```mermaid
sequenceDiagram
    actor User
    participant App as E-Közmű App
    participant Backend as E-Közmű Backend
    
    Note over App: Bármely API hívás előtt
    App->>App: Check: access_token expired?
    
    alt Token érvényes
        App->>Backend: GET /api/v1/cases<br/>Authorization: Bearer {access_token}
        Backend-->>App: 200 OK { data }
    
    else Token lejárt, refresh szükséges
        App->>Backend: POST /api/v1/auth/refresh<br/>{ refresh_token }
        
        alt Refresh sikeres
            Backend-->>App: { access_token, expires_in }
            App->>App: Store new token
            App->>Backend: GET /api/v1/cases<br/>Authorization: Bearer {new_access_token}
            Backend-->>App: 200 OK { data }
        
        else Refresh token is lejárt (30 nap)
            Backend-->>App: 401 { error: "REFRESH_EXPIRED" }
            App->>App: Clear all tokens
            App->>User: Toast: „A munkamenet lejárt"
            App->>User: Navigate → LOG-01
        end
    
    else 30 perc inaktivitás
        App->>App: Inactivity timer fired
        App->>User: Biometric prompt (Face ID / Touch ID)
        
        alt Biometric sikeres
            App->>App: Reset inactivity timer
            App->>User: Continue normally
        
        else Biometric 3x sikertelen
            App->>App: Clear session (keep refresh_token)
            App->>User: Navigate → LOG-01 (full re-auth)
        
        else Biometric nem elérhető
            App->>User: Navigate → LOG-01 (full re-auth)
        end
    end
```

## 3. Közműegyeztetés wizard — teljes flow

```mermaid
sequenceDiagram
    actor User
    participant App as E-Közmű App
    participant Backend as E-Közmű Backend
    participant SimplePay as OTP SimplePay
    participant EKozmu as e-közmű (Lechner)

    Note over User,EKozmu: EGY-01: Típusválasztás
    User->>App: Típus kiválasztása (nyilatkozat_altalanos)
    App->>App: Autosave draft (step 1)

    Note over User,EKozmu: EGY-02: Terület kijelölése
    User->>App: Település + HRSZ megadás
    App->>Backend: GET /api/v1/operators?hrsz=4523/1&settlement=Budapest
    
    alt Üzemeltetők találhatók
        Backend-->>App: { operators: [FŐGÁZ, Vízművek, ELMŰ, ...] }
        App->>User: Üzemeltetők megjelenítése (zöld pipa)
    else HRSZ nem található
        Backend-->>App: 404 { error: "HRSZ_NOT_FOUND" }
        App->>User: „Ez a helyrajzi szám nem található"
    else 0 üzemeltető
        Backend-->>App: { operators: [] }
        App->>User: „Nem található regisztrált üzemeltető"<br/>Tovább gomb disabled
    end
    
    App->>App: Autosave draft (step 2)

    Note over User,EKozmu: EGY-03: Dokumentumfeltöltés
    User->>App: Fájlok kiválasztása / fotó készítés
    
    loop Minden fájlra
        App->>App: Validate (format, size, georef)
        alt Validációs figyelmeztetés
            App->>User: ⚠️ „A fájl nem georeferált"<br/>(nem blokkol)
        end
    end
    
    App->>App: Autosave draft (step 3)

    Note over User,EKozmu: EGY-04: Összegzés + Fizetés
    User->>App: ÁSZF elfogadás ✓
    User->>App: „Fizetés és beküldés" tap
    App->>App: Disable button (dupla fizetés megelőzés)
    
    App->>Backend: POST /api/v1/payments/init<br/>{ amount: 19050, currency: "HUF" }
    
    alt SimplePay init sikeres
        Backend-->>App: { transactionId, paymentUrl }
        App->>SimplePay: Open paymentUrl (Safari/Custom Tab)
        User->>SimplePay: Kártya adatok megadása
        
        alt Fizetés sikeres
            SimplePay->>App: Callback: ekozmu://payment/result?status=success
            App->>Backend: POST /api/v1/cases (multipart)
            
            alt Kérelem beküldés sikeres
                Backend->>EKozmu: Forward kérelem
                Backend-->>App: 201 { id: "EK-2026-04852" }
                App->>User: PAY-OK képernyő ✅
            
            else Kérelem beküldés sikertelen (fizetés MEGTÖRTÉNT)
                Backend-->>App: 500 Server Error
                App->>App: Queue retry (exponential backoff, max 10x)
                App->>User: „Fizetés sikeres, beküldés folyamatban..."
                
                loop Max 10 retry, 1 óráig
                    App->>Backend: POST /api/v1/cases (retry)
                    alt Sikeres
                        Backend-->>App: 201 Created
                        App->>User: Push notification: „Kérelme beküldve"
                    end
                end
            end
        
        else Fizetés sikertelen (kártya elutasítva)
            SimplePay->>App: Callback: status=failed&reason=insufficient_funds
            App->>User: „Elégtelen fedezet. Próbáljon másik kártyát."
            App->>App: Re-enable payment button
        
        else Felhasználó megszakítja
            SimplePay->>App: Callback: status=cancelled
            App->>User: „A fizetés megszakadt." (toast)
            App->>App: Re-enable payment button
        
        else SimplePay timeout (10 perc)
            App->>App: Timeout timer fires
            App->>User: „A fizetési munkamenet lejárt."
            App->>App: Re-enable payment button
        
        else Hálózat megszakad callback ELŐTT
            App->>App: Bizonytalan állapot
            App->>User: „Fizetés állapota ismeretlen"
            App->>Backend: GET /api/v1/payments/{transactionId}/status
            Note over App: Retry every 30s until resolved
        end
    
    else SimplePay init sikertelen
        Backend-->>App: 500 / timeout
        App->>User: „A fizetési rendszer nem elérhető"
        App->>User: „Mentés vázlatként" opció
        App->>App: Re-enable payment button
    end
```

## 4. Hiánypótlás flow

```mermaid
sequenceDiagram
    actor Operator as Üzemeltető
    participant EKozmu as e-közmű rendszer
    participant Backend as E-Közmű Backend
    participant Push as FCM / APNs
    participant App as E-Közmű App
    actor User as Tervező

    Note over Operator,User: Üzemeltető hiánypótlást kér
    Operator->>EKozmu: Hiánypótlási kérés rögzítése
    EKozmu->>Backend: Webhook / poll: supplement_requested
    Backend->>Backend: Create SupplementRequest record<br/>deadline = now + 30 days
    Backend->>Push: Send push notification
    Push->>App: „Hiánypótlás szükséges — EK-04756"
    
    alt Felhasználó az app-ban van
        App->>App: In-app notification badge update
        App->>User: Notification banner
    else Felhasználó NINCS az app-ban
        Push->>User: System push notification
    end

    Note over Backend,User: Határidő figyelmeztetések
    Backend->>Backend: Scheduled job (daily)
    
    alt 5 nap van hátra
        Backend->>Push: „Hiánypótlási határidő 5 nap múlva"
    end
    alt 3 nap van hátra
        Backend->>Push: „Hiánypótlási határidő 3 nap múlva"
    end
    alt 1 nap van hátra
        Backend->>Push: „⚠️ HOLNAP lejár a hiánypótlás!"
    end

    Note over User,App: Felhasználó válaszol
    User->>App: HPOT-01 megnyitás
    App->>Backend: GET /api/v1/cases/{id}
    Backend-->>App: Case with supplement details
    App->>User: Határidő számláló, üzemeltető kérése

    User->>App: Javított dokumentumok feltöltése + fotó
    User->>App: „Hiánypótlás beküldése" tap
    
    alt Határidő NEM járt le
        App->>Backend: POST /api/v1/cases/{id}/supplement<br/>(multipart: docs + comment)
        Backend->>EKozmu: Forward supplement
        Backend-->>App: 200 OK
        App->>User: „Hiánypótlás sikeresen beküldve" ✅
        App->>User: Navigate → UGY-02 (frissült státusz)
    
    else Határidő LEJÁRT
        App->>Backend: POST /api/v1/cases/{id}/supplement
        Backend-->>App: 422 { error: "DEADLINE_EXPIRED" }
        App->>User: „A határidő lejárt. A kérelem megszűnt."
    
    else Ügy közben lezárva
        App->>Backend: POST /api/v1/cases/{id}/supplement
        Backend-->>App: 422 { error: "CASE_ALREADY_CLOSED" }
        App->>User: „Ez az ügy már lezárásra került."
    end

    Note over Backend: Ha lejár és nincs válasz
    Backend->>Backend: Scheduled: deadline passed check
    Backend->>Backend: Case status → closed_expired
    Backend->>Push: „Ügy lezárva — hiánypótlás nem teljesült"
```

## 5. Offline szinkronizáció

```mermaid
sequenceDiagram
    participant Device as Eszköz állapot
    participant App as E-Közmű App
    participant DB as Lokális DB<br/>(Core Data / Room)
    participant Queue as Upload Queue
    participant Backend as E-Közmű Backend

    Note over Device,Backend: ONLINE → OFFLINE átmenet
    Device->>App: NWPathMonitor: connection lost
    App->>App: Set isOffline = true
    App->>App: Show „Offline mód" banner (persistent)
    
    Note over App,DB: Offline használat
    App->>DB: Read cached cases
    DB-->>App: Cached data (last sync timestamp)
    App->>App: Display with „Utolsó frissítés: 14:30" label
    
    App->>DB: Read offline map tiles (MBTiles)
    DB-->>App: Local tiles for downloaded areas
    App->>App: Display map with offline tiles
    
    Note over App,Queue: Offline akciók
    App->>DB: Save draft case (autosave)
    App->>DB: Save photo with geotag
    App->>Queue: Enqueue: upload photo when online
    App->>Queue: Enqueue: submit draft when online
    
    Note over Device,Backend: OFFLINE → ONLINE átmenet
    Device->>App: NWPathMonitor: connection restored
    App->>App: Set isOffline = false
    App->>App: Hide offline banner
    App->>App: Start sync sequence
    
    rect rgb(230, 245, 230)
        Note over App,Backend: Szinkronizáció sorrend
        
        Note over App,Backend: 1. Pending uploads (fotók, dokumentumok)
        loop Minden pending upload
            App->>Queue: Dequeue next upload
            App->>Backend: POST /upload (multipart)
            alt Sikeres
                Backend-->>App: 200 OK
                App->>Queue: Remove from queue
                App->>DB: Mark as uploaded
            else Sikertelen
                Backend-->>App: Error
                App->>Queue: Keep in queue, retry later
            end
        end
        
        Note over App,Backend: 2. Draft kérelmek beküldése (ha ready)
        App->>DB: Get submittable drafts
        loop Minden submittable draft
            App->>Backend: POST /api/v1/cases
            alt Sikeres
                Backend-->>App: 201 Created
                App->>DB: Update draft → submitted
                App->>App: Show notification
            end
        end
        
        Note over App,Backend: 3. Ügyeim frissítés
        App->>Backend: GET /api/v1/cases
        Backend-->>App: { items: [...] }
        App->>DB: Upsert cases (last-write-wins)
        
        Note over App,Backend: 4. Értesítések
        App->>Backend: GET /api/v1/notifications?since={lastSync}
        Backend-->>App: { items: [...] }
        App->>DB: Insert new notifications
        App->>App: Update badge count
    end
    
    App->>App: Update lastSyncTimestamp = now()
```

## 6. Térkép tile betöltés (online + offline fallback)

```mermaid
sequenceDiagram
    participant MapView as MapView
    participant TileProvider as Custom TileProvider
    participant OfflineStore as OfflineTileStore<br/>(MBTiles/SQLite)
    participant Cache as Memory Cache<br/>(NSCache / LRU)
    participant Backend as WMS Proxy

    MapView->>TileProvider: Request tile (z=15, x=18234, y=11567, layer=gas)
    
    TileProvider->>Cache: Check memory cache
    
    alt Cache HIT
        Cache-->>TileProvider: PNG data
        TileProvider-->>MapView: Render tile
    
    else Cache MISS
        TileProvider->>OfflineStore: Check offline MBTiles
        
        alt Offline tile EXISTS
            OfflineStore-->>TileProvider: PNG data
            TileProvider->>Cache: Store in memory cache
            TileProvider-->>MapView: Render tile
        
        else No offline tile
            alt ONLINE
                TileProvider->>Backend: GET /api/v1/tiles/gas/15/18234/11567.png
                
                alt Tile betöltés sikeres
                    Backend-->>TileProvider: PNG data (256×256)
                    TileProvider->>Cache: Store in memory cache
                    TileProvider-->>MapView: Render tile
                
                else Szerver hiba / timeout
                    Backend-->>TileProvider: Error / timeout
                    TileProvider-->>MapView: Grey placeholder tile
                    TileProvider->>MapView: Show toast: „Térképréteg nem elérhető"
                end
            
            else OFFLINE
                TileProvider-->>MapView: Grey placeholder tile
                Note over MapView: Alap térkép (MapKit/Google) továbbra is megjelenik
            end
        end
    end
```

## 7. Push értesítés → Deep link navigáció

```mermaid
sequenceDiagram
    participant Backend as E-Közmű Backend
    participant FCM as Firebase / APNs
    participant OS as iOS / Android OS
    participant App as E-Közmű App
    actor User

    Backend->>FCM: Send push<br/>{ title, body, data: { type, caseId, screen } }
    FCM->>OS: Deliver notification
    
    alt App FOREGROUND
        OS->>App: userNotificationCenter / onMessageReceived
        App->>App: Show in-app banner (nem OS notification)
        App->>App: Update notification badge
        User->>App: Tap banner
        App->>App: Parse deep link from notification data
        App->>App: Navigate to target screen
    
    else App BACKGROUND / KILLED
        OS->>User: System notification (notification center)
        
        alt User taps notification
            User->>OS: Tap notification
            OS->>App: Launch with notification payload
            App->>App: Check: is user authenticated?
            
            alt Authenticated
                App->>App: Parse: type=supplement_request, caseId=EK-04756
                App->>App: Navigate: Ügyeim tab → UGY-02 → HPOT-01
            
            else Not authenticated (session expired)
                App->>App: Store pending deep link
                App->>User: Show LOG-01
                User->>App: Login
                App->>App: Retrieve pending deep link
                App->>App: Navigate to stored target
            end
        
        else User dismisses notification
            Note over OS: Notification marked as delivered but not acted on
            Note over App: Badge count still incremented on next app open
        end
    end
```

---

## Deep link → Screen mapping (navigáció referencia)

| Notification type | Deep link | Target screen | Navigáció útvonal |
|-------------------|-----------|---------------|-------------------|
| `supplement_request` | `ekozmu://case/{id}/supplement` | HPOT-01 | Ügyeim tab → UGY-01 → UGY-02 → HPOT-01 |
| `statement_received` | `ekozmu://case/{id}` | UGY-02 | Ügyeim tab → UGY-01 → UGY-02 |
| `payment_confirmed` | `ekozmu://case/{id}` | UGY-02 | Ügyeim tab → UGY-01 → UGY-02 |
| `case_closed` | `ekozmu://case/{id}/pdf` | PDF-01 | Ügyeim tab → UGY-01 → UGY-02 → PDF-01 |
| `deadline_warning` | `ekozmu://case/{id}/supplement` | HPOT-01 | Ügyeim tab → UGY-01 → UGY-02 → HPOT-01 |
| `system` | `ekozmu://` | HOME-01 | Főoldal tab |

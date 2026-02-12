# CLAUDE.md — E-Közmű Mobil projekt szabályok

> AI fejlesztőeszközök (Claude Code, Cursor, Copilot) számára.

## Tech stack

- **Framework:** Flutter 3.24+ / Dart 3.5+
- **State management:** BLoC / Cubit (`flutter_bloc`)
- **Navigáció:** GoRouter (`go_router`)
- **DI:** `get_it` + `injectable`
- **HTTP:** `Dio`
- **Lokális DB:** `Drift` (SQLite) + `sqlcipher_flutter_libs`
- **Térkép:** `flutter_map` (OpenStreetMap, ingyenes, nincs API key)
- **AR:** Platform channels → ARKit (iOS) / ARCore (Android)
- **Auth:** `flutter_appauth` (OpenID Connect ÜK+/DÁP)
- **Token:** `flutter_secure_storage`
- **Modell generálás:** `freezed` + `json_serializable`

## Dokumentumok

| Fájl | Tartalom |
|------|---------|
| `docs/E-Kozmu_Mobil_Specifikacio.md` | Teljes spec (képernyők, API, negatív ágak) |
| `docs/SEQUENCE_DIAGRAMS.md` | 7 Mermaid sequence diagram |
| `docs/DEPENDENCIES.md` | pubspec.yaml pontos verziókkal |
| `docs/WIREFRAME_MAP.md` | Képernyő ID → UI elem leltár |
| `fixtures/mock-data.json` | Mock adatok |

## Nyelvi szabályok

- **Kód:** angol (változók, függvények, kommentek)
- **UI szövegek:** magyar — MINDIG `context.l10n.xxx` ARB fájlból, SOHA NE hardcode-olj
- **Commit:** angol, imperative (`Add payment flow`)

## Kódstílus

- Lint: `very_good_analysis`
- Sorhossz: max 120 karakter
- Indentálás: 2 space
- Elnevezés: `camelCase` változók, `PascalCase` osztályok, `snake_case` fájlok
- Trailing comma: mindig

## Architektúra — Feature-first + Cubit

```
lib/features/{feature_name}/
├── presentation/
│   ├── {feature}_page.dart       # Oldal
│   └── widgets/                  # Feature-specifikus widgetek
└── cubit/
    ├── {feature}_cubit.dart      # Üzleti logika
    └── {feature}_state.dart      # Freezed state class
```

- Egy Cubit per képernyő (kivéve shared: ConnectivityCubit, AuthCubit)
- Cubit-ban NINCS UI kód, Page-ben NINCS üzleti logika
- State mindig `@freezed` class (immutable)

## Helyes kódminták

### Widget
```dart
// ✅ Kis extracted widgetek + BlocBuilder
class HomePage extends StatelessWidget {
  const HomePage({super.key});
  @override
  Widget build(BuildContext context) {
    return BlocBuilder<HomeCubit, HomeState>(
      builder: (context, state) {
        if (state.isLoading && state.cases.isEmpty) return const LoadingState();
        if (state.error is NoConnection && state.cases.isEmpty) return const ErrorState.offline();
        if (state.cases.isEmpty) return const EmptyState();
        return RefreshIndicator(
          onRefresh: () => context.read<HomeCubit>().loadDashboard(),
          child: CustomScrollView(slivers: [
            const _DashboardHeader(),
            _ActiveCasesList(cases: state.cases),
            if (state.error is NoConnection) const SliverToBoxAdapter(child: OfflineBanner()),
          ]),
        );
      },
    );
  }
}
```

### Cubit error handling
```dart
// ✅ Strukturált, offline fallback
Future<void> loadCases() async {
  emit(state.copyWith(isLoading: true, error: null));
  try {
    final cases = await _caseService.getActiveCases(limit: 5);
    emit(state.copyWith(isLoading: false, cases: cases));
  } on NoConnection {
    final cached = await _database.getCachedCases();
    emit(state.copyWith(isLoading: false, cases: cached, error: const NoConnection()));
  } on Unauthorized {
    _authService.logout();
  } on ApiError catch (e) {
    emit(state.copyWith(isLoading: false, error: e));
  }
}
```

### State (Freezed)
```dart
@freezed
class HomeState with _$HomeState {
  const factory HomeState({
    @Default([]) List<Case> cases,
    @Default(0) int unreadCount,
    @Default(false) bool isLoading,
    ApiError? error,
    CaseDraft? pendingDraft,
  }) = _HomeState;
}
```

### Modell (Freezed + JSON)
```dart
@freezed
class Case with _$Case {
  const factory Case({
    required String id,
    required CaseStatus status,
    required String settlement,
    required String hrsz,
    @Default([]) List<OperatorResponse> operators,
    PaymentInfo? payment,
  }) = _Case;
  factory Case.fromJson(Map<String, dynamic> json) => _$CaseFromJson(json);
}
```

### Navigáció (GoRouter)
```dart
final router = GoRouter(
  redirect: (context, state) {
    final isLoggedIn = context.read<AuthCubit>().state.isAuthenticated;
    if (!isLoggedIn && state.matchedLocation != '/login') return '/login';
    return null;
  },
  routes: [
    StatefulShellRoute.indexedStack(
      builder: (_, __, child) => AppScaffold(child: child),
      branches: [/* 5 tabs */],
    ),
  ],
);
```

## Biztonsági szabályok

- SOHA ne logolj: access_token, refresh_token, jelszó
- Token: MINDIG `flutter_secure_storage`, SOHA NEM `SharedPreferences`
- API kulcsok: `--dart-define`, SOHA nem source code-ban
- HTTPS + certificate pinning production-ben

## Képernyő implementáció checklist

1. Freezed model → `dart run build_runner build`
2. Service (Dio API hívás)
3. Cubit + State
4. Page widget
5. Happy path teszt (mocktail)
6. Negatív ágak (spec alapján)
7. Offline viselkedés
8. Accessibility (Semantics, 48×48 tap)
9. Lokalizáció (`app_hu.arb`)

## Parancsok

```bash
dart run build_runner build --delete-conflicting-outputs  # Kód generálás
flutter gen-l10n                                          # Lokalizáció
flutter test                                               # Tesztek
flutter test --coverage                                    # Coverage
flutter analyze                                            # Lint
dart format lib/ test/ --line-length 120                   # Format
flutter run --dart-define=API_BASE_URL=http://localhost:3001  # Dev futtatás
cd fixtures && npx json-server --watch mock-data.json --port 3001  # Mock API
```

## Git workflow

```
main → develop → feature/{SCREEN_ID}-{description}
PR: 1 review, CI zöld, tesztek passz
```

## Projekt-specifikus tudnivalók

- **314/2012. Korm. rendelet** → díjak nem módosíthatók kliens oldalon
- **e-közmű WMS** lehet lassú → timeout + offline fallback
- **ÜK+/DÁP** állami infra → hétvégi karbantartás
- **AR** az egyetlen platform-specifikus rész (Platform Channel)
- **EOV** (`proj4dart`) → validáld a 3 referencia ponttal (< 1m eltérés)
- **flutter_map** ingyenes → nincs Google Maps API key költség

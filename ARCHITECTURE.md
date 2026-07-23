# nutriloktracker — Architecture

This document describes the architecture and design decisions for **nutriloktracker**,
a Flutter application built with **Clean Architecture** and **BLoC** state management.

---

## Overview

nutriloktracker follows Clean Architecture principles with a feature-based folder organization.
Concerns are separated into three layers — **domain**, **data**, and **presentation** — so
business logic stays independent of UI and infrastructure details.

---

## 📁 Project Structure

```
lib/
├── core/                        # Cross-cutting concerns
│   ├── constants/               # App colors, strings, dimensions, enums
│   ├── errors/                  # Exception & Failure types
│   ├── network/                 # API client, interceptors, connectivity
│   ├── cache/                   # Cache manager, keys, policy
│   ├── services/                # Navigation, storage, notifications …
│   ├── theme/                   # Material ThemeData (light/dark)
│   ├── utils/                   # Extensions, formatters, validators, helpers
│   ├── di/                      # Dependency injection setup
│   └── resources/               # Color, font, image, value managers
│
├── features/                    # Feature modules (auth, profile, settings, notifications, payment, maps)
│   └── <feature_name>/
│       ├── data/
│       │   ├── datasources/     # Remote & local data sources
│       │   ├── models/          # DTO / JSON models (extend entities)
│       │   └── repositories/    # Repository implementations
│       ├── domain/
│       │   ├── entities/        # Pure business objects
│       │   ├── repositories/    # Repository abstractions (interfaces)
│       │   └── usecases/        # Single-responsibility use-case classes
│       └── presentation/
│           ├── bloc/       # BLoC state management files
│           ├── pages/           # Screen widgets
│           └── widgets/         # Feature-scoped UI components
│
├── shared/                      # Shared across features
│   ├── widgets/
│   │   ├── buttons/
│   │   ├── cards/
│   │   ├── dialogs/
│   │   ├── inputs/
│   │   ├── layouts/
│   │   └── feedback/
│   └── mixins/                  # ValidationMixin, LoadingMixin …
│
├── routes/                      # Route names, page map, guards
├── config/                      # AppConfig, Environment
├── app.dart                     # Root MaterialApp / GetMaterialApp
└── main.dart                    # App entry point
    main_dev.dart
    main_staging.dart
    main_prod.dart
```

---

## 🔵 Layer Descriptions

### Core Layer (`lib/core/`)

Contains fundamental code used throughout the entire app:

| Sub-folder | Responsibility |
|---|---|
| `constants/` | App-wide colors, strings, dimensions, enums |
| `errors/` | `AppException` hierarchy + `Failure` sealed classes |
| `network/` | HTTP client (REST (Dio)), auth/logging interceptors, connectivity |
| `cache/` | Abstract cache manager, TTL policy, cache keys |
| `services/` | NavigationService, StorageService, and feature services |
| `theme/` | Light & dark `ThemeData` |
| `utils/` | Extensions (String, DateTime, List, BuildContext), formatters, validators |
| `di/` | Service-locator bootstrap (injection_container.dart) |
| `resources/` | Typed managers for colors, fonts, images, spacing values |

### Features Layer (`lib/features/`)

Each feature is **self-contained** and follows the Clean Architecture triangle:

```
Presentation  →  Domain  ←  Data
```

- **Domain** has zero Flutter/external-library imports — pure Dart.
- **Data** implements domain repository interfaces and talks to APIs/DBs.
- **Presentation** depends on domain (use cases) and renders UI via BLoC.

### Shared Layer (`lib/shared/`)

Generic UI building blocks and mixins reused across features.
No business logic lives here — only presentation helpers.

---

## ⚡ Technology Stack

| Category | Choice |
|---|---|
| Framework | Flutter 3.35.1 |
| Language | Dart (SDK >=3.3.0 <4.0.0) |
| State Management | BLoC |
| API / Backend | REST (Dio) |
| Local Storage | Hive |
| Dependency Injection | BLoC + Cubit via flutter_bloc + get_it / injectable |

---

## 🔄 Data Flow

```
User Interaction
      │
      ▼
  UI Widget  (`presentation/pages/`)
      │
      ▼
  BLoC  (`presentation/bloc/`)
      │
      ▼
  UseCase  (`domain/usecases/`)
      │
      ▼
  Repository Interface  (`domain/repositories/`)
      │
      ▼
  Repository Impl  (`data/repositories/`)  ←──►  Remote DataSource
                                                ←──►  Local DataSource
```

---

## 🧪 Testing

- **Unit tests**: `test/unit/` — mockito mocks, business logic
- **Widget tests**: `test/widget/` — UI component rendering
- **Integration tests**: `test/integration/` — full E2E flows

```bash
flutter test                        # run all tests
flutter test --coverage             # with coverage report
flutter test test/unit/             # unit tests only
flutter test test/widget/           # widget tests only
```

---

## ⚡ Performance Considerations

1. **Lazy singletons** — services registered as `registerLazySingleton` to avoid eager init
2. **Image caching** — `cached_network_image` for remote assets
3. **Const widgets** — `const` constructors used everywhere possible
4. **Dispose** — controllers properly disposed; no memory leaks

---

## ⚙️ CI / CD

GitHub Actions workflows are in `.github/workflows/`:

| Workflow | Trigger | Purpose |
|---|---|---|
| `ci.yml` | push / PR to master·develop | Analyze, test, build debug APK |
| `android-release.yml` | push tag `v*.*.*` | Build & upload signed release APK |
| `cd.yml` | push tag `v*.*.*` | GitHub Release with APK asset |

---

## 🔒 Security

- No secrets committed — `.env` is in `.gitignore`
- Sensitive data stored via `flutter_secure_storage` (AES / Keychain)
- Firebase keys loaded from environment; `google-services.json` excluded from VCS
- `android/key.properties` and `*.jks` excluded from VCS

---

## 🚧 Future Improvements

- Complete feature module separation where still partial
- Increase unit-test coverage to ≥ 80%
- Add golden / screenshot tests for critical widgets
- Integrate automated release via Fastlane or Codemagic

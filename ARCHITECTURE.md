# nutriloktracker — Architecture

This document describes the architecture and design decisions for **nutriloktracker**,
a Flutter-based nutrition tracking application.

## Current Status

The project is in the initial development phase. The architecture described below represents the planned structure, not the current implementation.

## Planned Architecture

The application is planned to follow Clean Architecture principles with a feature-based folder organization. Concerns will be separated into three layers — **domain**, **data**, and **presentation** — so business logic stays independent of UI and infrastructure details.

## Planned Project Structure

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
├── features/                    # Feature modules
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
│           ├── bloc/            # BLoC state management files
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
├── app.dart                     # Root MaterialApp
└── main.dart                    # App entry point
```

## Current Implementation

Currently, the project contains only the default Flutter template:

```
lib/
└── main.dart    # Basic Flutter counter app (template)
```

## Planned Technology Stack

| Category | Choice |
|---|---|
| Framework | Flutter |
| Language | Dart |
| State Management | TBD |
| Local Storage | TBD |
| Database | TBD |
| API / Backend | TBD |

## Planned Data Flow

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

## Future Improvements

- Implement Clean Architecture structure
- Choose and implement state management solution
- Set up local database for offline nutrition tracking
- Implement food database and meal logging features
- Add unit, widget, and integration tests
- Set up CI/CD pipeline

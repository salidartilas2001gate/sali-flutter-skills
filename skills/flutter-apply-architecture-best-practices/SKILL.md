---
name: flutter-apply-architecture-best-practices
description: Architects a Flutter application using the project's specific Layered approach (core, data, domain, ui). Use when structuring a new feature or refactoring.
---

# `flutter-apply-architecture-best-practices`

## Overview
This project strictly follows a **Layered Architecture** with a **Feature-First** approach inside the `ui` layer. You must structure code exactly according to this pattern.

## Directory Structure
```text
lib/
├── core/             # Base config, initialization, utilities (DependenciesScope, Router, Env).
├── data/             # Repositories, DTOs, API Clients.
├── domain/           # Business logic, entities, enums.
└── ui/               # Presentation layer (Feature-First).
    ├── core/         # Shared widgets, AppTheme.
    └── features/     # Feature modules (e.g., auth, home, lesson).
```

## Creating a new Feature
When requested to create a new feature (e.g., "Shop"), create the following:

1. **Domain Models**: `lib/domain/models/shop_item.dart`
2. **Data Repository**: `lib/data/repositories/shop_repository.dart`
3. **UI Views**: `lib/ui/features/shop/views/shop_view.dart`
4. **UI ViewModels**: `lib/ui/features/shop/view_models/shop_view_model.dart`

## State Management Rules
We use a hybrid approach:
1. **Global Dependencies** (Repositories) use pure `InheritedWidget` via `DependenciesScope`.
2. **Local Screen State** uses `ChangeNotifierProvider` and `ChangeNotifier`.

### Example of Wiring a Feature in the Router

```dart
GoRoute(
  path: '/shop',
  builder: (context, state) => ChangeNotifierProvider(
    create: (_) => ShopViewModel(
      shopRepository: DependenciesScope.of(context).shopRepository,
    ),
    child: const ShopView(),
  ),
)
```

## Adding Global Dependencies
If you created `ShopRepository`, you MUST:
1. Add it to `lib/core/initialization/models/dependencies.dart`.
2. Initialize it in `lib/core/initialization/logic/initialization_processor.dart`.

## Rules to Remember
- Never use `MultiProvider` for injecting repositories globally. Always use `DependenciesScope.of(context).repositoryName`.
- Never hardcode Colors or TextStyles. Always use `AppTheme` from `lib/ui/core/theme/app_theme.dart`.
- Run commands using `fvm flutter` and `fvm dart` exclusively.
- **Always extract UI components into separate Stateless/Stateful widgets.** Never create functions or methods that return a `Widget` (e.g. `Widget _buildHeader()`).

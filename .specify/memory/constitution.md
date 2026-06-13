<!--
Sync Impact Report:
- Version change: N/A -> 1.0.0
- List of modified principles: Initialized core principles based on AGENTS.md (Clean Architecture, Cubit State Management, GoRouter Routing, API & Error Handling, and Dependency Injection).
- Added sections: Core Principles, Development Constraints, Quality Gates, and Governance.
- Removed sections: N/A
- Templates requiring updates:
  - .specify/templates/plan-template.md: ✅ updated (aligned with architectural constraints)
  - .specify/templates/spec-template.md: ✅ updated (no conflict with principles)
  - .specify/templates/tasks-template.md: ✅ updated (aligned with Flutter codebase paths)
- Follow-up TODOs: None.
-->

# CV Review App Constitution

## Core Principles

### I. Clean Architecture & SOLID Principles
Every feature MUST strictly follow the Clean Architecture structure with three distinct layers: presentation, domain, and data. Dependencies MUST only flow inwards (UI -> Use Cases -> Repositories -> Data Sources). Use Cases MUST represent pure business logic without any Flutter framework imports. Code MUST adhere to SOLID design principles.

### II. Cubit State Management
State management MUST be handled using `flutter_bloc`'s Cubit classes only. UI widgets MUST be purely presentational, stateless or small, and never manage state via `setState()`. Widgets are forbidden from making direct API calls, executing business logic, or referencing repositories. All UI updates MUST react to state changes using `BlocBuilder` and `BlocListener`.

### III. GoRouter Navigation
All application routing MUST be defined and registered within the `core/routing/app_router.dart` file using `go_router`. Direct instantiation of `Navigator` or standard navigation actions (`Navigator.push()`, etc.) are strictly forbidden. Widgets MUST navigate using `context.push()` or `context.go()`.

### IV. Centralized Dependency Injection
Every class dependency MUST be registered within `core/di/injection.dart` using the `get_it` and `injectable` packages. Manual instantiation of dependencies (e.g., `Dio()`, repository implementations, or cubits) inside pages or widgets is strictly forbidden.

### V. Robust API, Models & Error Handling
All networking MUST use `Dio` configured in `core/network/api_service.dart`. Repositories MUST handle errors gracefully and return an `Either<Failure, T>` from the `dartz` package, never throwing exceptions. Models MUST use `json_serializable` and provide explicit mapping methods to convert between Data Models and Domain Entities.

## Development Constraints

- **Theme Consistency**: All styling, colors, and typography MUST come from the `AppTheme` token system. Custom styles or hardcoded colors inside widgets are forbidden.
- **Naming Conventions**: Files MUST use `snake_case.dart`, classes MUST use `PascalCase`, and variables/methods MUST use `camelCase`.
- **Testing Discipline**: Unit and state tests MUST be written for all Use Cases, Cubits, and Repositories following the Arrange-Act-Assert structure.

## Quality Gates

- **Function Size**: Functions and methods SHOULD be kept under 20 lines of code where possible.
- **Widget Size**: Widget files and classes MUST not exceed 200 lines of code. Large widgets MUST be extracted into smaller, reusable widgets.
- **Code Generation**: Commands running `build_runner` MUST be executed after model, dependency injection, or route changes to ensure compiled sources are up to date.

## Governance

This constitution serves as the source of truth for the codebase's architecture. Any deviations must be justified and documented in the Implementation Plan. Amendments to this constitution require a minor or major version bump, ratification dates update, and validation against the rest of the spec templates.

**Version**: 1.0.0 | **Ratified**: 2026-06-13 | **Last Amended**: 2026-06-13

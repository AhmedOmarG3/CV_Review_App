# AI Rules for CV Review App

## Project Overview
This project is a Flutter application that allows users to upload CVs, analyze them using AI services, generate ATS scores, identify weaknesses, and provide improvement suggestions.
The application must follow Clean Architecture, SOLID principles, and modern Flutter best practices.

---

# Tech Stack
### State Management
* flutter_bloc (Cubit only)
### Navigation
* go_router
### Networking
* dio
### Dependency Injection
* get_it
* injectable
### Local Storage
* shared_preferences
### Functional Programming
* dartz
### Code Generation
* build_runner
* json_serializable
* injectable_generator

---

# Architecture
Follow Clean Architecture with 3 layers:
```text
feature/
├── presentation/
│   ├── cubit/
│   ├── pages/
│   └── widgets/
├── domain/
│   ├── entities/
│   ├── repositories/
│   └── use_cases/
└── data/
    ├── models/
    ├── repositories/
    └── data_sources/
```

---

# Presentation Layer Rules
### Must
* Use Cubit only
* Widgets are UI only
* Keep widgets small
* Extract reusable widgets
* Use BlocBuilder and BlocListener
### Forbidden
* API calls in widgets
* Business logic in widgets
* Repository calls from UI
* setState()

---

# Domain Layer Rules
### Must
* Pure business logic
* No Flutter imports
* Use Cases contain application logic
* Depend only on abstractions
### Forbidden
* Dio
* SharedPreferences
* Flutter packages

---

# Data Layer Rules
### Must
* API calls inside RemoteDataSource
* Local storage inside LocalDataSource
* Repository implementation converts Models to Entities
### Forbidden
* UI logic
* Widget imports

---

# State Management Rules
Always create:
```text
cubit/
├── feature_cubit.dart
└── feature_state.dart
```
State examples:
```dart
Initial
Loading
Success
Failure
```
Never use:
```dart
setState()
```

---

# Routing Rules
Use GoRouter only.
All routes must be registered inside:
```text
core/routing/app_router.dart
```
Use:
```dart
context.push()
context.go()
```
Never use:
```dart
Navigator.push()
Navigator.popUntil()
```

---

# Theme Rules
All styling must come from AppTheme.
Use:
```dart
Theme.of(context)
ColorScheme
TextTheme
```
Never:
```dart
Colors.blue
TextStyle(...)
```
inside widgets unless using theme tokens.

---

# Dependency Injection Rules
Register every dependency in:
```text
core/di/injection.dart
```
Never instantiate manually:
```dart
Dio()
RepositoryImpl()
Cubit()
```
inside pages or widgets.

---

# API Rules
Use Dio only.
Structure:
```text
core/network/api_service.dart
```
Requirements:
* Centralized endpoints
* Interceptors
* Error mapping
* Request timeout

---

# Error Handling Rules
Repositories must return:
```dart
Either<Failure, T>
```
Failure types:
```dart
ServerFailure
NetworkFailure
CacheFailure
UnauthorizedFailure
```
Never throw exceptions from repositories.

---

# Model Rules
Use json_serializable.
Example:
```dart
@JsonSerializable()
class CvReviewModel
```
Model <-> Entity conversion required.

---

# Naming Conventions
Files:
```text
snake_case.dart
```
Classes:
```text
PascalCase
```
Variables:
```text
camelCase
```
Examples:
```dart
CvReviewCubit
UploadCvUseCase
CvRepositoryImpl
```

---

# Code Quality Rules
### Always
* Follow SOLID
* Follow Clean Code
* Use const constructors
* Write reusable widgets
* Write null-safe code
* Use Equatable
* Add documentation for public APIs
* Keep functions under 20 lines when possible
### Never
* dynamic
* print()
* duplicate code
* large widgets (>200 lines)
* God classes

---

# Testing Rules
Write tests for:
* Use Cases
* Cubits
* Repositories
Follow:
```text
Arrange
Act
Assert
```

---

# Do
* Use Cubit
* Use GoRouter
* Use Dio
* Use GetIt
* Use Clean Architecture
* Use SOLID
* Use Equatable
* Use Feature-based Structure
* Use Repository Pattern
* Use Failure Pattern

---

# Don't
* Don't use setState
* Don't use Provider
* Don't use Riverpod
* Don't use Navigator directly
* Don't hardcode colors
* Don't hardcode strings
* Don't create dependencies manually
* Don't add packages without approval
* Don't put business logic inside UI

---

# Output Requirements
When generating code:
1. Show file path before code.
2. Follow existing architecture.
3. Generate production-ready code.
4. Respect SOLID principles.
5. Respect Clean Architecture.
6. Avoid placeholders when implementation can be provided.
7. Keep code maintainable and scalable.
8. Explain architectural decisions briefly.

<!-- SPECKIT START -->
For additional context about technologies to be used, project structure,
shell commands, and other important information, read the current plan
<!-- SPECKIT END -->

# Architecture Reference

## Table of Contents
1. [Dependency Rule Details](#dependency-rule)
2. [SOLID Principles](#solid-principles)
3. [Hybrid Repository Architecture](#hybrid-repository-architecture)
4. [OpenAPI Setup](#openapi-setup)
5. [DependencyContainer Pattern](#dependencycontainer-pattern)
6. [Swift Concurrency Guidelines](#swift-concurrency)
7. [Data Flow](#data-flow)
8. [SwiftUI API Availability](#swiftui-api-availability)

---

## Dependency Rule

Source code dependencies MUST only point inward:

- **Entities** MUST NOT import Domain, Data, or Presentation code
- **Domain (Use Cases)** MUST NOT import Data or Presentation code
- **Data** MUST NOT import Presentation code
- **Presentation** MAY import all inner layers through protocols

This ensures core business logic remains independent of frameworks, UI, and external services.

## SOLID Principles

- **Single Responsibility**: Each Use Case handles one use case. Each ViewModel handles one screen.
- **Open-Closed**: Extend behavior through new conformances, not modification.
- **Liskov Substitution**: Any protocol conformance must be substitutable.
- **Interface Segregation**: Protocols must be small and focused. Split large protocols into role-specific ones.
- **Dependency Inversion**: High-level modules depend on abstractions (protocols), not low-level modules.

## Hybrid Repository Architecture

```
+-------------------------------------------------------------+
|                    Presentation Layer                        |
|                      (ViewModels)                            |
+-------------------------------------------------------------+
|                    Domain Layer                              |
|                     (Use Cases)                              |
+-------------------------------------------------------------+
|              Repository Protocol Layer                       |
|    (NoteRepositoryProtocol, SettingsRepositoryProtocol)     |
+----------------------+--------------------------------------+
|  OpenAPI Repositories|    Direct CoreData Repositories      |
|  (sync-capable)      |    (local-only)                      |
|  - Notes             |    - Settings                        |
|  - Folders           |    - Cache                           |
|                      |    - Drafts                          |
+----------------------+--------------------------------------+
|   OpenAPI Client     |         CoreDataStack                |
+----------------------+--------------------------------------+
| Remote | Local       |                                      |
|Transport|Transport   |         CoreData                     |
+----------------------+--------------------------------------+
```

### When to Use Each

| Use OpenAPI Repository | Use Direct CoreData Repository |
|------------------------|--------------------------------|
| Data may sync to server | Data is local-only |
| Needs online/offline support | No remote equivalent |
| Part of the API contract | App-specific settings |
| Examples: Notes, Folders, Users | Examples: Settings, Cache, Drafts |

### Key Concepts

1. **OpenAPI for sync-capable data** — uses Swift OpenAPI Generator for type-safe client code
2. **Direct CoreData for local-only** — simpler, no OpenAPI overhead
3. **Transport is selected automatically** — based on whether a remote server is configured
4. **Local transport is NOT a mock** — it's a real implementation using CoreData
5. **Seamless online/offline** — OpenAPI data works regardless of transport

## OpenAPI Setup

### Required Dependencies
- `apple/swift-openapi-generator` — generates Swift client/server code
- `apple/swift-openapi-runtime` — runtime library
- `apple/swift-openapi-urlsession` — remote transport

### Project Structure for OpenAPI
```
[AppName]/
├── openapi.yaml                    # API specification (source of truth)
├── openapi-generator-config.yaml   # Generator configuration
├── Data/
│   ├── API/
│   │   ├── Generated/              # Generated OpenAPI code
│   │   │   ├── Types.swift
│   │   │   └── Client.swift
│   │   ├── LocalCoreDataTransport.swift
│   │   ├── AuthenticatedTransport.swift
│   │   ├── APIConfiguration.swift
│   │   └── DomainMapping.swift
│   ├── Repositories/
│   │   ├── OpenAPINoteRepository.swift
│   │   ├── OpenAPIFolderRepository.swift
│   │   └── SettingsRepository.swift
│   └── Persistence/
│       └── CoreDataStack.swift
├── DI/
│   └── DependencyContainer.swift
```

### Regenerating OpenAPI Code
```bash
swift run swift-openapi-generator generate \
  --config [AppName]/openapi-generator-config.yaml \
  --output-directory [AppName]/Data/API/Generated \
  [AppName]/openapi.yaml
```

## DependencyContainer Pattern

The DependencyContainer uses a builder pattern for test injection while keeping the same class for production and tests:

```swift
// Production
let container = DependencyContainer.create()

// Tests — same class, different dependencies
let container = DependencyContainer.create()
    .withCoreDataStack(InMemoryCoreDataStack())
    .withAPIConfiguration(.local)
```

The container MUST be `@MainActor`. It automatically selects transport (local vs remote) based on configuration.

## Swift Concurrency

| Type | @MainActor? | async throws? |
|------|-------------|---------------|
| ViewModels | YES | Methods use `Task { }` |
| DependencyContainer | YES | N/A |
| Use Cases | NO | YES |
| Repositories | NO | YES |

Never block the main thread with synchronous data access.

## Data Flow

1. **User Action** → View calls ViewModel method
2. **ViewModel** → Invokes Use Case with request (via `Task { }`)
3. **Use Case** → Calls Repository protocol method
4. **Repository** → Fetches/persists data, maps to Entity
5. **Response** → Flows back: Repository → Use Case → ViewModel → View update

## SwiftUI API Availability

| API | iOS | macOS |
|-----|-----|-------|
| `NavigationStack` | 16.0 | 13.0 |
| `navigationDestination(for:)` | 16.0 | 13.0 |
| `navigationDestination(item:)` | 17.0 | 14.0 |
| `@Observable` | 17.0 | 14.0 |
| `TextEditor` | 14.0 | 11.0 |
| `.searchable` | 15.0 | 12.0 |
| `Inspector` | 17.0 | 14.0 |
| `ContentUnavailableView` | 17.0 | 14.0 |

# Architecture

## Purpose

This section defines the high-level structure of the Travel Planning System and establishes clear separation of responsibilities across layers. The architecture is designed to:

- Keep the UI thin and replaceable (console in v1, other UIs later)
- Centralize use case orchestration in application services
- Keep the domain model independent of UI and persistence concerns
- Abstract persistence behind repository interfaces to support testability and future storage changes

This architecture provides a maintainable foundation that aligns with the domain model and the activity diagrams for each use case.

## Assumptions

This architecture is based on the following assumptions:

1. **Single-user application (v1):**
The system is initially designed for a single user and does not include collaboration or concurrent edits.

2. **Console UI first:**
Version 1 will use a console UI to capture inputs and display outputs. The UI layer is intentionally isolated to allow future replacement (GUI or web UI) without impacting business logic.

3. **Layered architecture with controlled dependencies:**
Dependencies flow from higher-level layers to lower-level layers (UI → Services → Domain → Infrastructure). The domain model does not depend on UI or persistence implementations.

4. **Repository pattern for persistence:**
Data access is performed through repository interfaces (e.g., ITripRepository, IStayRepository, IPlaceRepository). Concrete repository implementations are provided by the infrastructure layer.

5. **File storage in v1:**
Version 1 persistence will be file-backed (e.g., JSON or similar serialized storage). This supports persistence reliability requirements without introducing database complexity.

## Diagram(s)

<img width="814" height="926" alt="cs690_ava_arch" src="https://github.com/user-attachments/assets/9884adae-03c6-4e03-b81b-b65022c5f39b" />


## Notes / Design Decisions

1. **UI Layer is replaceable:**
The UI layer is responsible only for user interaction (collecting input, displaying output) and delegates all business operations to the application/service layer. This keeps UI concerns separate and allows future UI implementations without redesigning core logic.

2. **Application Services orchestrate use cases:**
Application services (TripService, StayService, PlaceService, BookmarkService, TravelOptionService, BudgetService) implement the workflows modeled in the activity diagrams. They handle:
* Context validation (e.g., active trip exists)
* Input validation (e.g., URL format, dates)
* Business rule enforcement (e.g., selection behavior, budget checks)
* Coordination between domain objects and repositories

3. **Domain Model is persistence-agnostic:**
The domain layer contains entities, enumerations, and core domain rules (Trip, Stay, Place, TravelOption, etc.). It is designed to remain independent of storage and UI technologies, enabling reuse and easier testing.

4. **Repository interfaces enforce dependency inversion:**
Repository interfaces are defined above the infrastructure layer, ensuring the application and domain logic depend on abstractions rather than concrete persistence details. This improves:
* Testability (mock/in-memory repositories)
* Maintainability (swap storage mechanism later)
* Separation of concerns

5. **Infrastructure layer provides file-backed persistence (v1):**
The infrastructure layer provides concrete repository implementations that persist data to local files. File-backed storage is used in v1 because it is simple, supports persistence across runs, and keeps the project focused on core planning behavior rather than database setup.

6. **Extensibility for future enhancements:**
This architecture supports future enhancements without major structural changes, including:
* Replacing the console UI with a GUI or web UI
* Migrating persistence from file storage to a database
* Adding additional travel option types (e.g., trains) through the TravelOption abstraction
* Adding integrations (external APIs) in the infrastructure layer while preserving domain boundaries
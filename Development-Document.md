# Development Document

## Overview

TravelPlanner is a **console-based .NET application** designed to manage travel planning workflows including:

- Trips and stays
- Expenses
- Bookmarks
- Flight options
- Lodging options

The system is implemented using a layered architecture:

- **Core (domain + services)**
- **CLI (presentation + interaction)**

---

## Architecture

### High-Level Structure

```text
TravelPlanner
│
├─ TravelPlanner.Core
│   ├─ Models
│   ├─ Services
│   ├─ Persistence
│
├─ TravelPlanner.Cli
│   ├─ Commands
│   ├─ Parsers
│   ├─ Flows
│   ├─ ConsoleApplication
│   ├─ ConsolePrompts
│   ├─ MenuRenderer
│
└─ TravelPlanner.Core.Tests
```

---

## Core Layer

The `Core` project contains:

### Domain Models

- `Trip`
- `Stay`
- `Expense`
- `Bookmark`
- `FlightOption`
- `LodgingOption`
- `TravelOption` (abstract base class)

#### Key design principles

- Aggregates own their data:
  - `Trip` owns `Stay`
  - `Stay` owns Expenses, Bookmarks, FlightOptions, and LodgingOptions
- Mutations are encapsulated in domain methods
- Validation is enforced at the model level

---

### TravelOption Abstraction

`TravelOption` provides shared behavior:

- `Url`
- `Price`
- `CreatedAt`
- `LastCheckedAt`
- `IsSelected`

Subclasses:

- `FlightOption`
- `LodgingOption`

---

### Services Layer

`TripService` acts as the **application layer**:

- Orchestrates domain operations
- Enforces application-level rules
- Handles persistence updates

Examples:

- Add, update, and delete stays
- Manage expenses, bookmarks, and travel options
- Produce DTO summaries for the CLI

---

### DTOs (Summaries)

DTOs are used to decouple the CLI from domain objects:

- `TripSummary`
- `StaySummary`
- `ExpenseSummary`
- `BookmarkSummary`
- `FlightOptionSummary`
- `LodgingOptionSummary`

These:

- Flatten domain data
- Provide computed values such as totals and display strings

---

### Persistence

Persistence is file-based:

```text
data/trips.json
```

Key components:

- Snapshot records (`TripSnapshot`, `StaySnapshot`, etc.)
- `SnapshotMapper`
- `FileTripRepository`

Features:

- JSON serialization
- Hydration methods for domain reconstruction
- Atomic writes for safer file updates

---

## CLI Layer

The CLI is responsible for:

- Rendering menus
- Parsing user input
- Routing commands
- Collecting user input

---

### ConsoleApplication

`ConsoleApplication` manages:

- Application state:
  - current mode
  - active stay
  - active expense, bookmark, flight option, or lodging option
- Main event loop
- Navigation between menus

---

### Menu Flow Pattern

Each menu is handled by a dedicated flow class:

- `MainMenuFlow`
- `TripMenuFlow`
- `StayMenuFlow`
- `ExpenseMenuFlow`
- `ExpenseDetailMenuFlow`
- `BookmarkMenuFlow`
- `BookmarkDetailMenuFlow`
- `FlightOptionMenuFlow`
- `FlightOptionDetailMenuFlow`
- `LodgingOptionMenuFlow`
- `LodgingOptionDetailMenuFlow`

Each flow:

- Renders its menu
- Parses input
- Returns the next `AppMode`

---

### Command + Parser Pattern

Each menu uses:

- a `Command` enum (for example, `StayMenuCommand`)
- a `Parser` class (for example, `StayMenuParser`)

This provides:

- separation of concerns
- testable input handling
- consistent command mapping

---

### Menu Rendering

`MenuRenderer` centralizes all output:

- headers
- menus
- list views
- detail views

This avoids duplication and helps keep the UI formatting consistent.

---

### ConsolePrompts

`ConsolePrompts` contains reusable input logic for:

- creating trips
- adding stays
- adding expenses
- adding flight options
- adding lodging options
- updating prices, dates, and notes

It also includes helper methods such as:

- `RequireActiveStay`
- `RequireActiveExpense`
- `RequireActiveBookmark`
- `RequireActiveFlightOption`
- `RequireActiveLodgingOption`

---

## Cost Calculation

The system distinguishes between:

- **Expenses** → actual spend
- **Selected travel options** → planned costs

### Stay level

```text
TotalPlannedCost =
    ExpenseTotal
  + SelectedFlightCost
  + SelectedLodgingCost
```

### Trip level

```text
TotalPlannedCost = sum of stay totals
RemainingBudget = TotalBudget - TotalPlannedCost
```

---

## State Management

The CLI maintains “active” selections such as:

- `activeStay`
- `activeExpense`
- `activeBookmark`
- `activeFlightOption`
- `activeLodgingOption`

Rules:

- Active objects are required for detail menus
- State is cleared when navigating upward
- Parent summaries are refreshed after mutations

---

## Testing

Testing is implemented using xUnit.

### Test coverage includes

#### Domain tests
- validation rules
- invariants
- cost calculations

#### Service tests
- CRUD operations
- error handling
- summary generation

#### Persistence tests
- save/load behavior
- data integrity across reloads

---

## Development Workflow

### Build

```bash
dotnet build
```

### Run

```bash
dotnet run --project TravelPlanner.Cli
```

### Test

```bash
dotnet test
```

---

## Release Process

1. Build:

```bash
dotnet publish TravelPlanner.Cli -c Release -r win-x64 --self-contained true -o publish
```

2. Package:

```powershell
Compress-Archive -Path .\publish\* -DestinationPath .\TravelPlanner.Cli-v1.0.0-win-x64.zip
```

3. Create Git tag:

```bash
git tag v1.0.0
git push origin v1.0.0
```

4. Upload the packaged artifact to GitHub Releases

---

## Design Decisions

- Console app instead of GUI for simplicity and focus on architecture
- Domain-first design to enforce correctness
- Snapshot-based persistence for transparency and portability
- Menu flow abstraction to prevent `Program.cs` from becoming too large
- DTOs to isolate presentation from domain logic

---

## Future Enhancements

- Airline and alliance support for flights
- Improved routing between stays
- Reporting/export functionality
- UI improvements
- Potential API layer

---

## Summary

The system follows a clean separation of:

- domain logic
- application services
- CLI interaction

It is designed to be:

- extensible
- testable
- maintainable

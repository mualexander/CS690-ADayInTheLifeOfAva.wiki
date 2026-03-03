# Domain Model (Class Diagram)

## Purpose

The purpose of this domain model is to define the core business entities and their relationships for the Travel Planning System. The model captures:
* Structural relationships between trips, stays, places, and planning artifacts
* Ownership and lifecycle semantics using composition
* Shared abstractions using inheritance
* Domain-driven types and enumerations

This class diagram serves as the foundational design artifact for implementing the system in C#, and ensures traceability to the functional requirements defined in earlier phases.

## Assumptions

This model is based on the following assumptions about system scope and behavior:

1. **Single-user system (v1):**
  The system does not currently support multi-user collaboration or shared trips.

2. **Trips are the root aggregate:**
  All other entities exist within the context of a Trip and do not exist independently.

3. **Stays represent destinations within a trip:**
  Each Stay belongs to exactly one trip.
  Each Stay has a start date and end date and is associated with exactly one Place.

4. **Travel options are candidate selections:**
  Flights and lodging options represent possible choices and are not confirmed bookings.

5. **Flight options represent point-to-point travel:**
  A flight is modeled with explicit FromAirportCode and ToAirportCode values rather than full itinerary modeling.

6. **Cost assumptions are per-stay:**
  Daily food, activity, and transit costs are estimated per stay and multiplied by the derived number of stay days (calculated from StartDate and EndDate).

7. **Budget settings are optional:**
  A trip may or may not have a defined total budget.

8. **Enumerations represent domain meaning:**
  PriorityLevel and RatingLevel reflect business concepts rather than storage-specific types.

9. **Place represents a unique real-world location independent of any specific trip:**
  A Trip may visit the same Place multiple times through different Stays (e.g., traveling from London to Lisbon and later returning to London before flying home).

## Diagram(s)

<img width="829" height="695" alt="cs690-ava-dm" src="https://github.com/user-attachments/assets/5c81a8ce-ae2a-4a00-8df4-ee878ea7183b" />


Original diagram created in Visual Paradigm Online

## Notes / Design Decisions

Flight modeling was simplified to be associated with the stay that is the destination. This keeps the system within scope though a more robust implementation would have a model that represents separate flight legs, layovers, etc.

Composition is used to represent lifecycle ownership. For example, a Stay cannot exist without a Trip, and TravelOptions cannot exist independently of a Stay.

CostAssumption and BudgetSetting together provide the necessary inputs to support projected budget calculation and constraint enforcement.

Cost assumptions apply per Stay day; a day trip (Days=1) will include food/activities/transit without requiring lodging.

TravelOption is modeled as an abstract class to reduce duplication and enforce consistent behavior across FlightOption and LodgingOption.

Tagging was implemented through an association class to allow for a many-to-many relationship.

Three domain specific types were implemented for: PriorityLevel, RatingLevel, and AirportCode.

Monetary values use the decimal type to preserve precision in financial calculations.

Stay days and lodging nights are treated as derived values computed from date ranges rather than stored attributes, reducing redundancy and preventing data inconsistency.

The introduction of Place and Stay refines the earlier Location model to support repeated visits to the same location within a single trip and more accurate duration-based budgeting.

Bookmarks are associated with a specific Stay. Cross-stay aggregation (e.g., suggesting bookmarks for the same Place across trips) can be implemented via queries over stays that reference the same Place.

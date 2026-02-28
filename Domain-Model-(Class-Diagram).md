# Domain Model (Class Diagram)

## Purpose

The purpose of this domain model is to define the core business entities and their relationships for the Travel Planning System. The model captures:
* Structural relationships between trips, locations, and planning artifacts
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

3. **Locations represent destinations within a trip:**
  Each location belongs to exactly one trip.

4. **Travel options are candidate selections:**
  Flights and lodging options represent possible choices and are not confirmed bookings.

5. **Flight options represent point-to-point travel:**
  A flight is modeled with explicit FromAirportCode and ToAirportCode values rather than full itinerary modeling.

6. **Cost assumptions are per-location:**
  Daily food, activity, and transit costs are estimated per location and multiplied by a defined number of days.

7. **Budget settings are optional:**
  A trip may or may not have a defined total budget.

8. **Enumerations represent domain meaning:**
  PriorityLevel and RatingLevel reflect business concepts rather than storage-specific types.

## Diagram(s)

<img width="823" height="620" alt="cs690-ava-domain_model" src="https://github.com/user-attachments/assets/6a32fdf2-196c-4b3b-99f0-dd12b5d66ded" />

Original diagram created in Visual Paradigm Online

## Notes / Design Decisions

Flight modeling was simplified to be associated with the location that is the destination. This keeps the system within scope though a more robust implementation would have a model that represents separate flight legs, layovers, etc.

Composition relationships are used to represent lifecycle ownership. For example, Locations cannot exist without a Trip, and TravelOptions cannot exist without a Location.

CostAssumption and BudgetSetting together provide the necessary inputs to support projected budget calculation and constraint enforcement.

TravelOption is modeled as an abstract class to reduce duplication and enforce consistent behavior across FlightOption and LodgingOption.

Tagging was implemented through an association class to allow for a many-to-many relationship.

Three domain specific types were implemented for: PriorityLevel, RatingLevel, and AirportCode.

Monetary values use the decimal type to preserve precision in financial calculations.


# CS690-ADayInTheLifeOfAva Travel Planning System

## Overview
This project implements a travel planning application that helps users organize destinations, research materials, travel options, and manage trip budgets.

The system is based on the “A Day in the Life of Ava” planning scenario and is designed using structured functional and nonfunctional requirements.

---

## System Scope

The application supports:

- Managing trips and locations
- Organizing research links by location
- Tracking flight and lodging options
- Computing budget summaries
- Enforcing overall budget constraints

Out of scope (v1):
- Direct booking integrations
- Real-time airline/hotel APIs
- Multi-user collaboration

---

# Use Cases and Associated Issues

## UC1 – Manage Trips

Users can create and manage trips as containers for locations and travel options.

**Priority:** MVP (Must)

**Reasoning:** A trip container is foundational. No other use case functions without it.

### Functional Requirements
- [#1](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/1) FR0 – Create and manage trips (Priority: Must)
- [#22](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/22) FR12 - Manage trip settings (Priority: Should)

### Related GitHub Issues
- [#9](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/9) INF0 – Establish domain/service architecture

---

## UC2 – Manage Locations

Users can create, edit, reorder, and remove locations within a trip.

**Priority:** MVP (Must)

**Reasoning:** Organizing destinations is central to the planning workflow described in the scenario.


### Functional Requirements
- [#2](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/2) FR1 – Location CRUD (Priority: Must)
- [#17](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/17) FR7 - Prioritize and order locations (Priority: Should)

---

## UC3 – Save Research Links by Location

Users can save travel guides, blogs, and other URLs and associate them with a specific location.

**Priority:** MVP (Must)

**Reasoning:** Ava's frustration explicitly includes scattered research, which this addresses.


### Functional Requirements
- [#3](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/3) FR2 – Bookmark CRUD (Priority: Must)
- [#18](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/18) FR8 - Categorize and search bookmarks (Priority: Should)

---

## UC4 – Track Flight Options

Users can store and compare flight options for each location.

**Priority:** MVP (Must)

**Reasoning:** Capturing and comparing travel options is core to decision making.

### Functional Requirements
- [#4](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/4) FR3 – FlightOption CRUD (Priority: Must)
- [#19](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/19) FR9 - Track last-checked metadata (Priority: Should)

---

## UC5 – Track Lodging Options

Users can store and compare lodging options for each location.

**Priority:** MVP (Must)

**Reasoning:** Lodging is a primary trip cost and planning component.

### Functional Requirements
- [#5](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/5) FR4 – LodgingOption CRUD (Priority: Must)
- [#20](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/20) FR10 - Store lodging attributes useful for decision-making (Priority: Should) 

---

## UC6 – Budget Reporting

Users can view total projected trip cost and per-location breakdown.

**Priority:** MVP (Must)

**Reasoning:** Budget visibility directly addresses the scenario's end-of-day frustration.

### Functional Requirements
- [#7](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/7) FR5a – Cost assumptions (Priority: Must)
- [#6](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/6) FR5 – Budget summary (Priority: Must)
- [#21](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/21) FR11 - Export budget summary (Priority: Could)

---

## UC7 – Budget Constraints

Users can define a total trip budget and receive warnings when projected costs exceed it.

**Priority:** Should

**Reasoning:** Budget enforcement enhances decision support but is not strictly required to organize and calculate costs.


### Functional Requirements
- [#8](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/8) FR6 – Budget constraints (Priority: Should)
- [#23](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/23) FR13 – Show remaining budget and what-if impact of selections (Priority: Should)

---

# Nonfunctional Requirements

## Reliability
- [#10](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/10) NFR1 – Persistence reliability (Priority: Must)
- [#14](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/14) NFR5 – Data integrity (Priority: Must)

## Performance
- [#11](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/11) NFR2 – Budget calculation performance (Priority: Could)

## Maintainability
- [#12](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/12) NFR3 – Layered architecture enforcement (Priority: Should)
- [#16](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/16) NFR7 – Extensibility of cost categories (Priority: Could)

## Testability
- [#13](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/13) NFR4 – Unit-testable services (Priority: Should)

See corresponding GitHub issues for detailed acceptance criteria.

---

# Scenario

## A Day in the Life of Ava 

### Morning

Ava sits at her kitchen table with her laptop open to a travel website. She wants to plan a trip to Italy but feels overwhelmed by the number of cities she wants to visit. “How do I decide where to go first?” she wonders, scribbling a rough list of locations.


### Late Morning

Ava’s best friend calls and suggests meeting to discuss the trip. “Let’s decide on activities for each city,” they say. Ava agrees but realizes shehasn’torganized her ideas. “I need a better way to map this out,” she mutters.


### Lunch

Over lunch, Ava browses through her bookmarked travel guides and blogs.She’sexcited about trying local foods and visiting historical sites but feels scattered. “I should organize theseideasso I don’t miss anything,” she thinks.


### Afternoon

Later in the day, Ava looks up flight options and hotel deals. She quickly loses track of the prices and availabilityshe’schecked. “If I don’t save this information somewhere, I’ll have to look it all up again,” she sighs.


### Evening

At the end of the day, Ava reflects on how much she loves planning trips but feels frustrated by the lack of a clear system. “If I had a tool to organize my itinerary, track bookings, and manage my budget, this trip would be so much easier to plan,” she resolves.



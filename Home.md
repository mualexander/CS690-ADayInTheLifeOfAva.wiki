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

### Functional Requirements
- FR0 – Create and manage trips (Trip CRUD)
- FR12 - Manage trip settings

### Related GitHub Issues
- [#1](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/1) FR0 – Create and manage trips
- [#22](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/22) FR12 - Manage trip settings 
- [#9](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/9) INF0 – Establish domain/service architecture

---

## UC2 – Manage Locations

Users can create, edit, reorder, and remove locations within a trip.

### Functional Requirements
- FR1 – Create and manage locations (Location CRUD)
- FR7 - Prioritize and order locations

### Related GitHub Issues
- [#2](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/2) FR1 – Location CRUD
- [#17](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/17) FR7 - Prioritize and order locations

---

## UC3 – Save Research Links by Location

Users can save travel guides, blogs, and other URLs and associate them with a specific location.

### Functional Requirements
- FR2 – Bookmark CRUD by location
- FR8 - Categorize and search bookmarks

### Related GitHub Issues
- [#3](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/3) FR2 – Bookmark CRUD
- [#18](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/18) FR8 - Categorize and search bookmarks

---

## UC4 – Track Flight Options

Users can store and compare flight options for each location.

### Functional Requirements
- FR3 – FlightOption CRUD + selection
- FR9 - Track last-checked metadata

### Related GitHub Issues
- [#4](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/4) FR3 – FlightOption CRUD
- [#19](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/19) FR9 - Track last-checked metadata

---

## UC5 – Track Lodging Options

Users can store and compare lodging options for each location.

### Functional Requirements
- FR4 – LodgingOption CRUD + selection
- FR10 - Store lodging attributes useful for decision-making

### Related GitHub Issues
- [#5](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/5) FR4 – LodgingOption CRUD
- [#20](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/20) FR10 - Store lodging attributes useful for decision-making
---

## UC6 – Budget Reporting

Users can view total projected trip cost and per-location breakdown.

### Functional Requirements
- FR5a – Cost assumptions per location
- FR5 – Budget summary calculation
- FR11 - Export budget summary

### Related GitHub Issues
- [#7](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/7) FR5a – Cost assumptions
- [#6](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/6) FR5 – Budget summary
- [#21](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/21) FR11 - Export budget summary

---

## UC7 – Budget Constraints

Users can define a total trip budget and receive warnings when projected costs exceed it.

### Functional Requirements
- FR6 – Budget constraint enforcement
- FR13 – Show remaining budget and what-if impact of selections 

### Related GitHub Issues
- [#8](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/8) FR6 – Budget constraints
- [#23](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/issues/23) FR13 – Show remaining budget and what-if impact of selections 

---

# Nonfunctional Requirements

## Reliability
- NFR1 – Persistence reliability
- NFR5 – Data integrity

## Performance
- NFR2 – Budget calculation performance

## Maintainability
- NFR3 – Layered architecture enforcement
- NFR7 – Extensibility of cost categories

## Testability
- NFR4 – Unit-testable services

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



# Activity Diagrams (Use Cases)

## Purpose

The purpose of the activity diagrams is to model the dynamic behavior of the Travel Planning System for each defined use case. While the domain model captures structural relationships between entities, the activity diagrams illustrate:
* The sequence of user and system actions
* Validation and decision logic
* Alternate flows and error handling
* Lifecycle transitions of key entities

Each activity diagram represents a single use case and demonstrates how user interactions are translated into system behavior within the context of an active Trip and, where applicable, a specific Stay.

## Assumptions

The activity diagrams are based on the following assumptions:
1. **Single active trip context:**
The system operates within a single active trip. Most workflows assume an active trip must exist before operations can proceed.

2. **User-driven interactions:**
All workflows begin with an explicit user action (e.g., selecting a trip, entering data, submitting a form).

3. **Synchronous validation:**
Validation steps (e.g., checking required fields, validating URLs or dates) occur immediately upon submission of user input.

4. **Error conditions terminate or loop:**
* Validation errors loop back to the relevant input step.
* Context errors (e.g., no active trip) terminate the activity.

5. **Selection semantics:**
Travel options and lodging options can be marked as selected. Newly created options are marked selected by default.

6. **Single-user execution model:**
Concurrency and race conditions are not modeled in these diagrams.

7. **Stay-centric operations:**
Most detailed planning actions (bookmarks, travel options, cost assumptions) occur within the context of a selected Stay.

## Diagram(s)

### UC1 - Manage Trips

<img width="807" height="788" alt="CS690 Ava UC1" src="https://github.com/user-attachments/assets/8fb3edce-93f9-4fe0-bfd2-738d654a3d32" />

### UC2 – Manage Stays

<img width="692" height="652" alt="CS690 Ava UC2" src="https://github.com/user-attachments/assets/47324637-e292-4f8e-900d-f19ca6541208" />


### UC3 – Save Research Links by Stay

<img width="692" height="834" alt="CS690 Ava UC3" src="https://github.com/user-attachments/assets/0f3c17d8-a29c-4d80-b049-de46ae5d8116" />

### UC4 – Track Flight Options

<img width="859" height="718" alt="CS690 Ava UC4 (1)" src="https://github.com/user-attachments/assets/97ca9872-1452-4165-af8b-75a0877499b4" />

### UC5 – Track Lodging Options

<img width="859" height="718" alt="CS690 Ava UC5 (2)" src="https://github.com/user-attachments/assets/5915c6eb-08b3-43e0-8e79-07ca7f6a75c0" />


### UC6 – Budget Reporting

<img width="698" height="951" alt="ava-uc6" src="https://github.com/user-attachments/assets/27a62f9a-8441-41c6-95cb-dd642fed5484" />

### UC7 – Budget Constraints

<img width="809" height="788" alt="CS690 Ava UC7" src="https://github.com/user-attachments/assets/a16f7068-398a-492d-a10a-b1613dd8041e" />


## Notes / Design Decisions

#### Consistent Flow Structure

All activity diagrams follow a consistent structure:
1. User initiates action
2. System validates context (active trip and/or stay)
3. System validates input
4. System performs state change
5. System displays updated state

This consistency improves readability and traceability across use cases.

#### Error Handling Strategy

Two types of error handling are modeled:
* **Recoverable validation errors:** These loop back to the relevant input step.

* **Context errors:** These terminate the activity (e.g., no active trip).

This distinction reflects realistic system behavior.

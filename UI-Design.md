# UI Design

## Purpose

This section illustrates how users interact with the Travel Planning System to accomplish the defined use cases. The UI design complements the activity diagrams by demonstrating:

* How user actions trigger system workflows
* How information is displayed and updated
* How validation and feedback are presented

Version 1 uses a console-based UI, but the design anticipates future GUI or web-based implementations.

## Assumptions

1. **Console-first implementation (v1):**
The initial version of the system will use a console-based interface. All interactions occur through structured prompts and menu selections.

2. **Single active trip context:**
The UI operates within the context of a selected active trip.

3. **Form-style input interactions:**
Data entry (e.g., trip name, URL, dates) occurs in step-based prompts rather than inline editing.

4. **Immediate validation feedback:**
Validation errors are displayed immediately and users are prompted to re-enter invalid inputs.

5. **Single-selection semantics:**
For travel and lodging options, the selected option is clearly indicated.

## Diagram(s)

<img width="969" height="656" alt="cs690_ava_ui" src="https://github.com/user-attachments/assets/d9809e64-6ade-4d64-a5b0-865ea0c0096f" />


## Notes / Design Decisions

1. **Menu-Driven Navigation:**
The console UI uses a structured menu-driven approach to simplify navigation and reduce user input errors.

2. **Clear Context Display:**
Each screen prominently displays the active trip and/or active stay to reinforce context.

3. **Immediate Feedback:**
Validation errors are displayed immediately and users are returned to the relevant input step.

4. **Consistent Interactions:**
For the menu driven navigation, common keys were used:
* "A" always means "Add"
* "X" always means "Remove" or destructive action
* "Q" always means "Back" or "Quit"
* "S" always means "Select"

When a list of numbered items is displayed (e.g., trips, stays, bookmarks), the user selects an action first and then selects the corresponding item number.

5. **Stay-centric Navigation:**
Most interactions occur within the context of a Stay, reflecting the domain model’s distinction between Place and Stay.
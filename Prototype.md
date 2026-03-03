# Prototype

### Purpose

The prototype provides a high-level conceptual sketch of the Travel Planning System. It illustrates the primary screens and navigation structure between them prior to implementation.

Unlike the architecture diagram, this prototype focuses on user-facing navigation and screen relationships rather than internal system layering.

## Diagram(s)

<img width="776" height="787" alt="cs690_ava_prototype" src="https://github.com/user-attachments/assets/056c0756-55dc-4821-9ee8-a6697304b0c3" />


Arrows represent navigational flow between screens. All screens support returning to the previous level via a consistent back option.

## Notes / Design Decisions

* The system centers around an active trip.
* Users navigate from Trip Management → Trip Overview → Stay Detail.
* Sub-features (Bookmarks, Flight Options, Lodging Options, Budget) are accessed from the appropriate Stay or Trip context.
* The prototype informed the later activity diagrams and UI design.
* Navigation is stay-centric: most detailed planning actions occur within the context of a selected Stay.
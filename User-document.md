# User Document

## TravelPlanner CLI

TravelPlanner CLI is a console-based application for planning trips, tracking expenses, and evaluating travel options including:
* Trips and stays
* Expenses
* Bookmarks (things to do)
* Flight options
* Lodging options

It supports budgeting by combining:
* actual expenses
* selected travel options (flights + lodging)


### How to Use

The app is menu-driven.

Navigating through the menus is done by using up and down arrow keys and pressing "Enter" or "Return" to perform the selected action.

Main Menu
→ Select or create a Trip
→ Manage Stays
→ Within a Stay:
   - Expenses
   - Bookmarks
   - Flight Options
   - Lodging Options

### Flight Options

Add flight options with:

* URL
* route
* times
* optional price

Mark a flight as selected to include it in the plan

Updating price or URL will automatically update "last checked"

To open a link press "Cntrl" and left click "↗ Open"

Note that the intent was to have flights associated with the stay that is the flights destination. So flights from SFO (San Francisco airport) to NRT (Narita airport in Tokyo) would be kept under a stay for Tokyo.

### Lodging Options

Add lodging options with:
* URL
* property name
* dates
* optional neighborhood
* optional rating
* optional price

Mark selected lodging to include in budget

Updating price or URL will automatically update "last checked"

To open a link press "Cntrl" and left click "↗ Open"

### Budgeting

The app calculates:
* Expenses
* Flight costs
* Lodging costs
* Total planned cost
* Remaining budget

Displayed at:
* Stay level
* Trip level

#### Trip Budget Warnings
By default, trips will trigger a warning if a budget is set and then exceeded (by selecting flights, lodging, and expenses). This can be warning can be turned off and on through the Trip menu or when the warning is displayed, the user can choose to just Close the warning or to disable budget warnings for that trip.

### Bookmark Lookup By Tag
Bookmarks are entered at the stay level, howveer, they can be searched across trips at the main menu by looking up their tags.

### Notes on Selection

"Select" for flight and lodging options mark them for inclusing in the trip budget.

For comparison purposes, one might want to have multiple flight or lodging options recorded but only one selected.

"Deselect" removes the selected attribute from the given flight or lodging option.

Multiple options can be selected:
* multiple flights (multi-leg trips)
* multiple lodgings (split stays)

### Notes on Date and Time format

When dates are used (Stay definition, Lodging options) or date and time is used (Flight options), the ISO format of "YYYY-MM-DD HH:MM" is used (without the hours and minutes if only date is required).

For example, to enter February 3rd, 2026, one would use:
```
2026-02-03
```

...and if one wanted to specify 1:35pm on that day, they would use:
```
2026-02-03 13:35
```

Also note that a space is used to separate the date and the time (not a "T" as in ISO 8601).

### Notes on Trip Settings

Home Airport Code, Currency, and Traveler Count can be optionally set at on a Trip.

Doing so will provide a default value for Flights and will also show a price per passenger.

### Screenshots
#### Main Menu
![tp1 1-main_menu](https://github.com/user-attachments/assets/fdfc28cc-e25b-4ed2-9325-9a30c63816b1)

#### Trip Menu
![tp1 1-trip_menu](https://github.com/user-attachments/assets/09dc4daf-930c-43c8-aa65-8a1741a0f82c)

#### Stay Menu
![tp1 1-stay_menu](https://github.com/user-attachments/assets/2fc1d10c-3bf0-4d2e-b26d-d33058d9c27a)

#### Expenses Menu
![tp1 1-expenses_menu](https://github.com/user-attachments/assets/77011ca1-f46d-4349-95c8-c57b90978c10)

#### Bookmarks Menu
![tp1 1-bookmarks_menu](https://github.com/user-attachments/assets/5836b09a-d8e9-4a7a-a8f0-8d817cde8ba1)

#### Flights Menu
![tp1 1-flights_menu](https://github.com/user-attachments/assets/8ddc0ccb-9ad2-4322-b4a3-a90fee57ac29)

#### Lodging Menu
![tp1 1-lodging_menu](https://github.com/user-attachments/assets/2859aebb-5e72-40f2-9fa4-9aa3ebc4251a)

#### Budget Warning
<img width="1384" height="628" alt="Budget Warning Example" src="https://github.com/user-attachments/assets/48ed64cc-264e-4fe6-83d4-f653da1ca11c" />

#### Bookmark Tag Menu
<img width="1249" height="628" alt="cs690_tags2" src="https://github.com/user-attachments/assets/c59bf574-c973-48b5-b263-c2b8d9025d1c" />

#### Bookmark List by Tag
<img width="1249" height="628" alt="cs690_tags3" src="https://github.com/user-attachments/assets/0d1484f9-0868-4ad2-9153-6c07cb8b45a8" />


### Running Tests
```
dotnet test
```

### Future Enhancements
* Airline / alliance tracking
* Advanced routing
* Reporting / export
* UI improvements
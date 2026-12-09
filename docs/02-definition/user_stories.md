# User stories

Stories are grouped under one epic, the core job of the tool. Each story
has an ID so issues, pull requests and the test plan can refer to it.
Priorities are in [priorities.md](priorities.md).

## Epic: Find a meeting time across timezones

As someone arranging a call across timezones,
I want to enter several locations and a date and see their times side by side,
so that I can find a time that suits everyone.

---

### US-01: Have my own location pre-filled

As someone planning a meeting,
I want my own location already filled in,
so that I only have to enter the other attendees' locations.

#### Acceptance criteria

- Given I open the page, when it loads, then Location 1 shows my current location.
- Given my location is pre-filled, when I clear the field and type another location, then the new location is used.
- Given my location can't be detected, when the page loads, then Location 1 is empty and the page still works.

---

### US-02: Search for a location

As someone planning a meeting,
I want the location fields to be searchable,
so that I do not need to scroll through a long list to enter the location.

#### Acceptance criteria

- Given I'm in a location field, when I type "lon", "LON" or "Lon", then the same matching suggestions appear.
- Given I'm in a location field, when I type "york", then locations containing "york" e.g. "New York" appear as suggestions.
- Given suggestions are showing, when I click "London", then "London" is filled into the location field.

Note: keyboard navigation of the suggestions is split out as US-10.

---

### US-03: Add and remove location fields

As someone planning a meeting,
I want to be able to add and remove location fields,
so that I only have as many location fields as I need.

#### Acceptance criteria

- Given there are fewer than five location fields, when I click "Add location", then an additional, empty location field appears.
- Given a new location field has appeared, when I look at it, then it is in keyboard focus.
- Given there are more than two location fields, when I look at them, then they have a remove button adjacent to them.
- Given there are only two location fields, when I look at them, then neither has a remove button.
- Given there are more than two location fields, when I click the remove button next to one, then that field disappears and the remaining fields are renumbered with no gaps.
- Given there are five location fields, when I look at the location fields, then no 'add location' option is available.

Note: Location 1 is removable, since a meeting may not involve the user's own timezone. After removal, the next field becomes Location 1.

---

### US-04: Leave a location field blank

As someone planning a meeting,
I want to be able to leave location fields blank,
so that I do not need to make an extra effort to have the exact number of location fields I need.

#### Acceptance criteria

- Given no location fields are filled, when I click 'show table', then a message tells me to enter at least one location.
- Given only one location field is filled, when I click 'show table', then the table only includes one location.
- Given one or more location fields are filled and any remaining location fields are left blank, when I click 'show table', then the blank location fields are ignored and are not shown in the table.
- Given a location field contains only spaces and no other characters, when I click 'show table', then the field is treated the same as a blank one.

Note: the form always shows at least two location fields (US-03), but a table can be shown with only one filled in, since a single location against UTC is still useful.

---

### US-05: Pick a date, with today pre-filled

As someone planning a meeting,
I want to be able to pick a specific date,
so that I can plan a meeting on a day other than today.

#### Acceptance criteria

- Given that the page has loaded for the first time, when I look at it, then the current date in my location is pre-filled in the date field.
- Given that the date field is visible, when I click on it, then a calendar pop-up appears from which I can select the date.
- Given that the calendar pop-up is available, when I select a specific date, then the date is filled into the date field.
- Given the date field is focused, when I use only the keyboard, then I can open the calendar and choose a date.
- Given I select a date in the past, when I click 'show table', then the table is shown.

Note: past dates are allowed. The past-date warning is split out as US-11, and the stricter date format and input rules as US-12.

---

### US-06: See times side by side in a table

As someone planning a meeting,
I want to see the same hours shown in every location at once,
so that I can compare times without working out offsets myself.

#### Acceptance criteria

- Given at least one location is filled, when I click 'show table', then a table appears with a UTC column followed by one column per filled location, in the order they were entered.
- Given the table is showing, when I look at the column headers, then each location column is labelled with its location name.
- Given the table is showing, when I look at the rows, then there are 24 rows, one per hour, starting at 00:00 on the selected date in the first filled location.
- Given Location 1 is blank and Location 2 is filled, when I click 'show table', then the table is anchored to Location 2.
- Given the table is showing, when I look at any location's cell, then it shows the weekday and time in that location for that row's moment.
- Given a location with a half-hour offset (e.g. Kolkata), when I look at its column, then its times show the correct :30 minutes.
- Given the selected date includes a daylight saving change in any location, when I look at that location's column, then the times reflect the change.
- Given a table is already showing, when I change an input and click 'show table' again, then the old table is replaced, not duplicated.

Note: the table is anchored to whichever filled location comes first, so its column always reads 00:00 to 23:00 on the selected date. UTC offsets in the headers are split out as US-13.

---

### US-07: See which hours suit everyone

As someone planning a meeting,
I want to see at a glance which hours fall within working hours for every location,
so that I don't have to check each column myself.

#### Acceptance criteria

- Given the table is showing, when I look at a location's cell, then it is marked as working hours (09:00 to 17:00), early or late hours (07:00 to 09:00 and 17:00 to 22:00), or sleeping hours (22:00 to 07:00).
- Given every location in a row is within working hours, when I look at that row, then the whole row is highlighted as a good meeting time.
- Given the table is showing, when I look near it, then a legend explains what each marking means.
- Given I can't distinguish the colours, when I look at a cell, then its category is still identifiable without relying on colour alone.

Note: the hour bands are fixed in v1. Letting users set their own working hours is a later improvement.

---

### US-08: Avoid picking a time that has passed

As someone planning a meeting,
I want past hours to look different from future ones,
so that I don't accidentally suggest a time that has already gone.

#### Acceptance criteria

- Given the selected date is today, when the table is showing, then rows before the current hour are greyed out.
- Given the selected date is in the past, when the table is showing, then every row is greyed out.
- Given the selected date is in the future, when the table is showing, then no rows are greyed out.
- Given a row is greyed out, when I look at it, then its times are still readable.

---

### US-09: Get a clear message when an input is wrong

As someone planning a meeting,
I want to be told exactly what's wrong when something I've entered can't be used,
so that I can fix it without guessing.

#### Acceptance criteria

- Given a location field contains text that isn't a recognised location, when I click 'show table', then the table is not shown and a message names the field and the value that wasn't recognised.
- Given more than one field is invalid, when I click 'show table', then the message lists every invalid field, not just the first.
- Given an error message is showing, when I fix the input and click 'show table', then the message disappears and the table is shown.
- Given the same location is entered in two fields, when I click 'show table', then it appears once in the table.
- Given an error message appears, when I'm using a screen reader, then the message is announced.

---

### US-10: Navigate location suggestions with the keyboard

As someone who uses the keyboard to fill in forms,
I want to move through location suggestions and pick one without a mouse,
so that I can enter locations quickly and without a pointing device.

#### Acceptance criteria

- Given suggestions are showing, when I use the up and down arrow keys on my keyboard, then the suggestion highlight moves in the corresponding direction.
- Given a suggestion is highlighted, when I hit the 'enter' key on my keyboard, then the highlighted location is filled into the location field.

---

### US-11: Be warned when the date is in the past

As someone planning a meeting,
I want to be told when the date I've picked has already passed,
so that I don't plan a meeting on the wrong day by mistake.

#### Acceptance criteria

- Given I select a date in the past, when the date is filled in, then a warning tells me the date is in the past.
- Given a past-date warning is showing, when I select today or a future date, then the warning disappears.

---

### US-12: Use an unambiguous, always-valid date

As someone planning a meeting across countries,
I want the date shown in one unambiguous format and always set to a valid date,
so that there's no confusion about which day I've chosen.

#### Acceptance criteria

- Given that the date field is visible, when I look at it, then the date is in the format YYYY-MM-DD.
- Given the date field is visible, when I try to type into it, then nothing is entered; dates can only be chosen from the calendar.
- Given a date is set, when I try to clear the field, then it keeps its current date.
- Given the date field is focused, when I press Enter, then the calendar opens, the arrow keys move between days, and Enter selects the highlighted day.

Note: dates are shown as YYYY-MM-DD to avoid ambiguity between local formats (e.g. 06/12 vs 12/06). The browser's native date field does none of the above, so this needs a custom date picker.

---

### US-13: See each location's UTC offset

As someone planning a meeting,
I want each location's UTC offset shown in its column header,
so that I can see how far apart the locations are at a glance.

#### Acceptance criteria

- Given the table is showing, when I look at the column headers, then each location column shows its location name and UTC offset, e.g. "Kolkata (UTC+5:30)".
- Given a location observes daylight saving, when I look at its header, then the offset shown is the one in effect on the selected date, e.g. New York shows UTC-5 in December and UTC-4 in July.

---

### US-14: Choose locations by city name

As someone planning a meeting,
I want to pick locations by city name rather than timezone name,
so that I don't need to know which timezone each city is in.

#### Acceptance criteria

- Given I'm in a location field, when suggestions appear, then they show city names (e.g. "Mumbai") rather than timezone identifiers (e.g. "Asia/Kolkata").
- Given I select a city, when I click 'show table', then the table uses that city's timezone.
- Given the table is showing, when I look at the column headers, then they show the city names I picked.

Note: the browser only knows timezone names, not cities, so this needs a city-to-timezone list. Grouping cities by continent is a later improvement.
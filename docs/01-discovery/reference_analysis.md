# Reference analysis: World Clock Meeting Planner (timeanddate.com)

## What it is

A browser-based tool on timeanddate.com that allows users to view timezone overlaps in a table. Chosen as a reference as it is the tool I most commonly use, is free, comprehensive, and does not require an account to use.  

## How it works  

1. Users go to timeanddate.com homepage
2. Hover over 'Time zones' dropdown in header and select 'Meeting Planner'
3. Choose a date using the dropdowns or calendar button, or click the 'today' button to fill the current date. The current date is autofilled by default.
4. By default, there are three location fields available. These can be increased or decreased using the 'Add More Cities' button. Location 1 is autoset to the user's location. Fill your desired locations in the fields.
5. Click 'Show timetable'
6. Move to the next page that shows a table with the following columns: UTC, Location 1, Location 2, Location 3...
7. Use the 'previous day', 'today', 'next day' or 'change cities and day' buttons to alter parameters.
8. Select a slot from the table by clicking on it.
9. Move to a new page that shows the times in each location for the chosen slot, the time zone, the UTC offset, corresponding UTC time, and an 'add to calendar' button.
10. Click the 'add to calendar' button to download an ics file.

## What works well

- The initial location selection is based around cities, not timezones so users don't need to know timezone names.
- Location fields can be left blank if not needed so users do not need to be precise about the number of fields they require.
- The user's location and current date are autofilled on the first page for convenience and speed.
- The calendar button is quick and convenient so users don't need to enter a date manually.
- The ability to generate an ICS file in the chosen slot saves users time from filling in slots on their calendar separately.
- Time slots that have already passed are greyed out so the user isn't tempted to pick a time that's gone.
- Slots are colour coded as working hours, non-working hours, and general sleeping hours to make it easier for users to identify ideal slots.

## What could be better

- Searching the location list requires either manually scrolling through a dropdown list or clicking the 'search button' to use a separate search modal.
- The UI is dated and clunky.
- There's a lot of content padding the top and bottom of the page.
- The 'Add more cities' button adds 3 more fields on every click. There is no way to remove fields - users must instead leave them blank.
- The entire process requires navigating through and loading three different pages.

## What I'll take from it

### Copy

- Autofilled default location and date.
- The ability to alter the number of location fields.
- Location options being cities instead of time zones, as users are unlikely to know the exact timezones or main cities for each timezone.
- Accepted behaviour of leaving some location fields blank.
- A calendar button and interactive element for selecting the date.
- The table layout.
- Colour-coding of the table (incl greyed-out slots).

### Change

- Make the entire process take place on a single page.
- Redesign the UI to be more minimalist and support dark mode.
- Add the ability to remove unused location fields to reduce visual clutter.
- Make the location selection smoother by using fields that are searchable by default.

### Leave out of v1

- Calendar ICS file generation.

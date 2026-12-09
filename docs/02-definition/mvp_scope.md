# MVP scope

## Goal

## Goal

Enter up to five locations and a date, and see their hours side by side in one table.
In v1, the form shows five fixed location fields; any left blank are ignored.

## In scope

| ID | Description |
|--------|------------------|
| US-02: | Search for a location. |
| US-04: | Leave a location field blank. |
| US-05: | Pick a date, with today pre-filled. |
| US-06: | See times side by side in a table. |
| US-09: | Get a clear message when an input is wrong. |

## Out of scope for v1

| ID | Description | Priority |
|----|-------------|----------|
| US-01 | Have my own location pre-filled | Should |
| US-03 | Add and remove location fields | Should |
| US-07 | See which hours suit everyone | Should |
| US-10 | Navigate location suggestions with the keyboard | Should |
| US-12 | Use an unambiguous, always-valid date | Should |
| US-13 | See each location's UTC offset | Should |
| US-14 | Choose locations by city name | Should |
| US-08 | Avoid picking a time that has passed | Could |
| US-11 | Be warned when the date is in the past | Could |
| - | Calendar (ICS) export | Won't |
| - | Custom working hours | Won't |
| - | Cities grouped by continent | Won't |
| - | Browser and tool integrations | Won't |

## Constraints

- Runs entirely in the browser, with no back-end
- Hosted on GitHub Pages
- Self-hostable anywhere, since it's static files only
- No user login or accounts
- No state saved between sessions
- No cookies or trackers added by the app
- No third-party requests (fonts, scripts or analytics from other servers)
- Interface in English only

## Assumptions

- Users have a modern browser with JavaScript enabled
- The browser's built-in timezone data is accurate and up to date
- The user's device clock and timezone are set correctly (used for the pre-filled location, today's date and greying out past hours)
- Users know where attendees are, even if they don't know their timezones
- 09:00 to 17:00 is a reasonable working day for most locations
- Five locations is enough for most meetings
- Hourly rows are fine enough for choosing a meeting time
- Users can read the interface in English
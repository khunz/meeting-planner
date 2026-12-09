# Priorities

Stories from [user-stories.md](user-stories.md), sorted with MoSCoW.
The test for Must: if this were missing, could the tool still find a meeting time?

Effort is a rough size: S (hours), M (a day or two), L (several days).

## Must

| Story | Effort | Reason |
|---|---|---|
| US-02: Search for a location | M | Entering locations is the core input, and scrolling hundreds of options isn't workable. |
| US-04: Leave a location field blank | S | Blank or space-only fields must not break the table. |
| US-05: Pick a date, with today pre-filled | S | The table needs a day. The browser's native date field covers this. |
| US-06: See times side by side in a table | L | The core job. Without it there's no product. |
| US-09: Get a clear message when an input is wrong | M | An unrecognised location must not break the tool, and the user must know what to fix. |

## Should

| Story | Effort | Reason |
|---|---|---|
| US-01: Have my own location pre-filled | S | Saves a step for most users, but typing your own location works. |
| US-03: Add and remove location fields | M | A flexible field count is better, but v1 could show a fixed set of fields, since blanks are ignored (US-04). |
| US-07: See which hours suit everyone | M | Makes overlaps visible at a glance. Without it, users scan the columns themselves. |
| US-10: Navigate location suggestions with the keyboard | M | Free with a native datalist, but becomes a Must if US-02 uses a custom dropdown, or keyboard users can't pick a location. |
| US-12: Use an unambiguous, always-valid date | L | Removes date-format ambiguity, but needs a custom date picker. The native field works meanwhile. |
| US-13: See each location's UTC offset | S | Useful context, and the offset logic already exists for anchoring the table. |
| US-14: Choose locations by city name | L | Users think in cities, but this needs a city-to-timezone list. Timezone names work in v1. |

## Could

| Story | Effort | Reason |
|---|---|---|
| US-08: Avoid picking a time that has passed | S | Helpful, but users can see the current time themselves. |
| US-11: Be warned when the date is in the past | S | A small safeguard. Past dates are allowed anyway. |

## Won't (v1)

| Item | Reason |
|---|---|
| Calendar (ICS) export | Left out of v1 in the reference analysis. |
| Custom working hours | Hour bands are fixed in v1 (see US-07). |
| Cities grouped by continent | Builds on US-14. Revisit once it ships. |
| Browser and tool integrations | A possible future direction from the problem statement, not part of the web app. |
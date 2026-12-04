# Google Calendar to WordPress events (n8n)

An n8n workflow that publishes a public Google Calendar as events on a WordPress site.

I built it in November 2025 for the website of Junge Liberale Berlin, so that the team only had to maintain one calendar. It was switched off when the site moved from WordPress to a custom CMS. This is a cleaned-up export of the last version: the calendar ID, the domain and the credential references are replaced or removed.

![The workflow on the n8n canvas](workflow.png)

## How it works

| Node | What it does |
| --- | --- |
| Schedule Trigger | Starts the sync at a regular interval |
| GET | Reads the IDs of the existing events from the WordPress REST API |
| DELETE | Deletes those events |
| HTTP Request | Downloads the calendar as an `.ics` file |
| Transform data | Parses the iCalendar text in plain JavaScript: unfolds lines, unescapes text, handles all-day events and converts dates to Unix timestamps. Events without a location get "Ort folgt" (location to follow) |
| Filter | Keeps events that have not ended yet |
| POST | Creates one WordPress event per calendar entry |

## Setup

1. Import `workflow.json` into n8n.
2. Replace `YOUR_CALENDAR_ID` in the HTTP Request node. The calendar has to be public.
3. Replace `YOUR-SITE.example` in the GET, DELETE and POST nodes.
4. Select a WordPress credential (user name and application password) in the same three nodes.

The site needs an `event` post type that is available in the REST API, with the meta fields `ics_uid`, `event_date`, `event_date_end` and `event_location`.

**The DELETE node permanently removes the events it finds (up to 100 per run), including ones that were created by hand.** Try it on a test site first.

## Known limitations

- It replaces all events instead of updating them. If the calendar download fails, the site has no events until the next successful run.
- The sync starts from the existing events. If there are none, the DELETE node gets no input and the run stops, so the first event has to be created by hand.
- Recurring events (`RRULE`) are not expanded. Only the first occurrence is read.
- Times given in UTC are shifted by a fixed hour, which fits Berlin in winter but not in summer.

If I built it again, I would download the calendar first and then create, update or delete by `ics_uid`, which the workflow already stores.

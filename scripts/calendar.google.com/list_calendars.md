# List Google Calendars

Automatically list Google Calendars on calendar.google.com. List the calendars of your Google Calendar account, with each calendar's id, name and time zone.

- Site: calendar.google.com
- Address: `reduck/calendar.google.com/list_calendars`
- Updated: 2026-12-01 (v5)
- Author: Reduck AI (reduck)

## About

Use it to find a calendar before you list its events with list_events. You get your primary, secondary and subscribed calendars, and which one is primary. The Birthdays and Tasks calendars are not included. It needs a browser signed in to Google Calendar.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/calendar.google.com/list_calendars`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/calendar.google.com/list_calendars
```

## Input

- `account` (string, optional): The Google account whose calendars to list, when this browser is signed in to several: its email, or its number in this browser ("1"), as mail.google.com/list_accounts lists them. The run fails if that account is not signed in. Omit for the first signed-in account.

## Output

- `count` (integer, required)
- `calendars` (array, required)
- `account` (string | null, optional): Email of the Google account listed.

## FAQ

### What does "List Google Calendars" do?

List the signed-in Google Calendar account's calendars (primary, secondary and subscribed). Returns count and calendars (id, name, primary, timezone). Pass an id as calendarId to list_events to list one calendar. The primary calendar's name is the account's display name. Birthdays and Tasks are not returned.

### How do I automatically list Google Calendars on calendar.google.com?

Ask an AI agent connected to Reduck to run reduck/calendar.google.com/list_calendars, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/calendar.google.com/list_calendars

### Is there a calendar.google.com API to list Google Calendars?

You do not need one. "List Google Calendars" drives the real calendar.google.com pages in a browser, so it works whether or not calendar.google.com offers an API for this.

### What information do I need to provide?

Optional: account.

### What does it return?

It returns count, account, calendars.

### Do I need to be logged in to calendar.google.com?

Yes. It acts as you on calendar.google.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for calendar.google.com.

### Does it change anything on calendar.google.com, or only read data?

It only reads. It looks things up on calendar.google.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/calendar.google.com/list_calendars, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/calendar.google.com/list_calendars

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/calendar.google.com/list_calendars

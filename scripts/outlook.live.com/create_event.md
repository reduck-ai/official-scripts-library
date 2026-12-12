# Create calendar event (Outlook)

Automatically create calendar event (Outlook) on outlook.live.com. Create an event in your Outlook.com calendar.

- Site: outlook.live.com
- Address: `reduck/outlook.live.com/create_event`
- Updated: 2026-12-01 (v5)
- Author: Reduck AI (reduck)

## About

Use it to add a meeting or a reminder to your personal Outlook calendar. It creates the event as you. It works with personal Outlook accounts. It needs a browser signed in to Outlook.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/outlook.live.com/create_event`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/outlook.live.com/create_event
```

## Input

- `end` (string, required): End as local ISO, e.g. 2026-09-17T10:30:00.
- `start` (string, required): Start as local ISO date-time in the mailbox's time zone, e.g. 2026-09-17T10:00:00.
- `subject` (string, required): Event title.
- `body` (string, optional): Optional event body text.
- `location` (string, optional): Optional location.

## Output

- `end` (string, required)
- `start` (string, required)
- `created` (boolean, required)
- `eventId` (string, required): The new event's id, as Outlook returned it when saving.
- `subject` (string, required)
- `verified` (boolean, required): True when Outlook confirmed the save with the new event's id.
- `locationSet` (boolean, optional)
- `renderedWhen` (string, optional): The composer's own rendering of the date range, as confirmation the ISO input was understood.
- `unverifiedReason` (string, optional)

## FAQ

### What does "Create calendar event (Outlook)" do?

Create an event in the signed-in Outlook consumer calendar.

### How do I automatically create calendar event (Outlook) on outlook.live.com?

Ask an AI agent connected to Reduck to run reduck/outlook.live.com/create_event, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/outlook.live.com/create_event

### Is there a outlook.live.com API to create calendar event (Outlook)?

You do not need one. "Create calendar event (Outlook)" drives the real outlook.live.com pages in a browser, so it works whether or not outlook.live.com offers an API for this.

### What information do I need to provide?

Required: subject, start, end. Optional: body, location.

### What does it return?

It returns end, start, created, eventId, subject, verified, locationSet, renderedWhen, unverifiedReason.

### Do I need to be logged in to outlook.live.com?

Yes. It acts as you on outlook.live.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for outlook.live.com.

### Does it change anything on outlook.live.com, or only read data?

It makes changes on outlook.live.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/outlook.live.com/create_event, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/outlook.live.com/create_event

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/outlook.live.com/create_event

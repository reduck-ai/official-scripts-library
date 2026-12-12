# List calendar events (Outlook)

Automatically list calendar events (Outlook) on outlook.live.com. Get the events of one week from your personal Outlook calendar.

- Site: outlook.live.com
- Address: `reduck/outlook.live.com/list_events`
- Updated: 2026-12-01 (v5)
- Author: Reduck AI (reduck)

## About

Use it to see your plans for a week or to find a free slot. It works on the personal Outlook calendar. It only reads data. It needs a browser signed in to Outlook.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/outlook.live.com/list_events`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/outlook.live.com/list_events
```

## Input

- `date` (string, optional): Any date in the target week (YYYY-MM-DD). Omitted = the current week.

## Output

- `days` (array, required)
- `count` (integer, required)
- `events` (array, required)
- `weekEnd` (string, required)
- `weekStart` (string, required)

## FAQ

### What does "List calendar events (Outlook)" do?

List events from the signed-in Outlook consumer calendar for a given week.

### How do I automatically list calendar events (Outlook) on outlook.live.com?

Ask an AI agent connected to Reduck to run reduck/outlook.live.com/list_events, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/outlook.live.com/list_events

### Is there a outlook.live.com API to list calendar events (Outlook)?

You do not need one. "List calendar events (Outlook)" drives the real outlook.live.com pages in a browser, so it works whether or not outlook.live.com offers an API for this.

### What information do I need to provide?

Optional: date.

### What does it return?

It returns days, count, events, weekEnd, weekStart.

### Do I need to be logged in to outlook.live.com?

Yes. It acts as you on outlook.live.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for outlook.live.com.

### Does it change anything on outlook.live.com, or only read data?

It only reads. It looks things up on outlook.live.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/outlook.live.com/list_events, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/outlook.live.com/list_events

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/outlook.live.com/list_events

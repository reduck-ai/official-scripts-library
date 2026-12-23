# List JustinGames deals

Automatically list JustinGames deals on justingames.nl. List the products of the Koopjeshoek (bargain corner) of the JustinGames.nl shop (second-hand games and consoles, Netherlands), one section and one page of up to 50 at a time. Returns the sections of the Koopjeshoek in tabs (Uitverkoop Restanten, Wii Games, PS2 Games…), each with its id and name, and the products of the chosen section in deals: id, name, URL, price in euros, the struck-through price before a discount when the card shows one, and picture. Pass a tab id to read that section; without it, the first section is read. A section with nothing on sale today returns an empty deals list.

- Site: justingames.nl
- Address: `reduck/justingames.nl/list_deals`
- Updated: 2026-12-19 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/justingames.nl/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/justingames.nl/list_deals
```

## Input

- `tab` (string, optional): A section of the Koopjeshoek, by its id from tabs (for example c-6986192). Omit for the first section.
- `page` (integer, optional): Page of the section (50 products a page). has_next_page says when to stop.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "List JustinGames deals" do?

List the products of the Koopjeshoek (bargain corner) of the JustinGames.nl shop (second-hand games and consoles, Netherlands), one section and one page of up to 50 at a time. Returns the sections of the Koopjeshoek in tabs (Uitverkoop Restanten, Wii Games, PS2 Games…), each with its id and name, and the products of the chosen section in deals: id, name, URL, price in euros, the struck-through price before a discount when the card shows one, and picture. Pass a tab id to read that section; without it, the first section is read. A section with nothing on sale today returns an empty deals list.

### How do I automatically list JustinGames deals on justingames.nl?

Ask an AI agent connected to Reduck to run reduck/justingames.nl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/justingames.nl/list_deals

### Is there a justingames.nl API to list JustinGames deals?

You do not need one. "List JustinGames deals" drives the real justingames.nl pages in a browser, so it works whether or not justingames.nl offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, tabs, deals, currency, has_next_page.

### Do I need to be logged in to justingames.nl?

No. It only uses pages of justingames.nl that are reachable without signing in.

### Does it change anything on justingames.nl, or only read data?

It only reads. It looks things up on justingames.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/justingames.nl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/justingames.nl/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/justingames.nl/list_deals

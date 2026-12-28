# List Deloox.nl deals

Automatically list Deloox.nl deals on deloox.nl. List what Deloox.nl offers as deals now: the deals pages its home page links to (for example Cadeau Deals, a page that changes with the season) and the deal of the day (Dagaanbieding), with its end date. Returns the deals of one place, each with its name, link, price in euros and picture, and tabs, the places found today: pass one's id as tab to read it. Without tab, it reads the first one. The shop shows no price before a discount on its deals, so list_price is null unless a deal shows one. The products of a deals page come 24 at a time: pass next_cursor back as cursor, with the same tab, for the next ones.

- Site: deloox.nl
- Address: `reduck/deloox.nl/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/deloox.nl/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/deloox.nl/list_deals
```

## Input

- `tab` (string, optional): The place to read, by its id from tabs: daily-offer, or the number of a deals page. Omit for the first one.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string | null, required): The place that was read. Null when the shop has no deals today.
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `total` (integer | null, optional): The number of products the shop counts in this place.

## FAQ

### What does "List Deloox.nl deals" do?

List what Deloox.nl offers as deals now: the deals pages its home page links to (for example Cadeau Deals, a page that changes with the season) and the deal of the day (Dagaanbieding), with its end date. Returns the deals of one place, each with its name, link, price in euros and picture, and tabs, the places found today: pass one's id as tab to read it. Without tab, it reads the first one. The shop shows no price before a discount on its deals, so list_price is null unless a deal shows one. The products of a deals page come 24 at a time: pass next_cursor back as cursor, with the same tab, for the next ones.

### How do I automatically list Deloox.nl deals on deloox.nl?

Ask an AI agent connected to Reduck to run reduck/deloox.nl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/deloox.nl/list_deals

### Is there a deloox.nl API to list Deloox.nl deals?

You do not need one. "List Deloox.nl deals" drives the real deloox.nl pages in a browser, so it works whether or not deloox.nl offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, total, next_cursor.

### Do I need to be logged in to deloox.nl?

No. It only uses pages of deloox.nl that are reachable without signing in.

### Does it change anything on deloox.nl, or only read data?

It only reads. It looks things up on deloox.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/deloox.nl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/deloox.nl/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/deloox.nl/list_deals

# List Konga daily deals

Automatically list Konga daily deals on konga.com. List the products of konga.com's Daily Deals page (Nigeria): each deal's SKU, name, URL, brand, picture, deal price and price before the discount in naira, discount badge, the end of its countdown, the deal quantity and the quantity sold, and whether pickup is offered. Returns the deals places found (tabs); the Daily Deals page is the only one for now. An empty list means the page has no deal today.

- Site: konga.com
- Address: `reduck/konga.com/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/konga.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/konga.com/list_deals
```

## Input

- `tab` (string, optional): A deals place by its id from tabs. Omit for Daily Deals.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)

## FAQ

### What does "List Konga daily deals" do?

List the products of konga.com's Daily Deals page (Nigeria): each deal's SKU, name, URL, brand, picture, deal price and price before the discount in naira, discount badge, the end of its countdown, the deal quantity and the quantity sold, and whether pickup is offered. Returns the deals places found (tabs); the Daily Deals page is the only one for now. An empty list means the page has no deal today.

### How do I automatically list Konga daily deals on konga.com?

Ask an AI agent connected to Reduck to run reduck/konga.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/konga.com/list_deals

### Is there a konga.com API to list Konga daily deals?

You do not need one. "List Konga daily deals" drives the real konga.com pages in a browser, so it works whether or not konga.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, currency.

### Do I need to be logged in to konga.com?

No. It only uses pages of konga.com that are reachable without signing in.

### Does it change anything on konga.com, or only read data?

It only reads. It looks things up on konga.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/konga.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/konga.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/konga.com/list_deals

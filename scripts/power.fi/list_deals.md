# List Power.fi deals

Automatically list Power.fi deals on power.fi. List the products on offer in the current campaign of the Finnish electronics shop Power.fi (its "Tarjoukset" deals page), 36 a page: product id, name, URL, brand, category, deal price and the earlier price with the site's sentence about it and the campaign dates, picture, the card's web stock line, rating, review count and badges, in euros. Also returns the sections of the deals page (all deals, games, computers, home appliances…) in tabs, each with an id to pass back as tab and its product count. The sections change with each campaign.

- Site: power.fi
- Address: `reduck/power.fi/list_deals`
- Updated: 2026-12-14 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/power.fi/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/power.fi/list_deals
```

## Input

- `tab` (string, optional): A section of the deals page by its id from tabs, for example pelaaminen. Omit for all deals (all).
- `page` (integer, optional): Result page, 36 products each. has_next_page says when to stop.

## Output

- `tab` (string, required): The id of the tab read.
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): The sections of the deals page, each with its id (to pass back as tab), its name and the count of products it shows.
- `deals` (array, required)
- `currency` (string, required): EUR: the currency of every price.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "List Power.fi deals" do?

List the products on offer in the current campaign of the Finnish electronics shop Power.fi (its "Tarjoukset" deals page), 36 a page: product id, name, URL, brand, category, deal price and the earlier price with the site's sentence about it and the campaign dates, picture, the card's web stock line, rating, review count and badges, in euros. Also returns the sections of the deals page (all deals, games, computers, home appliances…) in tabs, each with an id to pass back as tab and its product count. The sections change with each campaign.

### How do I automatically list Power.fi deals on power.fi?

Ask an AI agent connected to Reduck to run reduck/power.fi/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/power.fi/list_deals

### Is there a power.fi API to list Power.fi deals?

You do not need one. "List Power.fi deals" drives the real power.fi pages in a browser, so it works whether or not power.fi offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page, total_results.

### Do I need to be logged in to power.fi?

No. It only uses pages of power.fi that are reachable without signing in.

### Does it change anything on power.fi, or only read data?

It only reads. It looks things up on power.fi and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/power.fi/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/power.fi/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/power.fi/list_deals

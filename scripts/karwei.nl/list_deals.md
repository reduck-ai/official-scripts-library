# List Karwei deals

Automatically list Karwei deals on karwei.nl. List the first page of products on the Karwei (karwei.nl) offers page (Alle acties, aanbiedingen en kortingen): each product's id, name, URL, price in euros, the Club Karwei loyalty price or discounted price, the discount badge (for example "30% KORTING" or "ACTIE"), the end of the offer, badges, picture, rating and review count, with the count of products on offer that the page states.

- Site: karwei.nl
- Address: `reduck/karwei.nl/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/karwei.nl/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/karwei.nl/list_deals
```

## Input

- `tab` (string, optional): The place to read, by its id from tabs. Only the offers page for now.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string | null, optional)
- `title` (string | null, optional)
- `currency` (string, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Karwei deals" do?

List the first page of products on the Karwei (karwei.nl) offers page (Alle acties, aanbiedingen en kortingen): each product's id, name, URL, price in euros, the Club Karwei loyalty price or discounted price, the discount badge (for example "30% KORTING" or "ACTIE"), the end of the offer, badges, picture, rating and review count, with the count of products on offer that the page states.

### How do I automatically list Karwei deals on karwei.nl?

Ask an AI agent connected to Reduck to run reduck/karwei.nl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/karwei.nl/list_deals

### Is there a karwei.nl API to list Karwei deals?

You do not need one. "List Karwei deals" drives the real karwei.nl pages in a browser, so it works whether or not karwei.nl offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, title, currency, total_results.

### Do I need to be logged in to karwei.nl?

No. It only uses pages of karwei.nl that are reachable without signing in.

### Does it change anything on karwei.nl, or only read data?

It only reads. It looks things up on karwei.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/karwei.nl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/karwei.nl/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/karwei.nl/list_deals

# List Albert Heijn Belgium (ah.be) Bonus deals

Automatically list Albert Heijn Belgium (ah.be) Bonus deals on ah.be. List this week's Bonus offers of the Belgian Albert Heijn webshop (ah.be), as its Bonus page shows them, grouped by its categories (Kerst, Vlees, Kaas, Frisdrank...). Each deal gives its id, name, the offer label as the badge reads it (e.g. "1+1 gratis", "voor 3.99"), its link, picture, how many products it covers, its category, start and end dates, whether it is for the store only, and, when the page shows them, its price and the price before the Bonus for the pack it names, with the product's id and link when the offer is one product. tabs lists the categories with their id: pass one back as tab to read that category only; without it, every category is returned. When an offer on a group of products shows no single price, price is null and the label says the offer. A category with no offer returns deals empty.

- Site: ah.be
- Address: `reduck/ah.be/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ah.be/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ah.be/list_deals
```

## Input

- `tab` (string, optional): A category of the Bonus page, by its id from tabs (e.g. kaas, vlees). Omit for every category.

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `period_end` (string | null, required)
- `period_start` (string | null, required)

## FAQ

### What does "List Albert Heijn Belgium (ah.be) Bonus deals" do?

List this week's Bonus offers of the Belgian Albert Heijn webshop (ah.be), as its Bonus page shows them, grouped by its categories (Kerst, Vlees, Kaas, Frisdrank...). Each deal gives its id, name, the offer label as the badge reads it (e.g. "1+1 gratis", "voor 3.99"), its link, picture, how many products it covers, its category, start and end dates, whether it is for the store only, and, when the page shows them, its price and the price before the Bonus for the pack it names, with the product's id and link when the offer is one product. tabs lists the categories with their id: pass one back as tab to read that category only; without it, every category is returned. When an offer on a group of products shows no single price, price is null and the label says the offer. A category with no offer returns deals empty.

### How do I automatically list Albert Heijn Belgium (ah.be) Bonus deals on ah.be?

Ask an AI agent connected to Reduck to run reduck/ah.be/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ah.be/list_deals

### Is there a ah.be API to list Albert Heijn Belgium (ah.be) Bonus deals?

You do not need one. "List Albert Heijn Belgium (ah.be) Bonus deals" drives the real ah.be pages in a browser, so it works whether or not ah.be offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, period_end, period_start.

### Do I need to be logged in to ah.be?

No. It only uses pages of ah.be that are reachable without signing in.

### Does it change anything on ah.be, or only read data?

It only reads. It looks things up on ah.be and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ah.be/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ah.be/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ah.be/list_deals

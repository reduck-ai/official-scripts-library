# List Albert Heijn (ah.nl) Bonus deals

Automatically list Albert Heijn (ah.nl) Bonus deals on ah.nl. List this week's Bonus offers of the Albert Heijn webshop (ah.nl), as its Bonus page shows them, grouped by its categories (Kerst, Groente, Kaas, Online aanbiedingen, Gall & Gall, Etos...). Each deal gives its id, name, the offer label as the badge reads it (e.g. "1+1 gratis", "25% korting", "voor 1.49"), its link, pictures, how many products it covers, its category, start and end dates, whether it is for the store only, and, when the offer is one product or has a fixed price, its price and the price before the Bonus, with the product's id and link. tabs lists the categories with their id: pass one back as tab to read that category only; without it, every category is returned. An offer on a group of products shows no single price: price is then null and the label says the offer. A week with no offer in a category returns deals empty.

- Site: ah.nl
- Address: `reduck/ah.nl/list_deals`
- Updated: 2026-12-24 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ah.nl/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ah.nl/list_deals
```

## Input

- `tab` (string, optional): A category of the Bonus page, by its id from tabs (e.g. kaas, AHONLINE, ETOS). Omit for every category.

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `period_end` (string | null, required)
- `period_start` (string | null, required)

## FAQ

### What does "List Albert Heijn (ah.nl) Bonus deals" do?

List this week's Bonus offers of the Albert Heijn webshop (ah.nl), as its Bonus page shows them, grouped by its categories (Kerst, Groente, Kaas, Online aanbiedingen, Gall & Gall, Etos...). Each deal gives its id, name, the offer label as the badge reads it (e.g. "1+1 gratis", "25% korting", "voor 1.49"), its link, pictures, how many products it covers, its category, start and end dates, whether it is for the store only, and, when the offer is one product or has a fixed price, its price and the price before the Bonus, with the product's id and link. tabs lists the categories with their id: pass one back as tab to read that category only; without it, every category is returned. An offer on a group of products shows no single price: price is then null and the label says the offer. A week with no offer in a category returns deals empty.

### How do I automatically list Albert Heijn (ah.nl) Bonus deals on ah.nl?

Ask an AI agent connected to Reduck to run reduck/ah.nl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ah.nl/list_deals

### Is there a ah.nl API to list Albert Heijn (ah.nl) Bonus deals?

You do not need one. "List Albert Heijn (ah.nl) Bonus deals" drives the real ah.nl pages in a browser, so it works whether or not ah.nl offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, period_end, period_start.

### Do I need to be logged in to ah.nl?

No. It only uses pages of ah.nl that are reachable without signing in.

### Does it change anything on ah.nl, or only read data?

It only reads. It looks things up on ah.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ah.nl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ah.nl/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ah.nl/list_deals

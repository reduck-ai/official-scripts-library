# List Costco.ca deals

Automatically list Costco.ca deals on costco.ca. The products on sale at Costco Canada (costco.ca), from its Online Deals page or its Offers Ending page, 24 per page. Each deal gives its link and id (which get-product takes), name, price in Canadian dollars after the instant saving, the was price, the saving line (for example After $15 OFF), whether it is members-only (no price is shown then), badges, picture, rating, review count and delivery line. Also returns the deals pages the site offers, in tabs: pass one of their ids as tab to read that page.

- Site: costco.ca
- Address: `reduck/costco.ca/list_deals`
- Updated: 2026-12-31 (v11)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/costco.ca/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/costco.ca/list_deals
```

## Input

- `tab` (string, optional): online-deals: the Online Deals page of the menu; offers-ending: the offers that end this week.
- `page` (integer, optional): Page of 24 deals, starting at 1.

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string, optional)
- `url` (string, optional)
- `page` (integer, optional)
- `heading` (string | null, optional)
- `currency` (string | null, optional)

## FAQ

### What does "List Costco.ca deals" do?

The products on sale at Costco Canada (costco.ca), from its Online Deals page or its Offers Ending page, 24 per page. Each deal gives its link and id (which get-product takes), name, price in Canadian dollars after the instant saving, the was price, the saving line (for example After $15 OFF), whether it is members-only (no price is shown then), badges, picture, rating, review count and delivery line. Also returns the deals pages the site offers, in tabs: pass one of their ids as tab to read that page.

### How do I automatically list Costco.ca deals on costco.ca?

Ask an AI agent connected to Reduck to run reduck/costco.ca/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/costco.ca/list_deals

### Is there a costco.ca API to list Costco.ca deals?

You do not need one. "List Costco.ca deals" drives the real costco.ca pages in a browser, so it works whether or not costco.ca offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, heading, currency.

### Do I need to be logged in to costco.ca?

No. It only uses pages of costco.ca that are reachable without signing in.

### Does it change anything on costco.ca, or only read data?

It only reads. It looks things up on costco.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/costco.ca/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/costco.ca/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/costco.ca/list_deals

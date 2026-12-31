# List Cettire deals

Automatically list Cettire deals on cettire.com. List the products of Cettire's Sale (every product reduced from its original price), 48 a page, in Cettire's order: each deal's id, url, name, designer, price, struck-through original price, currency, picture, category and final_sale. Optional: a section of the Sale menu by its id from tabs (all, women, men, kids, women-clothing, women-shoes, women-bags, women-accessories, men-clothing, men-shoes, men-bags, men-accessories), and designers. Prices are those of the shipping country of Cettire's location picker (country, India by default), in the currency the site uses for it (US dollars for India). Returns the tabs, total and has_next_page; pass page for the next page.

- Site: cettire.com
- Address: `reduck/cettire.com/list_deals`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cettire.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cettire.com/list_deals
```

## Input

- `tab` (string, optional): A section of the Sale menu, by its id from tabs. Default: all of the Sale.
- `page` (integer, optional): Result page, 48 deals a page.
- `country` (string, optional): The shipping country, as a code (IN, US, GB) from Cettire's location picker: prices and currency are those of that country.
- `designers` (array, optional): Designer names as Cettire writes them ("Gucci").

## Output

- `tab` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `ships_to` (string, optional)

## FAQ

### What does "List Cettire deals" do?

List the products of Cettire's Sale (every product reduced from its original price), 48 a page, in Cettire's order: each deal's id, url, name, designer, price, struck-through original price, currency, picture, category and final_sale. Optional: a section of the Sale menu by its id from tabs (all, women, men, kids, women-clothing, women-shoes, women-bags, women-accessories, men-clothing, men-shoes, men-bags, men-accessories), and designers. Prices are those of the shipping country of Cettire's location picker (country, India by default), in the currency the site uses for it (US dollars for India). Returns the tabs, total and has_next_page; pass page for the next page.

### How do I automatically list Cettire deals on cettire.com?

Ask an AI agent connected to Reduck to run reduck/cettire.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cettire.com/list_deals

### Is there a cettire.com API to list Cettire deals?

You do not need one. "List Cettire deals" drives the real cettire.com pages in a browser, so it works whether or not cettire.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, country, designers.

### What does it return?

It returns tab, page, tabs, deals, total, currency, ships_to, has_next_page.

### Do I need to be logged in to cettire.com?

No. It only uses pages of cettire.com that are reachable without signing in.

### Does it change anything on cettire.com, or only read data?

It only reads. It looks things up on cettire.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cettire.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cettire.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cettire.com/list_deals

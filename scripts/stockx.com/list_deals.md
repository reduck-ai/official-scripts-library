# List StockX deals

Automatically list StockX deals on stockx.com. Lists the products of one section of the StockX deals page (stockx.com/dp/deals): Top 10 Deals by default, or the section given by `tab` (Sneakers, Apparel, Accessories, Shoes, More Products below retail). Each product has its id, title, brand, link, picture, lowest ask (the price to buy it now) in the currency of the browser's region, its express ask, its retail price as StockX lists it, last sale, highest bid and recent sales. `tabs` gives the sections of the page with the id to pass back as `tab`; they change with each sales season.

- Site: stockx.com
- Address: `reduck/stockx.com/list_deals`
- Updated: 2026-12-14 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/stockx.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/stockx.com/list_deals
```

## Input

- `tab` (string, optional): The id of a section of the deals page, from `tabs` of an earlier call. Omit for the first section (Top 10 Deals).

## Output

- `tab` (string, required): The id of the section read.
- `url` (string, required): The deals page read.
- `tabs` (array, required)
- `deals` (array, required)

## FAQ

### What does "List StockX deals" do?

Lists the products of one section of the StockX deals page (stockx.com/dp/deals): Top 10 Deals by default, or the section given by `tab` (Sneakers, Apparel, Accessories, Shoes, More Products below retail). Each product has its id, title, brand, link, picture, lowest ask (the price to buy it now) in the currency of the browser's region, its express ask, its retail price as StockX lists it, last sale, highest bid and recent sales. `tabs` gives the sections of the page with the id to pass back as `tab`; they change with each sales season.

### How do I automatically list StockX deals on stockx.com?

Ask an AI agent connected to Reduck to run reduck/stockx.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/stockx.com/list_deals

### Is there a stockx.com API to list StockX deals?

You do not need one. "List StockX deals" drives the real stockx.com pages in a browser, so it works whether or not stockx.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals.

### Do I need to be logged in to stockx.com?

No. It only uses pages of stockx.com that are reachable without signing in.

### Does it change anything on stockx.com, or only read data?

It only reads. It looks things up on stockx.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/stockx.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/stockx.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/stockx.com/list_deals

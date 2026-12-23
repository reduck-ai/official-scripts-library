# List Instacart store deals

Automatically list Instacart store deals on instacart.com. List the products on sale at one Instacart.com store (by its store slug, such as "wegmans"), from the store's Sales page, 40 a page, at the delivery area Instacart has for this browser. Returns the page's sections in tabs (On Sale Now, then by aisle, each with an id to pass back as tab), and for each deal its item id, product id, link, name, brand, size, price in US dollars, regular price when the card shows one, the offer label ("Spend $20, save $5"), the stock line and image. Without tab, it reads On Sale Now.

- Site: instacart.com
- Address: `reduck/instacart.com/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/instacart.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/instacart.com/list_deals
```

## Input

- `store` (string, required): The store's Instacart slug, as in instacart.com/store/<slug> (e.g. "wegmans").
- `tab` (string, optional): A section of the Sales page, by its id from tabs. Omit for On Sale Now.
- `page` (integer, optional)

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `store` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `shop_id` (string | null, optional)
- `currency` (string, optional)
- `postal_code` (string | null, optional)

## FAQ

### What does "List Instacart store deals" do?

List the products on sale at one Instacart.com store (by its store slug, such as "wegmans"), from the store's Sales page, 40 a page, at the delivery area Instacart has for this browser. Returns the page's sections in tabs (On Sale Now, then by aisle, each with an id to pass back as tab), and for each deal its item id, product id, link, name, brand, size, price in US dollars, regular price when the card shows one, the offer label ("Spend $20, save $5"), the stock line and image. Without tab, it reads On Sale Now.

### How do I automatically list Instacart store deals on instacart.com?

Ask an AI agent connected to Reduck to run reduck/instacart.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/instacart.com/list_deals

### Is there a instacart.com API to list Instacart store deals?

You do not need one. "List Instacart store deals" drives the real instacart.com pages in a browser, so it works whether or not instacart.com offers an API for this.

### What information do I need to provide?

Required: store. Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, store, shop_id, currency, postal_code, has_next_page, total_results.

### Do I need to be logged in to instacart.com?

No. It only uses pages of instacart.com that are reachable without signing in.

### Does it change anything on instacart.com, or only read data?

It only reads. It looks things up on instacart.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/instacart.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/instacart.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/instacart.com/list_deals

# List Home Depot México deals

Automatically list Home Depot México deals on homedepot.com.mx. List the products of homedepot.com.mx's Promociones page, 28 a page: each product's SKU, name, brand, URL, picture, price in MXN and the price before the discount when the site gives one, rating, review count, and the pickup and delivery lines of its card. Returns the sections that the Promociones page links to (its super deals, seasonal and brand offers) as tabs: pass the id of one as tab to read it. Without a tab, it reads the first section of the page, its main deals. Pass page for the next pages; has_next_page is false on the last one. A section can also list products at their regular price: their list_price is null.

- Site: homedepot.com.mx
- Address: `reduck/homedepot.com.mx/list_deals`
- Updated: 2026-12-20 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/homedepot.com.mx/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/homedepot.com.mx/list_deals
```

## Input

- `tab` (string, optional): The id of a section, from tabs (kwsuperdeals). Omit for the first section of the Promociones page.
- `page` (integer, optional): Result page, 28 products a page.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer | null, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "List Home Depot México deals" do?

List the products of homedepot.com.mx's Promociones page, 28 a page: each product's SKU, name, brand, URL, picture, price in MXN and the price before the discount when the site gives one, rating, review count, and the pickup and delivery lines of its card. Returns the sections that the Promociones page links to (its super deals, seasonal and brand offers) as tabs: pass the id of one as tab to read it. Without a tab, it reads the first section of the page, its main deals. Pass page for the next pages; has_next_page is false on the last one. A section can also list products at their regular price: their list_price is null.

### How do I automatically list Home Depot México deals on homedepot.com.mx?

Ask an AI agent connected to Reduck to run reduck/homedepot.com.mx/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/homedepot.com.mx/list_deals

### Is there a homedepot.com.mx API to list Home Depot México deals?

You do not need one. "List Home Depot México deals" drives the real homedepot.com.mx pages in a browser, so it works whether or not homedepot.com.mx offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, total, currency, has_next_page.

### Do I need to be logged in to homedepot.com.mx?

No. It only uses pages of homedepot.com.mx that are reachable without signing in.

### Does it change anything on homedepot.com.mx, or only read data?

It only reads. It looks things up on homedepot.com.mx and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/homedepot.com.mx/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/homedepot.com.mx/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/homedepot.com.mx/list_deals

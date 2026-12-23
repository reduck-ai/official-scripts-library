# List FullH4rd deals

Automatically list FullH4rd deals on fullh4rd.com.ar. List the products of FullH4rd's Ofertas page (Argentina), 12 a page, with its sort order and one filter from its Marca chips. Each deal gives id, URL, name, category line, price (the special price for debit, transfer or cash, in Argentine pesos), the struck-through price beside it, and picture. Returns tabs (the Ofertas page, by its id), the Marca filters the page offers, and has_next_page. Cards show no stock, rating or delivery, so those fields are null: Get FullH4rd product gives them. When the page has no product, deals is empty.

- Site: fullh4rd.com.ar
- Address: `reduck/fullh4rd.com.ar/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/fullh4rd.com.ar/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/fullh4rd.com.ar/list_deals
```

## Input

- `tab` (string, optional): The deals page to read, by its id from tabs. promo is the Ofertas page of the menu.
- `page` (integer, optional): Page, 12 products each. has_next_page says when to stop.
- `sort` (string, optional): Sort order: price_asc (lowest price, the site's default), price_desc (highest price), name_asc (name).
- `brand` (string, optional): A Marca filter, by its id from brands of an earlier call (for example logitech).

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `brands` (array, required): The Marca filters the page offers, to pass back as brand.
- `currency` (string, required): ARS: every price of the store is in Argentine pesos.
- `has_next_page` (boolean, required)

## FAQ

### What does "List FullH4rd deals" do?

List the products of FullH4rd's Ofertas page (Argentina), 12 a page, with its sort order and one filter from its Marca chips. Each deal gives id, URL, name, category line, price (the special price for debit, transfer or cash, in Argentine pesos), the struck-through price beside it, and picture. Returns tabs (the Ofertas page, by its id), the Marca filters the page offers, and has_next_page. Cards show no stock, rating or delivery, so those fields are null: Get FullH4rd product gives them. When the page has no product, deals is empty.

### How do I automatically list FullH4rd deals on fullh4rd.com.ar?

Ask an AI agent connected to Reduck to run reduck/fullh4rd.com.ar/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fullh4rd.com.ar/list_deals

### Is there a fullh4rd.com.ar API to list FullH4rd deals?

You do not need one. "List FullH4rd deals" drives the real fullh4rd.com.ar pages in a browser, so it works whether or not fullh4rd.com.ar offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, brand.

### What does it return?

It returns tab, url, page, tabs, deals, brands, currency, has_next_page.

### Do I need to be logged in to fullh4rd.com.ar?

No. It only uses pages of fullh4rd.com.ar that are reachable without signing in.

### Does it change anything on fullh4rd.com.ar, or only read data?

It only reads. It looks things up on fullh4rd.com.ar and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/fullh4rd.com.ar/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fullh4rd.com.ar/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/fullh4rd.com.ar/list_deals

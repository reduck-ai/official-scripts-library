# Search Alpinstore products

Automatically search Alpinstore products on alpinstore.com. Search Alpinstore (outdoor, ski, climbing and hiking gear) by free text, with Alpinstore's sort orders and pages of up to 100 results. Returns the total count the page states, the currency, and for each result its id, URL, name, brand, price, struck-through price, discount badge, other badge, picture and the sizes the card lists. A search with no match returns an empty list. Prices are those the shop shows for its default delivery country; cards show no rating, stock or delivery line, so those fields are null: Get Alpinstore product gives them.

- Site: alpinstore.com
- Address: `reduck/alpinstore.com/search-products`
- Updated: 2027-01-01 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/alpinstore.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/alpinstore.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page (100 results a page).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `total_results` (integer | null, required)
- `has_next_page` (boolean, optional)

## FAQ

### What does "Search Alpinstore products" do?

Search Alpinstore (outdoor, ski, climbing and hiking gear) by free text, with Alpinstore's sort orders and pages of up to 100 results. Returns the total count the page states, the currency, and for each result its id, URL, name, brand, price, struck-through price, discount badge, other badge, picture and the sizes the card lists. A search with no match returns an empty list. Prices are those the shop shows for its default delivery country; cards show no rating, stock or delivery line, so those fields are null: Get Alpinstore product gives them.

### How do I automatically search Alpinstore products on alpinstore.com?

Ask an AI agent connected to Reduck to run reduck/alpinstore.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alpinstore.com/search-products

### Is there a alpinstore.com API to search Alpinstore products?

You do not need one. "Search Alpinstore products" drives the real alpinstore.com pages in a browser, so it works whether or not alpinstore.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns url, page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to alpinstore.com?

No. It only uses pages of alpinstore.com that are reachable without signing in.

### Does it change anything on alpinstore.com, or only read data?

It only reads. It looks things up on alpinstore.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/alpinstore.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alpinstore.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/alpinstore.com/search-products

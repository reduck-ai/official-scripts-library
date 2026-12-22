# Search EQ3 products

Automatically search EQ3 products on eq3.com. Search the EQ3 furniture store (eq3.com, Canadian store, prices in Canadian dollars) by free text, with the filters of its results page: availability (in stock), product type and designer, and its sort orders (relevance, price low to high, price high to low, A to Z). Returns one page of results in items: name, URL, handle (the id get-product takes), price as shown on the card, the struck-through list price and the discount label ("20% off") when the card shows a sale, the promotion name, the summary line, the options line ("74+ fabric options"), swatch names, picture, badge ("New"), type, designer and whether it is in stock. Also returns the total count, has_next_page and the filter values the search offers (types, designers). An empty items list means EQ3 found nothing. Cards show no rating or delivery: those fields are null here; Get EQ3 product gives them.

- Site: eq3.com
- Address: `reduck/eq3.com/search-products`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/eq3.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/eq3.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Page of results, of limit items each.
- `sort` (string, optional): Sort order of the results page.
- `limit` (integer, optional): Results per page.
- `types` (array, optional): Product types to keep (the Type filter), as filters.types of an earlier call gives them, e.g. "Sofas". Several values are alternatives.
- `in_stock` (boolean, optional): Keep only products in stock (the Availability filter).
- `designers` (array, optional): Designers to keep (the Designer filter), as filters.designers gives them, e.g. "EQ3". Several values are alternatives.

## Output

- `url` (string, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required): Results that match the query and the filters.
- `filters` (object, required)
- `currency` (string | null, required)
- `has_next_page` (boolean, required)
- `page` (integer, optional)

## FAQ

### What does "Search EQ3 products" do?

Search the EQ3 furniture store (eq3.com, Canadian store, prices in Canadian dollars) by free text, with the filters of its results page: availability (in stock), product type and designer, and its sort orders (relevance, price low to high, price high to low, A to Z). Returns one page of results in items: name, URL, handle (the id get-product takes), price as shown on the card, the struck-through list price and the discount label ("20% off") when the card shows a sale, the promotion name, the summary line, the options line ("74+ fabric options"), swatch names, picture, badge ("New"), type, designer and whether it is in stock. Also returns the total count, has_next_page and the filter values the search offers (types, designers). An empty items list means EQ3 found nothing. Cards show no rating or delivery: those fields are null here; Get EQ3 product gives them.

### How do I automatically search EQ3 products on eq3.com?

Ask an AI agent connected to Reduck to run reduck/eq3.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/eq3.com/search-products

### Is there a eq3.com API to search EQ3 products?

You do not need one. "Search EQ3 products" drives the real eq3.com pages in a browser, so it works whether or not eq3.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, types, in_stock, designers.

### What does it return?

It returns url, page, items, query, total, filters, currency, has_next_page.

### Do I need to be logged in to eq3.com?

No. It only uses pages of eq3.com that are reachable without signing in.

### Does it change anything on eq3.com, or only read data?

It only reads. It looks things up on eq3.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/eq3.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/eq3.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/eq3.com/search-products

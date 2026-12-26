# Search Grain de Malice products

Automatically search Grain de Malice products on graindemalice.fr. Search the Grain de Malice women's clothing shop (graindemalice.fr) by free text, with its sort and an optional price range. Returns one page of 24 results: query, page, total, has_next_page, currency (EUR) and items, each with its id, url, name, price, the price before a discount and the discount when the card shows one, its badges (such as "Nouveau"), colours, pictures, rating and review count. When nothing matches, items is empty and no_results is true. Delivery, stock and condition are not on the result cards and are null: get-product gives them.

- Site: graindemalice.fr
- Address: `reduck/graindemalice.fr/search-products`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/graindemalice.fr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/graindemalice.fr/search-products
```

## Input

- `query` (string, required): Free-text search, e.g. "robe".
- `page` (integer, optional): Result page, 24 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance (the site's default), price_asc, price_desc, newest, best_sellers.
- `price_max` (number, optional): Maximum price in euros.
- `price_min` (number, optional): Minimum price in euros.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `no_results` (boolean, required): True when the site says nothing matches the query.
- `has_next_page` (boolean, required)
- `total` (integer | null, optional)

## FAQ

### What does "Search Grain de Malice products" do?

Search the Grain de Malice women's clothing shop (graindemalice.fr) by free text, with its sort and an optional price range. Returns one page of 24 results: query, page, total, has_next_page, currency (EUR) and items, each with its id, url, name, price, the price before a discount and the discount when the card shows one, its badges (such as "Nouveau"), colours, pictures, rating and review count. When nothing matches, items is empty and no_results is true. Delivery, stock and condition are not on the result cards and are null: get-product gives them.

### How do I automatically search Grain de Malice products on graindemalice.fr?

Ask an AI agent connected to Reduck to run reduck/graindemalice.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/graindemalice.fr/search-products

### Is there a graindemalice.fr API to search Grain de Malice products?

You do not need one. "Search Grain de Malice products" drives the real graindemalice.fr pages in a browser, so it works whether or not graindemalice.fr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, price_max, price_min.

### What does it return?

It returns url, page, items, query, total, currency, no_results, has_next_page.

### Do I need to be logged in to graindemalice.fr?

No. It only uses pages of graindemalice.fr that are reachable without signing in.

### Does it change anything on graindemalice.fr, or only read data?

It only reads. It looks things up on graindemalice.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/graindemalice.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/graindemalice.fr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/graindemalice.fr/search-products

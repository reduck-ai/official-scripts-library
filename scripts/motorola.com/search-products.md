# Search Motorola US products

Automatically search Motorola US products on motorola.com. Search the products of Motorola's US store (motorola.com/us) by text, with the filters of its search page (product type, colour, storage, memory, processor, operating system, price range). Returns the products the search page shows, up to its first 50, one per product with the colour it shows: name, colour, part number, category, URL, image, sale price and regular price in USD and the saving as the site gives it, plus the filters the search offers for the query, with their counts, in facets; pass their values back in the filter args. more_results says when the site holds more matches than it shows; the page offers no next page. Results come in the site's relevance order: its other sorts only reorder the shown products in the browser. An empty items list means nothing matches.

- Site: motorola.com
- Address: `reduck/motorola.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/motorola.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/motorola.com/search-products
```

## Input

- `query` (string, required): Free-text search query, e.g. razr.
- `os` (array, optional): Values of facets.os.
- `color` (array, optional): Values of facets.color.
- `memory` (array, optional): Values of facets.memory.
- `storage` (array, optional): Values of facets.storage, e.g. 256 GB.
- `category` (array, optional): Values of facets.category, e.g. Phones, Accessories.
- `processor` (array, optional): Values of facets.processor.
- `price_ranges` (array, optional): Values of facets.price_ranges, e.g. 200.0-499.0 (USD).

## Output

- `url` (string, required)
- `items` (array, required)
- `query` (string, required)
- `more_results` (boolean, required): True when the site holds more matches than the first 50 products it shows; the search page offers no next page.
- `total` (integer | null, optional): As the site counts them: each colour of a product counts once, while items holds one entry per product.
- `facets` (object, optional): For each filter arg, the values the search offers for this query, with their counts.
- `currency` (string, optional)

## FAQ

### What does "Search Motorola US products" do?

Search the products of Motorola's US store (motorola.com/us) by text, with the filters of its search page (product type, colour, storage, memory, processor, operating system, price range). Returns the products the search page shows, up to its first 50, one per product with the colour it shows: name, colour, part number, category, URL, image, sale price and regular price in USD and the saving as the site gives it, plus the filters the search offers for the query, with their counts, in facets; pass their values back in the filter args. more_results says when the site holds more matches than it shows; the page offers no next page. Results come in the site's relevance order: its other sorts only reorder the shown products in the browser. An empty items list means nothing matches.

### How do I automatically search Motorola US products on motorola.com?

Ask an AI agent connected to Reduck to run reduck/motorola.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/motorola.com/search-products

### Is there a motorola.com API to search Motorola US products?

You do not need one. "Search Motorola US products" drives the real motorola.com pages in a browser, so it works whether or not motorola.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: os, color, memory, storage, category, processor, price_ranges.

### What does it return?

It returns url, items, query, total, facets, currency, more_results.

### Do I need to be logged in to motorola.com?

No. It only uses pages of motorola.com that are reachable without signing in.

### Does it change anything on motorola.com, or only read data?

It only reads. It looks things up on motorola.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/motorola.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/motorola.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/motorola.com/search-products

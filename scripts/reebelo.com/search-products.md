# Search Reebelo US products

Automatically search Reebelo US products on reebelo.com. Search the products of Reebelo US (reebelo.com, refurbished and new tech) by free-text query, with the filters of its search page: categories, brands, attributes such as condition, storage, color or carrier, and a price range in US dollars, and its sorts (relevance, price low to high, price high to low). Returns one page of 24 results with each SKU's id, title, URL, image, price, model, brand, category and attributes, the total number of results, has_next_page, and the filters the search offers with the ids to pass back. When nothing matches, items is empty and total is 0.

- Site: reebelo.com
- Address: `reduck/reebelo.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/reebelo.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/reebelo.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Page of 24 results. has_next_page says when to stop.
- `sort` (string, optional): relevance (Most Relevant, the default), price_asc (Price Low to High) or price_desc (Price High to Low).
- `brands` (array, optional): Brand ids from filters.brands of an earlier search (for example brd-merms4aeBz6hYtWCral7Vps for Apple).
- `maxPrice` (number, optional): Maximum price in US dollars.
- `minPrice` (number, optional): Minimum price in US dollars.
- `variants` (array, optional): Values from filters.variants of an earlier search, as <variant id>:<value> (for example var-mermv1wizOJt05FYPT5EHDe:Very Good for the condition). Values of one attribute are alternatives; different attributes all apply.
- `categories` (array, optional): Category ids from filters.categories of an earlier search (for example cat-merms4a66PAptGqM67t4cDG for Smartphones).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required): Number of results on all pages.
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `filters` (object, optional)

## FAQ

### What does "Search Reebelo US products" do?

Search the products of Reebelo US (reebelo.com, refurbished and new tech) by free-text query, with the filters of its search page: categories, brands, attributes such as condition, storage, color or carrier, and a price range in US dollars, and its sorts (relevance, price low to high, price high to low). Returns one page of 24 results with each SKU's id, title, URL, image, price, model, brand, category and attributes, the total number of results, has_next_page, and the filters the search offers with the ids to pass back. When nothing matches, items is empty and total is 0.

### How do I automatically search Reebelo US products on reebelo.com?

Ask an AI agent connected to Reduck to run reduck/reebelo.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/reebelo.com/search-products

### Is there a reebelo.com API to search Reebelo US products?

You do not need one. "Search Reebelo US products" drives the real reebelo.com pages in a browser, so it works whether or not reebelo.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, brands, maxPrice, minPrice, variants, categories.

### What does it return?

It returns url, page, items, query, total, filters, currency, has_next_page.

### Do I need to be logged in to reebelo.com?

No. It only uses pages of reebelo.com that are reachable without signing in.

### Does it change anything on reebelo.com, or only read data?

It only reads. It looks things up on reebelo.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/reebelo.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/reebelo.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/reebelo.com/search-products

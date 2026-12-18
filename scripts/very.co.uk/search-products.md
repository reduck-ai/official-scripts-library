# Search very.co.uk products

Automatically search very.co.uk products on very.co.uk. Search very.co.uk (Very, UK) by free text, with the site's filters (brand, colour, offers, discount, customer rating, price and the category's own filters), its sort orders and paging. Returns one page of products: id, url, name, brand, price and the was price, saving and saving percent of a reduced product, when the price ends, the badge, images, catalogue number, options and variations, rating and review count, in GBP, with the filters and sort options of the search. A search that names a category (for example "iphone") gives the products of the category page the site sends it to, with that page's link in redirect_url. Stock and delivery are not in the site's search data and come back null.

- Site: very.co.uk
- Address: `reduck/very.co.uk/search-products`
- Updated: 2026-12-17 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/very.co.uk/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/very.co.uk/search-products
```

## Input

- `query` (string, required): Free-text search.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order, as an id from sort_options, e.g. price:ascending, price:descending, rating:descending, new_in:descending. Default: the site's relevance.
- `limit` (integer, optional): Products per page.
- `price_max` (number, optional): Maximum price in GBP.
- `price_min` (number, optional): Minimum price in GBP.
- `refinements` (array, optional): Filters as filter:value, with the id and an option value of facets in an earlier answer, as they are written there (lower case), e.g. brand:bosch, offers:all offers or discount:"30"-"50". Values of one filter are alternatives; different filters all apply.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `facets` (array, optional)
- `redirect_url` (string | null, optional): The category page the site sends this search to, when it does ("iphone" goes to Apple mobile phones); items are then that page's products.
- `sort_options` (array, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search very.co.uk products" do?

Search very.co.uk (Very, UK) by free text, with the site's filters (brand, colour, offers, discount, customer rating, price and the category's own filters), its sort orders and paging. Returns one page of products: id, url, name, brand, price and the was price, saving and saving percent of a reduced product, when the price ends, the badge, images, catalogue number, options and variations, rating and review count, in GBP, with the filters and sort options of the search. A search that names a category (for example "iphone") gives the products of the category page the site sends it to, with that page's link in redirect_url. Stock and delivery are not in the site's search data and come back null.

### How do I automatically search very.co.uk products on very.co.uk?

Ask an AI agent connected to Reduck to run reduck/very.co.uk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/very.co.uk/search-products

### Is there a very.co.uk API to search very.co.uk products?

You do not need one. "Search very.co.uk products" drives the real very.co.uk pages in a browser, so it works whether or not very.co.uk offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, price_max, price_min, refinements.

### What does it return?

It returns page, items, query, facets, currency, redirect_url, sort_options, has_next_page, total_results.

### Do I need to be logged in to very.co.uk?

No. It only uses pages of very.co.uk that are reachable without signing in.

### Does it change anything on very.co.uk, or only read data?

It only reads. It looks things up on very.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/very.co.uk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/very.co.uk/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/very.co.uk/search-products

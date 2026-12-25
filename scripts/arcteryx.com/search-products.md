# Search Arc'teryx products

Automatically search Arc'teryx products on arcteryx.com. Search the Arc'teryx store (arcteryx.com) by free text, with the site's own sorts and filters, one page of results at a time. Each result has its id, name, URL, price (the lowest when the product's colours have several, with price_max the highest), the price before a discount, currency, picture, rating, review count, badges such as Best seller, and colours. The site answers a query it does not know with products it finds close, so results can be unrelated to it. Filters are given as group:value, taken from the refinements of an earlier search. country sets the shipping region, among those with a store on arcteryx.com; Canada by default. The site does not show stock or delivery on its results: Get Arc'teryx product gives them.

- Site: arcteryx.com
- Address: `reduck/arcteryx.com/search-products`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/arcteryx.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/arcteryx.com/search-products
```

## Input

- `query` (string, required): Free-text search query, or a product id such as X000010868.
- `page` (integer, optional): Page of results, of limit products each.
- `sort` (string, optional): Sort order: relevance (the site's default), price, name, newest first, top rated or lightest first. The site sorts by its list prices, before some discounts.
- `limit` (integer, optional): Number of products on a page, 100 at most.
- `country` (string, optional): The country to ship to, as a code, which sets the store: AT, BE, CA, CH, CZ, DE, DK, ES, FI, FR, GB, IE, IT, NL, NO, PL, SE or US.
- `language` (string, optional): Language of the names and texts.
- `refinements` (array, optional): Filters as group:value, for example genders:women, categories:Shell Jackets or base_colours:Black, taken from refinements of an earlier search. Values of one group are alternatives; different groups all apply. rating takes one value.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string | null, required): Currency of the prices, as a code. Null when no result shows a price.
- `refinements` (array, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Search Arc'teryx products" do?

Search the Arc'teryx store (arcteryx.com) by free text, with the site's own sorts and filters, one page of results at a time. Each result has its id, name, URL, price (the lowest when the product's colours have several, with price_max the highest), the price before a discount, currency, picture, rating, review count, badges such as Best seller, and colours. The site answers a query it does not know with products it finds close, so results can be unrelated to it. Filters are given as group:value, taken from the refinements of an earlier search. country sets the shipping region, among those with a store on arcteryx.com; Canada by default. The site does not show stock or delivery on its results: Get Arc'teryx product gives them.

### How do I automatically search Arc'teryx products on arcteryx.com?

Ask an AI agent connected to Reduck to run reduck/arcteryx.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/arcteryx.com/search-products

### Is there a arcteryx.com API to search Arc'teryx products?

You do not need one. "Search Arc'teryx products" drives the real arcteryx.com pages in a browser, so it works whether or not arcteryx.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, country, language, refinements.

### What does it return?

It returns url, page, items, query, currency, refinements, has_next_page, total_results.

### Do I need to be logged in to arcteryx.com?

No. It only uses pages of arcteryx.com that are reachable without signing in.

### Does it change anything on arcteryx.com, or only read data?

It only reads. It looks things up on arcteryx.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/arcteryx.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/arcteryx.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/arcteryx.com/search-products

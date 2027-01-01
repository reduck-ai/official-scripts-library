# Search Connection.com products

Automatically search Connection.com products on connection.com. Search the Connection.com shop by free-text query, 12 results a page, with the site's sort orders and the refinements its results page offers (category, manufacturer, clearance only and others). Returns each product's name, SKU, URL, price, lease offer, picture, availability, condition (Open Box, Refurbished...), badge, manufacturer, part number, category and highlights, the result count the page states, whether a next page exists, and the refinements offered for this search (pass their values back in filters). price is null for a product sold as "Call for price". A query that is one product's item or part number returns that product alone. A query with no match returns an empty items list. A page past the last one the site gives is refused. Connection shows no ratings, coupons or delivery place.

- Site: connection.com
- Address: `reduck/connection.com/search-products`
- Updated: 2026-12-29 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/connection.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/connection.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 12 results a page.
- `sort` (string, optional): Sort order of the site.
- `filters` (array, optional): Refinements as name=value, from filters[].value of an earlier call (e.g. gbi_isClearance=1).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required): The products in page order, 12 a page, with at times one more that the shop recommends (see badge). When the query is the item or part number of one product, the site opens that product, returned here alone.
- `query` (string, required)
- `filters` (array, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): Results the page states; 0 when nothing matches.

## FAQ

### What does "Search Connection.com products" do?

Search the Connection.com shop by free-text query, 12 results a page, with the site's sort orders and the refinements its results page offers (category, manufacturer, clearance only and others). Returns each product's name, SKU, URL, price, lease offer, picture, availability, condition (Open Box, Refurbished...), badge, manufacturer, part number, category and highlights, the result count the page states, whether a next page exists, and the refinements offered for this search (pass their values back in filters). price is null for a product sold as "Call for price". A query that is one product's item or part number returns that product alone. A query with no match returns an empty items list. A page past the last one the site gives is refused. Connection shows no ratings, coupons or delivery place.

### How do I automatically search Connection.com products on connection.com?

Ask an AI agent connected to Reduck to run reduck/connection.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/connection.com/search-products

### Is there a connection.com API to search Connection.com products?

You do not need one. "Search Connection.com products" drives the real connection.com pages in a browser, so it works whether or not connection.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters.

### What does it return?

It returns url, page, items, query, filters, has_next_page, total_results.

### Do I need to be logged in to connection.com?

No. It only uses pages of connection.com that are reachable without signing in.

### Does it change anything on connection.com, or only read data?

It only reads. It looks things up on connection.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/connection.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/connection.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/connection.com/search-products
